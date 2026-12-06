# FlexJam rp2gw1

RP2350B と Gowin GW1NZ-1 を 1 枚に載せたブレイクアウトボードです。マイコンと FPGA を 18 本のバス (MFBUS) で直結し、残りの I/O はすべてピンヘッダに引き出しています。

> [!NOTE]
> このドキュメントは回路図 ([kicad/flexjam-rp2gw1.kicad_sch](kicad/flexjam-rp2gw1.kicad_sch)) から抽出した仕様です。基板は設計中で、内容は変更される可能性があります。

## 概要

| 項目 | 内容 |
|---|---|
| マイコン | RP2350B (QFN-80、GPIO 48 本) |
| FPGA | GW1NZ-LV1QN48C6/I5 (コア 1.2V、内蔵 Flash から起動) |
| Flash | W25Q128JV (16MB、QSPI) |
| PSRAM | APS6404L-3SQR (8MB、QSPI、CS は GPIO47) |
| マイコン用クロック | 12MHz 水晶 |
| FPGA 用クロック | RP2350B から供給 (GPIO21)、またはオプションの 27MHz 発振器 |
| USB | Type-C (USB 2.0、RP2350B に接続) |
| 電源 | USB VBUS または VSYS ピンから給電、昇降圧 DC/DC で 3.3V を生成 |
| スイッチ | RUN (リセット)、BOOTSEL |
| LED | 電源 LED (3V3) |
| ピンヘッダ | J1 (2×16)、J2 (2×12)、J3 (2×16)、2.54mm ピッチ、未実装 |

## 電源

```
USB VBUS ── ポリヒューズ ──┬── ショットキー ──┬── 昇降圧 DC/DC ──┬── 3V3
                          │                 │   (TPS63802)    │
                        VBUS ピン         VSYS ピン            ├── RP2350B、Flash、PSRAM
                                                              ├── FPGA VCCX、VCCIO0
                                                              ├── 0Ω ── FPGA VCCIO1
                                                              └── LDO (1.2V) ── FPGA VCC
```

| 電源 | 電圧 | 説明 |
|---|---|---|
| VBUS | 5V | USB コネクタの VBUS (ポリヒューズ通過後)。J1 の 2 番ピンに出ています。 |
| VSYS | - | DC/DC の入力。VBUS からショットキーダイオード経由で供給されます。J1 の 1 番ピンから外部給電もできます。 |
| 3V3 | 3.3V | 基板全体の主電源。J1 と J3 に出ています。 |
| RP_1V1 | 1.1V | RP2350B のコア電源。RP2350B 内蔵のスイッチングレギュレータで生成します。 |
| GW_VCC | 1.2V | FPGA のコア電源。3V3 から LDO (TLV75512) で生成します。 |
| GW_VCCIO1 | 1.8〜3.3V | FPGA Bank1 の I/O 電源。初期状態では 0Ω 抵抗で 3V3 に接続されています。 |

### 電源制御

- **3V3EN** (J1 の 3 番ピン): 10kΩ で VSYS にプルアップされています。Low にすると 3.3V の DC/DC が停止します。
- **FPGA コア電源の順序**: 1.2V の LDO は DC/DC のパワーグッド信号で有効になります。3.3V が立ち上がったあとに 1.2V が入ります。
- **GW_SD** (GPIO39): High にすると FPGA のコア電源 (1.2V) を遮断します。100kΩ でプルダウンされているので、初期状態では FPGA は動作します。Low に戻すと FPGA は内蔵 Flash から再起動します。
- **DC/DC の動作モード** (JP1): 初期状態は省電力モードです。スイッチングノイズが問題になる場合は、JP1 を VSYS 側につなぎ替えると固定周波数 (PWM) モードになります。

### VCCIO1 の変更

FPGA Bank1 の I/O 電圧を 3.3V 以外にする場合は、0Ω 抵抗 (R46) を取り外し、J3 の 8 番ピン (VCCIO1) に外部から給電します。

- 対応電圧は 1.2〜3.3V です。ただしオプションの発振器を使う場合は 1.8V 以上が必要です。
- **VCCIO1 は 3V3 以下を常に保ってください。** 3V3 が立ち上がる前に VCCIO1 を印加すると、FPGA に大きなリーク電流が流れます。
- VCCIO1 が未給電だと FPGA は起動しません。
- R46 を外したあとで 3.3V に戻したい場合は、J3 の 6 番 (3V3) と 8 番 (VCCIO1) をジャンパで短絡します。

## MFBUS (RP2350B ⇔ FPGA)

RP2350B の GPIO20〜37 と FPGA の Bank0 (3.3V) を 18 本で接続しています。各信号には RP2350B 側に 47Ω の直列抵抗が入り、FPGA 側のノードがピンヘッダにも出ています。

| MFBUS | RP2350B | FPGA ピン | FPGA 側の機能 | ヘッダ | 基板上の抵抗 |
|---|---|---|---|---|---|
| 0 | GPIO20 | 48 | IOT9B / RECONFIG_N | J2-11 | 10kΩ プルアップ |
| 1 | GPIO21 | 47 | IOT10A / GCLKT_0 | J2-12 | |
| 2 | GPIO22 | 35 | IOT17B | J2-13 | |
| 3 | GPIO23 | 38 | IOT17A | J2-14 | |
| 4 | GPIO24 | 39 | IOT16B | J2-15 | |
| 5 | GPIO25 | 40 | IOT16A | J2-16 | |
| 6 | GPIO26 | 41 | IOT15B | J2-17 | |
| 7 | GPIO27 | 42 | IOT14B / MODE1 | J2-18 | 1kΩ プルダウン |
| 8 | GPIO28 | 43 | IOT14A / MODE0 | J2-19 | 1kΩ プルダウン |
| 9 | GPIO29 | 6 | IOT9A / SCLK | J2-20 | |
| 10 | GPIO30 | 8 | IOT10B / GCLKC_0 | J2-21 | |
| 11 | GPIO31 | 5 | IOT8A / TDI | J3-1 | |
| 12 | GPIO32 | 7 | IOT8B / TDO | J3-3 | |
| 13 | GPIO33 | 3 | IOT7B / TCK | J3-5 | 4.7kΩ プルダウン |
| 14 | GPIO34 | 4 | IOT7A / TMS | J3-7 | |
| 15 | GPIO35 | 45 | IOT12B / READY | J2-22 | 10kΩ プルアップ |
| 16 | GPIO36 | 46 | IOT12A / DONE | J2-23 | 10kΩ プルアップ |
| 17 | GPIO37 | 44 | IOT13A / JTAGSEL_N | J2-24 | 10kΩ プルアップ |

### FPGA へのクロック供給

MFBUS1 は FPGA のグローバルクロック入力 (GCLKT_0) につながっています。RP2350B の GPIO21 はクロック出力機能 (CLOCK GPOUT0) を持つので、RP2350B から FPGA にクロックを供給できます。

### FPGA のコンフィギュレーション

- **起動モード**: MODE[1:0] = 00 (AUTO BOOT) に固定されていて、電源投入時に内蔵 Flash から起動します。MODE1/MODE0 を High にするプルアップ抵抗 (R36、R38) と、RECONFIG_N のプルダウン抵抗 (R45) のパターンがありますが、未実装です。
- **JTAG**: J3 の 1・3・5・7 番ピン (TDI、TDO、TCK、TMS) に外部の書き込み器を接続できます。同じ信号が MFBUS11〜14 として RP2350B にもつながっているので、RP2350B から書き込むこともできます。
- **再コンフィギュレーション**: MFBUS0 (RECONFIG_N) に Low パルスを与えると、FPGA は Flash から再起動します。

### コンフィギュレーション用ピンを通信に使う場合の制約

MFBUS1〜6、9、10 の 8 本は制約なく使えます。それ以外のピンは FPGA のコンフィギュレーション機能と共用なので、次の点に注意してください。

- **バスの衝突**: RP2350B、FPGA、ピンヘッダにつないだ外部機器 (JTAG 書き込み器など) が同じ信号を同時に駆動しないようにするのは、ユーザーの責任です。
- **MFBUS0 (RECONFIG_N)**: 汎用 I/O として使う場合、FPGA 側は出力専用です。コンフィギュレーション中は High である必要があります。
- **MFBUS7、8 (MODE)**: 電源投入時と再コンフィギュレーション時に Low である必要があります。
- **MFBUS15、16 (READY、DONE)**: コンフィギュレーション中に RP2350B から Low を出力すると、FPGA が起動しません。
- **MFBUS11〜14 (JTAG) と MFBUS17 (JTAGSEL_N)**: 両方を同時に汎用 I/O にすることはできません。JTAG ピンを汎用 I/O にした場合、MFBUS17 を Low にすると JTAG 機能に戻ります。

## オプションの発振器

FPGA 用の 27MHz 発振器 (Y2: OT252027MJBA4SL、2.5×2.0mm) を実装できるパターンがあります。発振器本体は未実装で、必要に応じてユーザーが実装します。

- 出力は 22Ω を介して FPGA の 33 番ピン (IOR5A / GCLKT_2 / RPLL_T_in) に入ります。PLL の専用入力ピンです。
- 電源は VCCIO1 から取ります。発振器の動作電圧は 1.8〜3.3V です。
- **GW_OSC_EN** (GPIO38) で出力を制御します。High またはハイインピーダンスで発振、Low で停止 (出力ハイインピーダンス) です。初期状態では発振します。
- IOR5A は J3 の 31 番ピンと共用です。発振器を実装した状態でこのピンを別の用途に使う場合は、GPIO38 を Low にしてください。

## ピンヘッダ

奇数番ピンと偶数番ピンが 2 列に並びます。

### J1 (2×16): 電源、RP2350B

| ピン | 信号 | ピン | 信号 |
|---|---|---|---|
| 1 | VSYS | 2 | VBUS |
| 3 | 3V3EN | 4 | 3V3 |
| 5 | GND | 6 | GND |
| 7 | RUN | 8 | BOOTSEL |
| 9 | GPIO0 | 10 | GPIO1 |
| 11 | GPIO2 | 12 | GPIO3 |
| 13 | GPIO4 | 14 | GPIO5 |
| 15 | GPIO6 | 16 | GPIO7 |
| 17 | GPIO8 | 18 | GPIO9 |
| 19 | GPIO10 | 20 | GPIO11 |
| 21 | GPIO12 | 22 | GPIO13 |
| 23 | GPIO14 | 24 | GPIO15 |
| 25 | GPIO16 | 26 | GPIO17 |
| 27 | GPIO18 | 28 | GPIO19 |
| 29 | GND | 30 | 3V3 |
| 31 | GPIO38 (GW_OSC_EN) | 32 | GPIO39 (GW_SD) |

### J2 (2×12): RP2350B の ADC ピン、SWD、MFBUS

| ピン | 信号 | ピン | 信号 |
|---|---|---|---|
| 1 | GPIO40 (ADC0) | 2 | GPIO41 (ADC1) |
| 3 | GPIO42 (ADC2) | 4 | GPIO43 (ADC3) |
| 5 | SWCLK | 6 | GPIO44 (ADC4) |
| 7 | GND | 8 | GPIO45 (ADC5) |
| 9 | SWDIO | 10 | GPIO46 (ADC6) |
| 11 | MFBUS0 | 12 | MFBUS1 |
| 13 | MFBUS2 | 14 | MFBUS3 |
| 15 | MFBUS4 | 16 | MFBUS5 |
| 17 | MFBUS6 | 18 | MFBUS7 |
| 19 | MFBUS8 | 20 | MFBUS9 |
| 21 | MFBUS10 | 22 | MFBUS15 |
| 23 | MFBUS16 | 24 | MFBUS17 |

### J3 (2×16): FPGA の JTAG、Bank1

Bank1 の信号レベルは VCCIO1 で決まります。カッコ内は FPGA のピン番号です。

| ピン | 信号 | ピン | 信号 |
|---|---|---|---|
| 1 | MFBUS11 (TDI) | 2 | GND |
| 3 | MFBUS12 (TDO) | 4 | GND |
| 5 | MFBUS13 (TCK) | 6 | 3V3 |
| 7 | MFBUS14 (TMS) | 8 | VCCIO1 |
| 9 | IOR2A (9) | 10 | IOR2B (10) |
| 11 | IOR3A (11) | 12 | IOR3B (34) |
| 13 | IOR10A (20) | 14 | IOR10B (13) |
| 15 | IOR6A / MI (31) | 16 | IOR6B / MO (14) |
| 17 | IOR6D / MCLK (15) | 18 | IOR6C / MCS_N (30) |
| 19 | IOR6F (16) | 20 | IOR6E / FASTRD_N (29) |
| 21 | IOR6H (18) | 22 | IOR6G (17) |
| 23 | IOR6J / DOUT (19) | 24 | IOR6I / DIN (28) |
| 25 | IOR7A / GCLKT_3 / SSPI_CS_N (27) | 26 | IOR7B / GCLKC_3 (21) |
| 27 | IOR8A / SO (24) | 28 | IOR8B (23) |
| 29 | IOR9A / SI (22) | 30 | GND |
| 31 | IOR5A / GCLKT_2 / RPLL_T_in (33) | 32 | IOR5B / GCLKC_2 / RPLL_C_in (32) |

## RP2350B の GPIO 割り当て

| GPIO | 用途 |
|---|---|
| 0〜19 | ユーザー用 (J1) |
| 20〜37 | MFBUS0〜17 (FPGA Bank0、J2、J3) |
| 38 | GW_OSC_EN: FPGA 用発振器の制御 (J1-31)。発振器を使わない場合はユーザー用 |
| 39 | GW_SD: FPGA コア電源の遮断 (J1-32) |
| 40〜46 | ユーザー用、ADC0〜6 (J2) |
| 47 | PSRAM のチップセレクト (10kΩ プルアップ) |

そのほかの RP2350B まわりの接続は次のとおりです。

- **BOOTSEL**: スイッチ SW2 と J1 の 8 番ピン。1kΩ を介して Flash のチップセレクトにつながっています。
- **RUN**: スイッチ SW1 と J1 の 7 番ピン。Low でリセットです。
- **SWD**: J2 の 5 番 (SWCLK) と 9 番 (SWDIO)。それぞれ 100Ω の直列抵抗が入っています。

## テストポイント

| TP | 信号 |
|---|---|
| TP1、TP3 | USB CC2、CC1 |
| TP2、TP4 | USB D+、D- |
| TP5 | DC/DC のパワーグッド (FPGA 用 LDO のイネーブル) |
| TP6 | GW_VCC (1.2V) |
| TP7 | RP_1V1 (1.1V) |
