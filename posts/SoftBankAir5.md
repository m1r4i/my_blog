---
title: 'SoftBank Air 5にOpenWrtを入れた話'
date: '2026-12-12'
category: 'ネットワーク'
smallTalk: 'かつてSoftBank Air 5だったもの'
---
# 6じゃなくて5  
SoftBank Air 6がOpenWrt化可能なのは知っていましたが，高くて手が出ないためひとまず5を購入．  
メモリが500MB, ユーザーが利用できるのはこちらの環境では362.41MBほどでした．  
さらに面白いことにSIMのモデムの方にも独立したLinuxが載っていてCPUなどのリソースも全く別となっている様でした．  
メインの筐体とは内部でUSBとPCIeで接続されています．  
簡単な概要は以下に:  
<small>※カーネル/OSは入れ替え後のもの</small>  
## ホスト側  
| 項目 | スペック |
| --- | --- |
| 機種 / Device Tree | `OPPO CKB01` (`oppo,ckb01`, `qcom,ipq8074`) |
| SoC | Qualcomm IPQ8074 (`hw2.0`, Target: `qualcommax/ipq807x`) |
| CPU アーキテクチャ | ARM Cortex-A53 64-bit (`aarch64`, ARMv8 / r0p4, `0x41`/`0xd03`) |
| コア数 | 4 コア (Quad-Core SMP) |
| 動作クロック | 1.0176 GHz – 2.208 GHz (`schedutil` ガバナ) |
| CPU 拡張命令 | `fp`, `asimd` (NEON), `evtstrm`, `aes`, `pmull`, `sha1`, `sha2`, `crc32`, `cpuid` |
| OS / カーネル | OpenWrt SNAPSHOT (`r0+36969-41de77d1a0`) / Linux `6.18.55` (aarch64) |
| 物理 RAM | 512 MiB (`524,288 KiB`) |
| 予約領域（NSS / WCNSS 等） | `167,448 KiB`（内訳に `nss@40000000`: 16 MiB、`wcnss@4b000000`: 95 MiB を含む） |
| Linux 利用可能 RAM (`MemTotal`) | 371,112 KiB（約 362.4 MiB） |
| ルートファイルシステム | initramfs `tmpfs`（181.2 MiB 上限、設定はモデム側 `/data/ckb01-settings.tgz` へ保存） |
| 内蔵フラッシュ (SPI-NOR) | GigaDevice `gd25lq32`（JEDEC ID `c86016`, 32 Mbit = 4 MiB）<br>MTD 11 パーティション計 `3,211,264 B`（3.06 MiB：`SBL1`, `MIBIB`, `QSEE`, `DEVCFG`, `RPM`, `CDT`, `APPSBLENV`, `APPSBL`, `ART`, `OEM`, `CRASH`） |
| 有線 LAN (`lan1`, `lan2`) | 2 ポート（`qca-ppe` `3a000000.ppe` + Qualcomm QCA8075 PHY、`phy/psgmii` 接続） |
| Wi-Fi チップ / ドライバ | IPQ8074 内蔵 Wi-Fi 6 (`ath11k`, FW `WLAN.HK.2.9.0.1-02146-QCAHKSWPL_SILICONZ-1`) |
| Wi-Fi 5 GHz (`phy0`) | IEEE 802.11a/n/ac/ax（Wi-Fi 6） / 4×4 MIMO（4 ストリーム）<br>帯域幅: 20 / 40 / 80 / 160 MHz（VHT MCS 0–9、HE MCS 0–11）<br>対応 Ch: 36–64, 100–144（DFS レーダー検知対応、最大 23.0 dBm） |
| Wi-Fi 2.4 GHz (`phy1`) | IEEE 802.11b/g/n/ax（Wi-Fi 6） / 4×4 MIMO（4 ストリーム）<br>帯域幅: 20 / 40 MHz（HT MCS 0–31、HE MCS 0–11）<br>対応 Ch: 1–13（最大 23.0 dBm） |
| PCIe（モデム接続） | `0000:00:00.0` (`17cb:1002`) ↔ `0000:01:00.0` (`17cb:0306` Foxconn SDX55)<br>実リンク: PCIe Gen3 ×1 (8.0 GT/s × 1)（モデム側最大 Gen4 ×2 / 16.0 GT/s × 2 対応） |
| USB コントローラ | `dwc3-qcom` xHCI × 2 系統（各 USB 2.0 480 Mbps + USB 3.0 5 Gbps ルートハブ）<br>接続機器: `usb 1-1` 外部 USB メモリ (480M)、`usb 3-1` モデム USB Gadget `05c6:f000` (480M, 35 MiB ブート領域) |
| WWAN / MHI ポート | `mhi_swip0`（モデム制御用 IP 網）、`mhi_hwip0`、`/dev/wwan0qmi0`、`/dev/wwan0mbim0`、`/dev/wwan0qcdm0` |
| 温度センサ (`thermal_zone`) | 12 ゾーン（`cpu0`–`cpu3`, `cluster`, `nss-top`, `nss0`, `nss1`, `wcss-phya0/a1`, `wcss-phyb0/b1`、実測約 49–51 °C） |
| GPIO | 70 ピン（`gpiochip0`, `1000000.pinctrl`） |
| 物理ボタン | 3 個（`level`, `reset`, `wps`） |
| LED チャンネル | 11 チャンネル（`blue:indicator-1/2/3`, `red:indicator-1`, `blue/green/red:mobile`, `green/red:sim`, `green:status`, `green:wlan`） |

## モデム側（Qualcomm SDX55・ホストとは独立)
<small>※最初からファームウェアとしてLinuxが積まれていた</small>  
| 項目 | スペック |
| --- | --- |
| プラットフォーム / Model | `Qualcomm Technologies, Inc. SDXPRAIRIE MTP V2 (LE-CPE)` |
| SoC | Qualcomm Snapdragon X55 (`SDX55` / `SDXPRAIRIE`)<br>`soc_id=357`, `revision=2.0`, `chip_family=0x5e`, `hw_revision=20000` |
| CPU アーキテクチャ | ARM Cortex-A7 32-bit (`armv7l`, ARMv7 / r0p5, `0x41`/`0xc07`) |
| コア数 | 1 コア (Single-Core) |
| 動作クロック | 153.6 MHz – 1.5552 GHz（`performance` ガバナ、常時 1.5552 GHz） |
| CPU 拡張命令 | `half`, `thumb`, `fastmult`, `vfp`, `edsp`, `neon`, `vfpv3`, `tls`, `vfpv4`, `idiva`, `idivt`, `vfpd32`, `lpae`, `evtstrm` |
| OS / カーネル | Embedded Linux `mdm 202405061707` / Linux `4.14.206-perf #1 PREEMPT armv7l` (2024-05-06) |
| 主要ファームウェア | SBL: `BOOT.SBL.4.1-00236` / TZ: `TZ.FU.5.9-00149`<br>MPSS (モデム DSP): `MPSS.HI.2.0.3-00217-SDX55_CPEALL_PACK-1.622165.2.631828.2` |
| Linux 利用可能 RAM (`MemTotal`) | 227,772 KiB（約 222.4 MiB）<br>（`/proc/iomem` 上の Linux `System RAM` 領域は `0x80000000`–`0x907fffff` に分割マップ。残余はモデム DSP・TZ・IPA 等の予約領域） |
| 内蔵 NAND フラッシュ | 512 MiB（`524,288 KiB`、MTD 27 パーティション `mtd0`–`mtd26`、Eraseblock 256 KiB / ページ 4 KiB） |
| 主な MTD / UBIFS 構成 | - `mtd26` (`system` 312.25 MiB) 上の `ubi0`:<br>・`rootfs` (`/`): 100.0 MiB（使用 72.5 MiB）<br>・`usrfs` (`/data`): 146.2 MiB（使用 10.1 MiB、ホスト設定バックアップ保存先）<br>・`cachefs` (`/cache`): 10.5 MiB、`systemrw`: 2.3 MiB、`persist`: 2.3 MiB<br>- `mtd16` (`modem` 97.25 MiB) 上の `ubi1`: `/firmware` 79.5 MiB R/O（使用 53.2 MiB）<br>- `mtd21` (`recoveryfs` 33 MiB)、`mtd14`/`mtd19` (`boot`/`recovery` 各 13 MiB)、`mtd2` (`efs2` 11 MiB)、`mtd23` (`factory` 4 MiB) 他 |
| 対応通信方式 (QMI DMS) | 4G LTE / 5G NR (`lte, 5gnr`, `non-simultaneous-cs-ps`) |
| 有効化済み 4G LTE バンド | B1, B8, B41, B42 |
| 有効化済み 5G NR バンド | n3, n77 |
| SIM スロット | 物理 UICC スロット × 2（Slot 1: 挿入済・非アクティブ / Slot 2: 挿入済・アクティブ、両スロットとも `Is eUICC: no`） |
| ホスト連携インターフェース | - `mhi_swip0`: `169.254.10.2/24`（ホスト ↔ モデム間 PCIe/MHI IP リンク、`oatprsync` 同期経路、RTT 約 1.9 ms）<br>- `bridge0`: `192.168.225.1/24`、`rmnet_data0`–`5`、`rmnet_ipa0`<br>- USB Mass Storage Gadget (`05c6:f000`): 35.0 MiB FAT（ホスト起動用 `uImage-initramfs.itb` を格納）<br>- 制御・診断ノード: `/dev/mhi_ctrl`, `/dev/mhi_pipe_*`, `/dev/smd*`, `/dev/ttyGS0`, `/dev/ttyMSM0` |
| モデム Linux (`thermal_zone`) | 47 ゾーン（`thermal_zone0`–`46`：`cpu0-0`, `mdm-q6`, `ipa`, `aoss0`, `mdm-core-0/1/2`, `pmxprairie_tz`, `xo-therm`, `pa-therm1/2`, `mcp-therm`, `sim-therm`, `modem-lte-sub6-pa1/2`, `modem-skin`, `modem-ambient` 等、実測約 39–44 °C） |
| QMI TS サービス経由 | 登録 32 センサ（うちアクティブ読取 7 センサ：`pa`, `pa_1`, `sys_therm1/2` 等、最大 42.0 °C） |

# 改造方法  
あまり詳しく書くとあれなのでヒントだけ．  
Micro BのUSBケーブルを用意し，被覆を剥いておく．  
AmazonでUSB-UARTの変換基板を買う．  
[こういうので良い](https://www.amazon.co.jp/dp/B0F4KKRZTR)  
あとはシリアル通信でいい感じに．  

## ヒントたち
- シリアル通信したら起動後すぐに@を連打
- ブートローダはU-Boot
- ウォッチドッグがついており対策しなければ3分間で自動再起動する
- もしAIを使うならAntigravityかGPTで直接シリアル通信させると話がはやい
- モデム側に永続メモリがあるからそこに諸々置くと良いぞ
- 背面のUSBは汎用USB, なんでもさせるし通信もできる
- もし元々入っていた解約済みSimがあるならエリアメールの受信くらいならできる
- Simロックの解除はほぼ不可能, モデル側のファームウェアなどなどを書き換えればできる可能性はあるのと，中国の記事で成功したという主張はあった(真偽は不明)．

# おまけ: 活用法  
UnityのArm64ビルドのゲームをヘッドレスで動かし，マルチプレイのためのサーバとして動作させることができた．  
-> WebGLで動作するゲームを作ってPCなどを繋げば即マルチプレイ可能みたいなことは面白いかもしれない．  
あとはメディアサーバとか諸々できそうではある．  
