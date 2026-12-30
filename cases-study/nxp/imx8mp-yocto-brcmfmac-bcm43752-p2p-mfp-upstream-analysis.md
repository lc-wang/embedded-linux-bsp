# i.MX8MP Yocto brcmfmac P2P 打通分析（BCM43752，4 個 upstream patch）

> 同一顆晶片在 Android 16 上的 P2P 紀錄見
> [`imx8mp-brcmfmac-p2p-wifi-direct-bringup-analysis.md`](imx8mp-brcmfmac-p2p-wifi-direct-bringup-analysis.md)。
> 本篇是 Yocto（wpa_supplicant + connman）的獨立重查，目標是找出最少的必要修改並送 upstream。兩篇的差異見 §4.6。

## 1. 問題概述

i.MX8MP 自製板的 WiFi driver 從 bcmdhd 換成 mainline 的 brcmfmac 後，在 Yocto 上一啟用 WiFi 就出現錯誤，P2P（Wi-Fi Direct）完全不能用：

```text
ieee80211 phy0: brcmf_p2p_create_p2pdev: timeout occurred
ieee80211 phy0: brcmf_cfg80211_add_iface: add iface p2p-dev-wlan0 type 10 failed: err=-5
wpa_supplicant: nl80211: Failed to create a P2P Device interface p2p-dev-wlan0
wpa_supplicant: P2P: Failed to enable P2P Device interface
```

一般 WPA2 的 STA 連線正常，同一塊板用 bcmdhd 時 P2P 也正常。

一開始曾把它當成「韌體不支援 P2P」，打算用 module 參數把 P2P 關掉。這個前提是錯的：driver 會宣告 P2P，正是因為韌體回報有這個能力。實際上是 **brcmfmac 有四個地方和這版韌體的行為對不上**，而且一個擋住下一個，修好前一個才看得到後一個：

| # | 階段 | 現象 | 原因 |
|---|---|---|---|
| 1 | 建立 P2P device | `timeout occurred`，`err=-5` | 韌體建好介面但不送 `IF_ADD` 事件 |
| 2 | 搜尋裝置 | `brcmf_p2p_run_escan: error (-52)` | P2P 掃描固定送 v1 參數，韌體要 v2 |
| 3 | 建立群組介面 | 韌體 trap，WLAN 整個重來 | 在 P2P 介面上設定 `ndoe` |
| 4 | 啟動 GO | `wsec_key error (-52)`，AP 啟動失敗 | IGTK 用 `AES_CCM` 安裝，韌體要 `BIP` |

四個都修好後，P2P GO、P2P client、STA、AP 都能實際連線傳資料，wpa_supplicant 不用改。4 筆 patch 已送 linux-wireless（§6）。P2P client 仍有偶發失敗，和這 4 筆無關，見 §5.6。

## 2. 系統環境

| 項目 | 內容 |
|---|---|
| SoC / 板子 | NXP i.MX8MP，自製板 |
| BSP | Yocto，linux-imx 6.18.37（`CONFIG_BRCMFMAC=m`） |
| WiFi 模組 | AMPAK AP6275S（BCM43752/2，SDIO） |
| 韌體 | 18.35.387.23.108（2022-01-03），STA / AP / P2P 共用同一顆 |
| 使用者空間 | wpa_supplicant（D-Bus）+ connman |
| Upstream 基準 | wireless-next `52ea7895c537`（v7.4-rc2 之後） |
| 對照 driver | bcmdhd（vendor out-of-tree） |
| 測試對端 | 另一台 Linux 主機的 RTL8821CU USB 網卡，2.4 GHz channel 6 |

## 3. 除錯過程

### 3.1 看得到韌體的回應

brcmfmac 把所有韌體錯誤都轉成 `-EBADE`（-52），只看 `-52` 分不出是哪一種。原廠錯誤碼和韌體自己的 console 要開 debug 才看得到，driver 必須是 `CONFIG_BRCMDBG=y` 的版本：

```bash
# EVENT(0x400) + FIL(0x1000) + FWCON(0x100000)
echo $((0x101400)) > /sys/module/brcmfmac/parameters/debug
dmesg -C
# 重現問題
dmesg > /run/p2p.log
```

| 旗標 | 看到什麼 |
|---|---|
| `EVENT` | 韌體送來的事件（`IF`、`LINK`、`ESCAN_RESULT`…） |
| `FIL` | driver 對韌體下的每一個 iovar / ioctl、內容和原廠錯誤碼（`BCME_*`） |
| `FWCON` | 韌體 console，trap 時會印出暫存器和堆疊 |

### 3.2 問題 1：P2P device 建立逾時

在 IF 事件和逾時處各加一行暫時的 log，並在逾時後直接問韌體 `p2p_dev`：

```text
[  175.811212] brcmfmac: P2PDBG: IF event action 1 ifidx 0 bsscfgidx 0 flags 0x0 role 0
[  177.349454] brcmfmac: P2PDBG: no IF_ADD event, p2p_dev err=0 idx=1
```

- 只有主介面（bsscfgidx 0）的 `IF_ADD`，沒有 P2P device 的。不是 driver 把事件濾掉，是韌體沒送。
- 但 `p2p_dev` 回答 index 1，表示 discovery 介面**已經建好了**。

bcmdhd 的 `wl_cfgp2p_get_disc_idx()` 就是直接讀 `p2p_dev`，不等事件，所以沒有這個問題。

### 3.3 問題 2：P2P 掃描回 -52

P2P device 建好之後開始搜尋，每次掃描都失敗：

```text
ieee80211 phy2: brcmf_p2p_run_escan: error (-52)
ieee80211 phy2: brcmf_cfg80211_scan: scan error (-52)
```

一般掃描正常，因為 `brcmf_run_escan()` 會依韌體版本選 v1 或 v2 參數，`brcmf_p2p_escan()` 則固定送 v1。改成 v2 後，搜尋時 `-52` 變 0 次，bsscfg 1 也開始收到 `ESCAN_RESULT` 和 `P2P_DISC_LISTEN_COMPLETE`。

### 3.4 問題 3：建立群組時韌體 trap

用 D-Bus 的 `GroupAdd` 建立 GO，韌體立刻 crash，連帶讓 wpa_supplicant 也 segfault。開 `FIL` 看 crash 前對這個介面（ifidx 1，bsscfg 2，role 3 = P2P GO）下的指令：

```text
[61.347323] brcmf_fweh_handle_if_event adding wl0.2
[61.350418] iovar_data_set ifidx=1, name=roam_off      → BCME_NOTSTA (-7)
[61.353003] cmd_int_set    ifidx=1, cmd=158, value=20
[61.362446] iovar_data_set ifidx=1, name=mcast_list    （接受）
[61.364534] iovar_data_set ifidx=1, name=allmulti      （接受）
[61.368995] cmd_data_set   ifidx=1, cmd=10             （SET_PROMISC，接受）
[61.369412] iovar_data_set ifidx=1, name=arp_ol        （接受）
[61.370228] iovar_data_set ifidx=1, name=arpoe         （接受）
[61.372556] iovar_data_set ifidx=1, name=ndoe          ← 最後一個指令
[61.373605] brcmf_fw_crashed: Firmware has halted or crashed
[61.410682] CONSOLE: 000029.045 THREADX TRAP INFO:
[61.410729] CONSOLE: TRAP 4(2afcb8): pc 7c4f8, lr 7c0b5, ...
```

最後一個指令是 `ndoe`（IPv6 ND offload），前面的 `mcast_list`、`allmulti`、`SET_PROMISC`、`arp_ol`、`arpoe` 都沒有讓韌體出事。

第一版只在 GO 介面跳過 `ndoe`，GO 正常了，但測 P2P client 時韌體又 crash，板子連關機都卡住。改成所有非主介面都跳過整個 ARP/ND offload 後，兩個方向都不再 crash。bcmdhd 也只在主介面設定 offload。

### 3.5 問題 4：GO 介面有了，但 AP 起不來

```text
ieee80211 phy1: send_key_to_dongle: wsec_key error (-52)
wpa_supplicant: nl80211: kernel reports: key addition failed
wpa_supplicant: Failed to initialize AP interface
```

開 `FIL` 看到兩次 `wsec_key`：key index 1（GTK）成功，index 4（IGTK）回 `BCME_BADKEYIDX (-8)`。

板子上這版 wpa_supplicant 建立 GO 時，就算沒有特別設定 MFP 也會安裝 IGTK，所以 P2P 才會碰到這個問題。一開始懷疑要改 wpa_supplicant，但同一份 wpa_supplicant 搭配 bcmdhd 是正常的，差別在 driver 填的演算法：

| Driver | IGTK 的演算法 | 結果 |
|---|---|---|
| bcmdhd（新版） | `CRYPTO_ALGO_BIP`（13） | 正常 |
| brcmfmac | `CRYPTO_ALGO_AES_CCM`（4） | `BCME_BADKEYIDX` |

這也表示它不只影響 P2P：原版 driver 連強制 MFP 的 AP 會失敗，自己開強制 MFP 的 AP 也會失敗，錯誤相同。

### 3.6 connman 搶走 P2P 介面

driver 都修好後，P2P 群組連得上但拆不掉，之後 STA 和 AP 也跟著失敗。原因是 connman 會接管新出現的 `p2p-wlan0-N`。讓它忽略這些介面就正常：

```bash
connmand -n -I 'p2p-*'
```

如果產品要用 connman 自己的 P2P 功能，這個設定可能會衝突，要另外評估。

## 4. Root Cause 分析

### 4.1 背景與術語

| 名詞 | 說明 |
|---|---|
| bsscfg | 韌體內的一個 BSS 設定槽。這個案例中主介面是 0，P2P discovery 是 1，P2P 群組介面是 2 |
| iovar | 用名稱讀寫的韌體參數，例如 `p2p_dev`、`ndoe` |
| `IF_ADD` | 韌體通知 host「某個 bsscfg 建立了」的事件 |
| escan | 韌體的掃描指令，參數結構有 v1 到 v4 |
| IGTK / BIP | MFP（802.11w）用來保護廣播管理封包的金鑰和演算法，key index 固定是 4 或 5 |

P2P 從啟用到連上會依序經過四個問題點（以 wireless-next `52ea7895c537` 為準）：

```text
啟用 WiFi
└─ brcmf_p2p_create_p2pdev()       set p2p_disc=1，等 IF_ADD         ← 問題 1
搜尋
└─ brcmf_p2p_run_escan()
   └─ brcmf_p2p_escan()            set p2p_scan                      ← 問題 2
建立群組介面（GO 或 client）
└─ _brcmf_set_multicast_list()     set mcast_list、allmulti、PROMISC
   └─ brcmf_configure_arp_nd_offload()   set ndoe                    ← 問題 3
啟動 GO
└─ brcmf_cfg80211_add_key()
   └─ send_key_to_dongle()         set wsec_key（IGTK）              ← 問題 4
```

### 4.2 問題 1：只靠 IF_ADD 判斷介面是否建立

`brcmf_p2p_create_p2pdev()` 送出 `p2p_disc=1` 後，等 `IF_ADD` 最多 1.5 秒（`BRCMF_VIF_EVENT_TIMEOUT`），等不到就失敗。它其實也會讀 `p2p_dev`，但只在收到事件之後拿來核對 index。43752 的韌體不送這個事件，所以一定失敗。

韌體為什麼不送，沒有找到說明。其他專案在 BCM4398、BCM4389、BCM4375 上也碰到同樣的 timeout，所以不是 43752 獨有。

### 4.3 問題 2：v2 掃描參數只補了一般掃描

`398ce273d6b1`（v6.4）加入 v2 掃描參數時只改了 `cfg80211.c`，沒有改 `p2p.c`。只收 v2 的韌體在 P2P 掃描時就會拒絕。

### 4.4 問題 3：對每個介面都設定 ARP/ND offload

`_brcmf_set_multicast_list()` 結尾會呼叫 `brcmf_configure_arp_nd_offload()`，每個 netdev 都會執行，不分介面類型。43752 的韌體在 P2P 介面收到 `ndoe` 會存取非法位址而 trap，屬於韌體的 bug，但 driver 不需要在這種介面上開 offload，不送就能避開。

### 4.5 問題 4：IGTK 的演算法編號

`AES_CCM` 不是單純寫錯。這行在 driver 最早進 kernel 時（`5b435de0d786`）就有，2016 年 Broadcom 加入 MFP 支援（`240d61a9ddeb`）時也沿用，舊版 bcmdhd 同樣用 `AES_CCM`，較新的 bcmdhd 才改用 `BIP`。

比較可能是新舊韌體的介面不同，但這是推測，沒有文件可以證明。能確定的只有這版 43752 韌體拒絕 `AES_CCM`、接受 `BIP`，所以修正只限 43752，避免弄壞其他晶片原本正常的 MFP。

### 4.6 和 Android 那次的差異

Android 那篇用了 8 個 patch（後來再加 1 個），這次 4 個就夠：

| 項目 | Android 16 | Yocto（本篇） |
|---|---|---|
| P2P device 沒有 `IF_ADD` | 有修 | 有修（#1） |
| P2P 掃描 v2 | 有修 | 有修（#2） |
| P2P 介面的 data-plane iovar | promisc、mcast、ARP/ND 全部延後 | 只跳過 ARP/ND offload（#3） |
| IGTK 用 BIP | 沒有 | 有修（#4） |
| `apsta`、`roam_off`、`DISASSOC`、`wsec_info`、假 `IF_DEL`、EAPOL | 各有修正 | 不需要 |

- 本篇的 log 顯示，GO 介面上的 `SET_PROMISC` 和 `mcast_list` 韌體都接受，trap 只發生在 `ndoe` 之後。
- 兩邊的 kernel、wpa_supplicant 和對端都不同，**沒有**在 Android 上只用這 4 筆測過，不能直接說 Android 多出來的 patch 都不需要。要精簡的話，應該逐一拿掉再測。

## 5. 解決方案

### 5.1 修正總覽

| # | Patch | 檔案 | 影響範圍 |
|---|---|---|---|
| 1 | `wifi: brcmfmac: create the P2P device without IF_ADD event on BCM43752` | `p2p.c` | 43752，且不是 `p2pon=1` |
| 2 | `wifi: brcmfmac: use v2 scan parameters for the P2P scan` | `p2p.c` | 回報 v2 掃描參數的韌體 |
| 3 | `wifi: brcmfmac: skip ARP/ND offload on secondary BCM43752 interfaces` | `core.c` | 43752 的非主介面 |
| 4 | `wifi: brcmfmac: use the BIP algorithm id for the IGTK on BCM43752` | `cfg80211.c`、`brcmu_wifi.h` | 43752 |

手上只有 43752 可以測，所以 1、3、4 都用晶片 ID 限定。

少了任何一筆的結果：

| 少了 | 結果 |
|---|---|
| 1 | P2P device 建立失敗，P2P 完全不能用 |
| 2 | 找不到任何裝置 |
| 3 | 建立群組介面時韌體 crash |
| 4 | 板子不能當 GO；強制 MFP 的 STA / AP 也不能用 |

GO 由雙方協商決定，所以不能只靠板子當 client 避開第 4 筆。

### 5.2 Patch 1：逾時後改問 p2p_dev

```c
	if (!err) {
		if (drvr->bus_if->chip != BRCM_CC_43752_CHIP_ID ||
		    drvr->settings->p2p_enable) {
			bphy_err(drvr, "timeout occurred\n");
			err = -EIO;
			goto fail;
		}

		err = brcmf_fil_iovar_int_get(pri_ifp, "p2p_dev", &bsscfgidx);
		if (err || bsscfgidx >= BRCMF_MAX_IFS) {
			bphy_err(drvr, "retrieving discover bsscfg index failed\n");
			err = -EIO;
			goto fail;
		}

		p2p_ifp = brcmf_add_if(drvr, bsscfgidx, 0, true, "p2p-dev",
				       p2p->dev_addr);
		if (IS_ERR(p2p_ifp)) {
			err = PTR_ERR(p2p_ifp);
			goto fail;
		}
		p2p_ifp->vif = p2p_vif;
		p2p_vif->ifp = p2p_ifp;
	}
```

- 只在等不到事件後才執行，以前走到這裡一定失敗，所以不影響正常的晶片。
- `p2pon=1`（`p2p_enable`）是舊模式，P2P device 會帶 netdev，這段沒有處理，所以排除。
- `bsscfgidx` 要檢查範圍，它會拿來當陣列 index。
- 代價是啟用 WiFi 時仍會多等 1.5 秒。內部版本另有一筆讓 43752 直接跳過等待，只是省時間，沒有送 upstream。

### 5.3 Patch 2：P2P 掃描支援 v2

`brcmf_p2p_escan()` 照原本的方式填好 v1，韌體是 v2 時再轉成 v2 結構送出（節錄）：

```c
	if (drvr->scan_param_handler.version == BRCMF_SCAN_PARAMS_VERSION_V2) {
		...
		req->eparams.version = cpu_to_le32(BRCMF_ESCAN_REQ_VERSION_V2);
		...
		v2 = &req->eparams.params_v2_le;
		v2->version = cpu_to_le16(BRCMF_SCAN_PARAMS_VERSION_V2);
		v2->length = cpu_to_le16(BRCMF_SCAN_PARAMS_V2_FIXED_SIZE +
					 roundup(num_chans * sizeof(__le16),
						 sizeof(u32)));
		...
	}
```

v3、v4 沒有硬體可以驗證，沒有處理。

### 5.4 Patch 3、4

```c
/* core.c: brcmf_configure_arp_nd_offload() */
	if (ifp->bsscfgidx &&
	    ifp->drvr->bus_if->chip == BRCM_CC_43752_CHIP_ID)
		return;

/* cfg80211.c: brcmf_cfg80211_add_key() */
	case WLAN_CIPHER_SUITE_AES_CMAC:
		if (drvr->bus_if->chip == BRCM_CC_43752_CHIP_ID)
			key->algo = CRYPTO_ALGO_BIP;
		else
			key->algo = CRYPTO_ALGO_AES_CCM;
```

`CRYPTO_ALGO_BIP` 定義為 13，來自 bcmdhd 的 `wlioctl_defs.h`。

### 5.5 驗證結果

這塊板子不能直接跑 mainline kernel，所以把 upstream 版的 brcmfmac 加一層只供測試的轉接，編成 6.18 的 module 來測。driver 邏輯沒有改，只調整 cfg80211 callback 等介面的差異。

同一種做法比較原版和修正版（早期版本，每項一次）：

| 項目 | mainline 原版 | 加上 4 筆 |
|---|---|---|
| 建立 P2P device | ✗ timeout | ✓ |
| STA，強制 MFP | ✗ `wsec_key -52` | ✓ ping 10/10 |
| AP，強制 MFP | 未測 | ✓ ping 10/10 |
| P2P，板子當 GO | 未測 | ✓ ping 10/10，33 / 34 Mbps |
| P2P，板子當 client | 未測 | ✓ ping 10/10，35 / 23 Mbps |
| STA、AP（WPA2） | 未測 | ✓ 約 28 到 35 Mbps |

寄出的版本：

| 項目 | 結果 |
|---|---|
| P2P GO | 2/2 |
| P2P client | 18 次成功 15 次，見 §5.6 |
| STA、AP（WPA2 和強制 MFP） | 通過 |
| `p2pon=1` 舊模式 | 維持原本的 timeout |
| 編譯 | 4 筆在 arm64 的 wireless-next 上逐一編譯，零警告 |

P2P client 的 18 次包含「失敗就停」的幾輪，會高估失敗率。連續 12 次、失敗也不停的那輪是 1 次失敗。較早的版本 GO 也有過 1 次失敗（板子太晚找到對方，協商沒有開始），原因沒有查出來。

沒有測到的部分：真實手機、5 GHz 的 P2P 資料傳輸、STA 和 P2P 同時連線、長時間運作。

### 5.6 已知問題：P2P client 偶發失敗

目前看到四種，都不在這 4 筆修改的範圍內。（1）已有修正但尚未送出，其他還沒有完全解決：

**（1）斷線事件晚到：原因已確認，修正尚未送出。** P2P client 用 WPS 拿到密碼後會先斷線再重連。`brcmf_cfg80211_disconnect()` 送出 `DISASSOC` 就返回，沒有等韌體的 link down 事件。事件晚到時新連線已經開始，driver 就把它當成新連線失敗，但韌體其實會繼續連上，兩邊狀態從此不一致：

```text
221.956  WPS 階段的連線結束，driver 送 DISASSOC 後立刻返回
221.969  用拿到的密碼開始新連線
221.975  舊連線的 link down 才到 → driver 回報新連線失敗
```

修正的第一部分是像 bcmdhd 一樣等到 link down 再返回（最多 500 ms）。一般 STA 快速斷線重連也會踩到，用它來比對：

| | 重連次數 | 此錯誤 | 超過 2 秒連不上 |
|---|---|---|---|
| 原版 | 47 | 13 | 8 |
| 只加等待 | 308 | 0 | 0 |

這個行為由 `52617bee3718`（2022）引入，所有晶片共用這段程式碼，但只在 43752 上測過。

只加等待還不夠。P2P client 有一次等滿 500 ms 都沒有等到 link down，同樣的錯誤又發生。當次沒有詳細 log，之後重現出相同的症狀：WPS 完成後，GO 也會在約 10 ms 內送出 deauth，兩邊幾乎同時斷線：

```text
  0.0 ms  板子送 DISASSOC，指令正常返回
  1～9 ms  才收到對端的 deauth，韌體沒有送 link down
~545 ms  等待逾時，開始新連線
~550 ms  舊連線的 link down 才到 → driver 回報新連線失敗
```

這種順序下，韌體會扣住 link down，直到下一次連線才送出，所以加長等待時間沒有用。平常連線中收到 deauth 時，`brcmf_link_down()` 會再送一次 `DISASSOC`；主動斷線時 `CONNECTED` 已經先清掉，這一步被跳過。

修正的第二部分是在等待期間收到對端的 deauth 或 disassoc 時，補送一次 `DISASSOC`，link down 幾毫秒內就會來。加入測試用的延遲，刻意讓兩邊同時斷線來比對：

| | 測試次數 | 踩到上述順序 | 其中失敗 |
|---|---|---|---|
| 只加等待 | 36 | 9 | 9 |
| 等待並補送 `DISASSOC` | 35 | 12 | 0 |

拿掉測試延遲後，STA 快速重連 272 次沒有再出現這個錯誤，STA、AP、強制 MFP 和 P2P GO 也正常。

補送 `DISASSOC` 不是 bcmdhd 的做法。bcmdhd 在主動斷線期間收到 deauth 時不會補送，而是等待逾時後直接回報斷線，並在下次連線前檢查韌體是否還連著。這部分只看過程式碼，沒有實測。

Android 的後續分析
[`imx8mp-brcmfmac-p2p-client-phase2-reconnect-linkdown-analysis.md`](imx8mp-brcmfmac-p2p-client-phase2-reconnect-linkdown-analysis.md)
看到的「假 link-down」症狀相同，很可能就是同一件事：它不是假的，而是上一條連線晚到的事件。該篇的做法是連線中忽略這個事件，這裡是從斷線端等它到，兩者沒有在同一個環境比較過。

**（2）協商的最後一個封包沒收到 ACK：可以改善，不能根治。** 失敗發生在重連之前：板子送出 GO Negotiation Confirm，重試 5 次都沒收到 ACK，對方等不到就放棄。

測試用的對端送出 Response 後，大約只在頻道上再等 100 ms。brcmfmac 每次送 action frame 前都先睡 40 ms，連第一次也睡（`7f26cedfc9fd`，原意是重試的延遲；bcmdhd 第一次不睡），所以第一次沒送到時，重試常常來不及。改成只在重試前睡，並故意讓第一次 Confirm 遺失來比對：

| | 重試成功時，通常多久送達 | 對端逾時 |
|---|---|---|
| 原版 | 約 100 到 150 ms | 11 次中 3 次 |
| 只在重試前睡 | 約 55 到 70 ms | 12 次中 1 次 |

重試確實提早了，但逾時次數的樣本太小，不能單獨當證明。剩下的 1 次是韌體第一次傳送就花了約 100 ms。

**（3）重連被韌體中止：未解。** WPS 後重連時收到 `event 0 status 4`（ABORT），再次連線後 20 秒都沒有結果。只看過一次。

**（4）協商前找不到對方：未解。** driver 回報 `Couldn't find peer's channel`，協商沒有開始。只看過一次，原因沒有查。

一般情況下的 P2P client 測試，每次 12 輪：

| 加上的修改 | 成功 | 失敗原因 |
|---|---|---|
| （1）只加等待 | 11 | （2） |
| （1）只加等待，加（2） | 10 | （1）、（3）各 1 次 |
| （1）完整修正 | 11 | （4） |

次數太少，看不出整體成功率的差別。

另外，log 偶爾出現 `brcmf_sdio_bus_sleep: error while changing bus sleep state -110`。原版 driver 也有，和這 4 筆無關，原因沒有查。

## 6. 上游狀態

- 2026-12-29 送出 v1，等待 review：
  **[PATCH wireless-next 0/4] wifi: brcmfmac: fix P2P and management frame protection on BCM43752**
  <https://lore.kernel.org/r/20261229-brcmfmac-p2p-43752-v1-0-3f5260229115@gmail.com>
- `Fixes:` 對應：

| # | Fixes |
|---|---|
| 1、3、4 | `d2587c57ffd8` ("brcmfmac: add 43752 SDIO ids and initialization") |
| 2 | `398ce273d6b1` ("wifi: brcmfmac: cfg80211: Add support for scan params v2") |

- §5.6 的（1）和（2）都還沒有送出。（1）已在本地整理成一筆 commit，並以 wireless-next 為基礎編譯過 arm64 的 `brcmfmac` 模組（`W=1`，沒有警告），但沒有在 mainline kernel 上開機測試。
- 送出前查過 patchwork（2024 年起標題有 brcmfmac 的 patch），沒有同樣的修正。其他專案有類似的做法但沒有送 upstream，例如 linux-omamobile PR #435（BCM4398）的 `p2p_dev` 和 v2 到 v4 掃描。

## 7. 結論與建議

1. **先驗證「不支援」這個前提。** 錯誤訊息像是韌體不支援 P2P，照這個方向只會把功能關掉。直接問韌體一次 `p2p_dev`，就知道介面其實已經建好。
2. **`-52` 不是原因，只是「韌體拒絕」。** 這次的掃描和 IGTK 都回 `-52`，原因完全不同。先開 `FIL` 看 `BCME_*` 錯誤碼和 trap 前的最後一個指令，再決定改哪裡。
3. **bcmdhd 是同一顆韌體最好的參考。** 四個問題的答案都在 bcmdhd 裡。但要看版本，舊版 bcmdhd 的 IGTK 也是用 `AES_CCM`。
4. **改共用程式碼前先查歷史。** `AES_CCM` 看起來像寫錯，查了才知道是沿用已久、Broadcom 自己也用的寫法，所以修正要限定晶片。
5. **修好一個方向不代表另一個方向也好。** 只修 GO 的 `ndoe` 時，client 仍然會讓韌體 crash。GO 和 client 要分開測，而且要真的傳資料。
6. **偶發失敗要連續跑，而且要留 log。** 測一兩次看不出約一成的失敗率。測試腳本應該在還原環境之前就先把兩端的 log 存下來。

## 附錄

### A. 常用指令

```bash
# P2P device 是否建立成功
iw dev | grep -B3 P2P-device

# 韌體版本與錯誤
dmesg | grep -E "Firmware: BCM|timeout occurred|error \(-52\)|fw_crashed"

# 用 D-Bus 直接建立 GO，不需要對端，可驗證問題 1、3、4
S=fi.w1.wpa_supplicant1
I=$(busctl tree --list $S | grep -E "Interfaces/[0-9]+$" | head -1)
busctl call $S $I $S.Interface.P2PDevice GroupAdd 'a{sv}' 0

# 搜尋裝置，可驗證問題 2
busctl call $S $I $S.Interface.P2PDevice Find 'a{sv}' 1 Timeout i 40
busctl get-property $S $I $S.Interface.P2PDevice Peers

# 對端（wpa_cli）：go_intent=0 讓板子當 GO，15 讓板子當 client
wpa_cli -i <iface> p2p_find
wpa_cli -i <iface> p2p_connect <板子的 P2P MAC> pbc go_intent=0 freq=2437
```

### B. 參考資料

- Linux：`drivers/net/wireless/broadcom/brcm80211/brcmfmac/`
  - `p2p.c`：`brcmf_p2p_create_p2pdev()`、`brcmf_p2p_escan()`
  - `core.c`：`brcmf_configure_arp_nd_offload()`
  - `cfg80211.c`：`brcmf_cfg80211_add_key()`、`brcmf_cfg80211_disconnect()`、`brcmf_notify_connect_status()`
  - `fweh.c`：`brcmf_fweh_handle_if_event()`
- bcmdhd：`wl_cfgp2p.c`（`wl_cfgp2p_get_disc_idx()`）、`wl_cfg80211.c`（cipher 對照表）、`include/wlioctl_defs.h`（`CRYPTO_ALGO_BIP`）
- 同一顆晶片的 SDIO 問題：[`imx8mp-brcmfmac-bcm43752-sdio-crc-f2-blocksize-analysis.md`](imx8mp-brcmfmac-bcm43752-sdio-crc-f2-blocksize-analysis.md)
