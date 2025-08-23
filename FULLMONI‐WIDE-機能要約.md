# CAN (r_can_rx)

**役割:** 車載ネットワーク CAN バス通信（RX72N の CAN0/CAN1 チャネルを使用）[1]。車体制御ユニット（MoTeCなど）とのデータ授受に使用。

**実装ファイル:** can.c, can.h（アプリケーション側）、Renesas FITドライバ r_can_rx（Smart Configurator生成コード）。

**主な関数:** R_CAN_Create（CANドライバ初期化）[2]、R_CAN_Write/R_CAN_Read（データ送受信）※CAN FIT API、ユーザ定義コールバック関数 my_can_tx0_callback()（送信割込み処理）[3]、my_can_rx0_callback()（受信割込み処理）[4]、my_can_err0_callback()（エラー割込み処理）[5]など。アプリ側ではこれらを登録し、Init_CAN/main_CAN等で使用する。

**備考:** CAN0・CAN1チャネルを有効（CAN2は未使用）、割込み動作（割込みベースで実装）[6]。CAN0/CAN1 割込み優先度レベルはいずれも 2[7]。DMA は使用せず、RX72N の CAN専用割込みで処理。フレームIDモードは標準ID(11bit)固定。伝送処理は割込み内で送信状態チェックしフラグ立てする方式。

# GLCDC (r_glcdc_rx)

**役割:** メインLCDパネルへの表示出力。メモリ上の画面イメージをグラフィックLCDコントローラ経由でパネル表示する[8]。※GUIライブラリ(emWin)と連携して画面描画を行う。

**実装ファイル:** Renesas FITドライバの Smart Configurator 生成コード（r_glcdc_rx モジュール）。特定のアプリケーションコードは少なく、設定値は r_glcdc_rx72n.c/h や r_glcdc_rx_config.h に格納。バックライト制御は別途 MTU3 で実装（LCD_FadeIN/OUT 関数からMTU3への出力）。

**主な関数:** GLCDC の初期化・起動に R_GLCDC_Open()/R_GLCDC_Start()（FIT API）を使用。割込み設定関数 r_glcdc_interrupt_setting() が割り込みのイネーブル制御を行う（垂直同期(VPOS)割込み等）[9]。アプリ側からはバックライトをMTU3で制御し、表示は emWin の API で更新。

**備考:** 割込み優先度は 5（VPOS: 垂直帰線割込み）に設定[10]。DMA は未使用。描画データはメモリから直接GLCDCが転送する（FITモジュール内部で管理）。バックライト用PWMは MTU3 で実装（MTU3.TGRCなどで輝度調整）。

# RIIC0（I2Cチャネル0、Config_RIIC0）

**役割:** I²Cマスタ通信（100/400 kbps）チャネル0。主に外部EEPROM（AT24C16など）への読書きに使用[11][12]。

**実装ファイル:** Config_RIIC0.c, Config_RIIC0.h（Smart Configurator生成コード）。ユーザからは R_Config_RIIC0_Create/Start/Stop で制御し、R_Config_RIIC0_Master_Send, R_Config_RIIC0_Master_Send_Without_Stop, R_Config_RIIC0_Master_Receive 関数で送受信する。

**主な関数:** R_Config_RIIC0_Create()（設定済みクロック・フィルタ・割込み有効化など）[13][14]、R_Config_RIIC0_Start()（送受信割込みをクリア・有効化）[15]、R_Config_RIIC0_Stop()。データ送信/受信関数は R_Config_RIIC0_Master_Send(*), R_Config_RIIC0_Master_Receive など[16]。ユーザコールバック User_CallBack_transmitend0(), User_CallBack_receiveend0(), User_CallBack_receiveerror0() を実装して割込み完了通知を受ける。

**備考:** RIIC0 の割込み（TXI0, RXI0）は優先度 6 に設定[17]。DMA は使用せず割込み駆動。使用タイミングはアプリ起動後の初期読み書き（メインループ内の定期更新も割込み完了待ちで実施）。主に EEPROM を参照して走行データを読み書きする。

# RIIC1（I2Cチャネル1、Config_RIIC1）

**役割:** I²Cマスタ通信チャネル1。車載LEDドライバ（ATtiny85 経由のNeoPixel制御）との通信に使用[18][19]。

**実装ファイル:** Config_RIIC1.c, Config_RIIC1.h（Smart Configurator生成コード）。使い方は RIIC0 と同様。

**主な関数:** R_Config_RIIC1_Create(), R_Config_RIIC1_Start(), R_Config_RIIC1_Stop()、R_Config_RIIC1_Master_Send(*), R_Config_RIIC1_Master_Send_Without_Stop, R_Config_RIIC1_Master_Receive[20]。ユーザコールバック User_CallBack_transmitend1(), User_CallBack_receiveend1(), User_CallBack_receiveerror1() を実装。

**備考:** RIIC1 の割込み（TXI1, RXI1）は優先度 14（高）に設定[21]。DMA 非使用。主に NeoPixel 更新時に使用し、メインループでLED色を設定する際に通信を実行。

# MTU0 (Config_MTU0)

**役割:** 10ms周期タイマ（サイクルタイム用）。システムタイマとしてメインループ内処理の周期判定等に使用する。

**実装ファイル:** Config_MTU0.c, Config_MTU0.h。

**主な関数:** R_Config_MTU0_Create()（MTU0チャネルのモード設定と割込み設定）[22]、R_Config_MTU0_Start()（タイマカウンタ起動、割込み有効化）[23]、R_Config_MTU0_Stop()。割込みハンドラは INTTM00（TGIA0）で、10ms毎に g_int10mscnt を増加させるスケジューラ関数を呼ぶ実装。

**備考:** TGIA0 割込み優先度は 15（最高）に設定[24]。DMA なし。割込み発生後に 10ms カウントフラグをセットし、メインループで表示更新等を行う。

# MTU1 (Config_MTU1)

**役割:** 相変化カウントモードのタイマ。車両エンジン回転数パルス（MTCLKA/Bからのエンコーダパルス）をカウントするために使用。

**実装ファイル:** Config_MTU1.c, Config_MTU1.h。

**主な関数:** R_Config_MTU1_Create()（外部パルス用ノイズフィルタ設定、チャネル1を相変化モードに設定）[25]、R_Config_MTU1_Start()/Stop()（カウンタ開始/停止）。カウンタ値（MTU1.TGRA/TGRB）をアプリ側で直接読み取り、回転数等を算出。

**備考:** 割込みは不使用（優先度無し）。DMA なし。相変化入力ピン MTIOC1A/B（P24/P25）にエンジンの信号を接続している。メインループまたは10msスケジュールでポーリングして回転数を更新する。

# MTU3 (Config_MTU3)

**役割:** PWM出力タイマ（PWMモード1）。LCDパネルバックライト制御用に使用（MTU3 によるデューティ比設定で輝度制御）。

**実装ファイル:** Config_MTU3.c, Config_MTU3.h。

**主な関数:** R_Config_MTU3_Create()（MTU3チャネルをPWM1モードに設定、対応ピンMTIOC3C( PJ3 )を有効化）[26]、R_Config_MTU3_Start()/Stop()（カウンタ開始/停止）。ユーザ関数 LCD_FadeIN/OUT()（TFTLCD102.c）では MTU3.TGRD を直接書き換え PWMデューティ制御を実現している。

**備考:** 割込み無し（照明制御はループ駆動）。DMA なし。PWM周期はTCRで設定（PCLK/256クロック、TGRA/TGRC等でデューティ値）。LCD 調光時に CPU をブロックする手法のため時間がかかる。

# MTU8 (Config_MTU8)

**役割:** 車速パルス検出用タイマ。車両速度センサ（ホール素子等）のパルスをカウントする入力を監視し、1パルス毎に割込みを発生させる。

**実装ファイル:** Config_MTU8.c, Config_MTU8.h。

**主な関数:** R_Config_MTU8_Create()（チャネル8を通常モードに設定、ノイズフィルタ有効、MTIOC8A(PD6)入力を設定）[27]、R_Config_MTU8_Start()/Stop()（カウンタ開始/停止、TGIA8割込み有効化/無効化）[28]。割込みハンドラで速度パルスをカウントする処理を実行する。

**備考:** TGIA8 割込み優先度は 15（最高）[29]。DMA なし。MTIOC8A を外部入力ピンに割り当てている。センサからのフロントエッジ毎に割込みし、メインループまたはカウント変化で速度を計算する。

# A/D Converter (S12AD0)

**役割:** 12ビット A/D コンバータ（シングルスキャンモード）。アナログセンサ入力（AN000–AN007の 8ch）を順次サンプリングし、車体各部の電圧値を読み取る（e.g. 電圧・電流センサなど）。

**実装ファイル:** Config_S12AD0.c, Config_S12AD0.h。

**主な関数:** R_Config_S12AD0_Create()（A/D モジュールをシングルスキャン全チャネルに設定、サンプリング時間設定、割込み有効化[30][31]）、R_Config_S12AD0_Start()/Stop()（変換開始/停止）。アプリ側では S12AD.ADCSR.BIT.ADST=1 で変換開始し、完了待ち後 S12AD.ADDRn レジスタから結果を取得している。

**備考:** A/D変換終了割込み（EOC）を有効化し優先度 15 に設定[32]。ただしメインループでは割込みを使わずポーリングで待機している。DMA 未使用。入力ピン AN0–AN7（P40–P47 に設定）を使用。変換後の値はソフトウェアでフィルタ・平滑化して計算データに反映する。

# RTC（Real Time Clock）

**役割:** 日時・時刻カウンタ機能。サブクロック駆動で経過時間を計測し、メイン処理のキャリブレーションや時計機能に使用（タスク周期キャリブレーション用）。

**実装ファイル:** Config_RTC.c, Config_RTC.h。

**主な関数:** R_Config_RTC_Create()（RTC レジスタ初期化、サブクロック起動処理）[33]、R_Config_RTC_Start()（RTC カウンタ開始）[34]、R_Config_RTC_Stop().

**備考:** 割込み（キャリー割込み等）は使用せずすべて無効化。優先度設定なし。DMA 未使用。アプリでは起動時に R_Config_RTC_Start() でカウンタ開始し、その後必要に応じて日時を読み書きする。システム起動時の時刻保持や長期時系列計測に利用する。

**参考:** Smart Configurator設定およびソースコードより各モジュールの割込みレベルや設定項目を確認した（例：CAN0/1割込みレベル=2[7]、GLCDC割込みレベル=5[10]など）。DMAは本実装で使用しておらず、各モジュールは割込みまたはポーリングで動作させている。各機能とコードの対応関係は上記に示した通りである。

[1] [6] [7] [8] [10] [FULLMONI_WIDE_official.scfg](https://github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/FULLMONI_WIDE_official.scfg)

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/FULLMONI_WIDE_official.scfg

[2] [3] [4] [5] can.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/can.c

[9] r_glcdc_rx72n.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/r_glcdc_rx/src/targets/rx72n/r_glcdc_rx72n.c

[11] [12] [18] [19] main.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/main.c

[13] [14] [15] [16] [17] Config_RIIC0.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_RIIC0/Config_RIIC0.c

[20] [21] Config_RIIC1.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_RIIC1/Config_RIIC1.c

[22] [23] [24] Config_MTU0.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_MTU0/Config_MTU0.c

[25] Config_MTU1.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_MTU1/Config_MTU1.c

[26] Config_MTU3.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_MTU3/Config_MTU3.c

[27] [28] [29] Config_MTU8.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_MTU8/Config_MTU8.c

[30] [31] [32] Config_S12AD0.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_S12AD0/Config_S12AD0.c

[33] [34] Config_RTC.c

**https:** //github.com/tomoya723/FULLMONI-WIDE/blob/bd9444c9333d898e09c2bc9773a72deb23d67e7c/Firmware/src/smc_gen/Config_RTC/Config_RTC.c
