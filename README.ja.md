# Awesome Ham Radio（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**アマチュア無線（ハム）**向けの有用なリソースの厳選リストです。免許・団体、バンドプラン、SDR、デジタルモード、ログ、アンテナ、コンテスト、衛星、APRS、そして日本（JARL）の情報を中心にまとめています。できるだけ公式／プロジェクトの耐久性のある URL を優先しています。⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。

## 目次

- [団体・免許](#団体免許)
- [バンドプラン・周波数](#バンドプラン周波数)
- [ソフトウェア無線（SDR）](#ソフトウェア無線sdr)
- [デジタルモード](#デジタルモード)
- [ログ・QSL・アワード](#ログqslアワード)
- [リグコントロール（CAT）](#リグコントロールcat)
- [APRS・パケット](#aprsパケット)
- [衛星](#衛星)
- [アンテナ・伝搬](#アンテナ伝搬)
- [コンテスト](#コンテスト)
- [スポット・アラート](#スポットアラート)
- [DSP・開発ライブラリ](#dsp開発ライブラリ)
- [日本](#日本)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## 団体・免許

規則・試験・政策の入口となる国内外の団体。

- [国際アマチュア無線連合（IARU）（英語）](https://www.iaru.org/) - アマチュア無線の国際的な声。周波数確保とリージョン連携。
- [IARU Region 1（英語）](https://www.iaru-r1.org/) - 欧州・アフリカ・中東・北アジア。
- [IARU Region 2（英語）](https://www.iaru-r2.org/en/) - 南北アメリカ。
- [IARU Region 3（英語）](https://www.iaru-r3.org/) - アジア太平洋（日本を含む）。
- [ARRL（英語）](https://www.arrl.org/) - 米国の全国団体。試験学習、LoTW、コンテスト、QST など。
- [JARL（日本アマチュア無線連盟）](https://www.jarl.org/) - 日本の全国団体（[English](https://www.jarl.org/English/)）。
- [ITU 地上業務関連（英語）](https://www.itu.int/en/ITU-R/terrestrial/Pages/default.aspx) - 国際無線通信規則におけるアマチュア業務の文脈。
- [Ham Exam Trainer（英語）](https://radiobook.ca/trainer/) - カナダと米国のアマチュア無線資格試験向け無料練習ツール。

---

## バンドプラン・周波数

- [IARU Region 1 バンドプラン（英語）](https://www.iaru-r1.org/spectrum/band-plans/) - Region 1 の HF／VHF／UHF バンドプラン文書。
- [IARU Region 2 バンドプラン（英語）](https://www.iaru-r2.org/en/resources/band-plans/) - 米州向けバンドプラン資料。
- [ARRL バンドプラン（英語）](https://www.arrl.org/band-plan) - 米国アマチュアの割当と注記。
- [JARL バンドプラン](https://www.jarl.org/Japanese/A_Shiryo/A-3_Band_Plan/A-3-0.htm) - 日本のアマチュア無線バンドプラン（現行版は令和7年7月17日施行、PDF あり）。

---

## ソフトウェア無線（SDR）

受信（および送受信）向けソフトウェアとハードウェア生態系。

- [GNU Radio（英語）](https://www.gnuradio.org/) ![GitHub stars](https://img.shields.io/github/stars/gnuradio/gnuradio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F02%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gnuradio/gnuradio?style=flat) - ソフトウェア無線向け信号処理ブロックのオープンソース・ツールキット。（[GitHub](https://github.com/gnuradio/gnuradio)）
- [SDRangel（英語）](https://www.sdrangel.org/) ![GitHub stars](https://img.shields.io/github/stars/f4exb/sdrangel?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/f4exb/sdrangel?style=flat) - マルチプラットフォームの Rx／Tx SDR アプリ（Airspy、BladeRF、HackRF、LimeSDR、PlutoSDR、RTL-SDR など）。（[GitHub](https://github.com/f4exb/sdrangel)）
- [SDR++（英語）](https://www.sdrpp.org/) ![GitHub stars](https://img.shields.io/github/stars/AlexandreRouma/SDRPlusPlus?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2022%2F11%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/AlexandreRouma/SDRPlusPlus?style=flat) - 軽量でシンプルなクロスプラットフォームのオープンソース SDR 受信ソフト。対応ハードウェアが豊富。（[GitHub](https://github.com/AlexandreRouma/SDRPlusPlus)）
- [Gqrx（英語）](https://www.gqrx.dk/) ![GitHub stars](https://img.shields.io/github/stars/gqrx-sdr/gqrx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F05%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gqrx-sdr/gqrx?style=flat) - GNU Radio と Qt ベースのオープンソース SDR 受信機。（[GitHub](https://github.com/gqrx-sdr/gqrx)）
- [CubicSDR（英語）](https://cubicsdr.com/) ![GitHub stars](https://img.shields.io/github/stars/cjcliffe/CubicSDR?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2022%2F02%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/cjcliffe/CubicSDR?style=flat) - クロスプラットフォーム SDR アプリ。（[GitHub](https://github.com/cjcliffe/CubicSDR)）
- [OpenWebRX+（英語）](https://fms.komkon.org/OWRX/) ![GitHub stars](https://img.shields.io/github/stars/luarvique/openwebrx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/luarvique/openwebrx?style=flat) - OpenWebRX の拡張フォーク。ブラウザから使える複数ユーザー対応 SDR 受信機で、多数のデコーダを内蔵。（[GitHub](https://github.com/luarvique/openwebrx)）
- [SoapySDR（英語）](https://github.com/pothosware/SoapySDR) ![GitHub stars](https://img.shields.io/github/stars/pothosware/SoapySDR?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/pothosware/SoapySDR?style=flat) - ベンダー非依存の SDR サポートライブラリ（ハードウェア抽象化）。
- [RTL-SDR Blog（英語）](https://www.rtl-sdr.com/) - 安価な RTL2832U ドングル周辺のニュース・チュートリアル・ドライバ。
- [Osmocom rtl-sdr（英語）](https://osmocom.org/projects/rtl-sdr/wiki) - 定番の RTL2832U オープンソース SDR スタック。
- [SkyDial（英語）](https://skydialradio.com) - 世界中の公開 KiwiSDR 受信機をブラウザやスマホで聴ける無料の Web アプリ。アカウント不要。

---

## デジタルモード

HF／VHF で人気の弱信号・キーボード系モード。

- [WSJT-X（英語）](https://wsjtx.github.io/wsjtx/) ![GitHub stars](https://img.shields.io/github/stars/WSJTX/wsjtx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/WSJTX/wsjtx?style=flat) - FT8、FT4、WSPR、JT65、Q65、MSK144 などの公式ホーム（K1JT／WSJT 開発チーム）。2026 年からの 3.x 系で FT8 並列デコードや全二重運用に対応。（[Downloads](https://wsjtx.github.io/wsjtx/downloads.html)）·（[GitHub](https://github.com/WSJTX/wsjtx)）
- [FT4／FT8 プロトコル解説（QEX）（英語）](https://wsjt.sourceforge.io/FT4_FT8_QEX.pdf) - FT4／FT8 の設計メモ。
- [JS8Call（英語）](https://js8call.com/) ![GitHub stars](https://img.shields.io/github/stars/JS8Call-improved/JS8Call-improved?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/JS8Call-improved/JS8Call-improved?style=flat) - FT8 系の堅牢な FSK 層をベースにしたキーボード・メッセージング。現在は JS8Call-Improved チームが開発を継承（オリジナルのリポジトリはアーカイブ済み）し、3.x 系を公開中。（[GitHub](https://github.com/JS8Call-improved/JS8Call-improved)）
- [fldigi（英語）](http://www.w1hkj.com/) - PSK、RTTY、Olivia、CW など多モードのデジタルモデム群（W1HKJ）。
- [FreeDV（英語）](https://freedv.org/) ![GitHub stars](https://img.shields.io/github/stars/freedv/freedv-gui?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F31-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/freedv/freedv-gui?style=flat) - 一般的な SSB 機で使えるオープンソースの HF デジタル音声。機械学習ベースの RADE モードを含む。（[GitHub](https://github.com/freedv/freedv-gui)）
- [FreeDATA（英語）](https://github.com/DJ2LS/FreeDATA) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/DJ2LS/FreeDATA?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/DJ2LS/FreeDATA?style=flat) - codec2 データモデムで HF 上のファイル・メッセージ送受信を行う、無料のオープンソース・マルチプラットフォームアプリ。
- [GridTracker（英語）](https://gridtracker.org/) - WSJT-X／JTDX 系のマップ・アラート・ログ連携コンパニオン。（[Docs](https://docs.gridtracker.org/latest/)）
- [M17 Project（英語）](https://m17project.org/) - VHF／UHF の音声・データ向けオープンソース・デジタル無線プロトコル（Codec 2）。オープンハードウェアやゲートウェイソフトも開発。
- [OpenRTX（英語）](https://openrtx.org/) ![GitHub stars](https://img.shields.io/github/stars/OpenRTX/OpenRTX?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/OpenRTX/OpenRTX?style=flat) - ハンディ機（TYT MD-380／390、Module17 など）向けのモジュール型オープンソース・ファームウェア。M17 をネイティブにサポート。（[GitHub](https://github.com/OpenRTX/OpenRTX)）
- [ft8_lib（英語）](https://github.com/kgoba/ft8_lib) ![GitHub stars](https://img.shields.io/github/stars/kgoba/ft8_lib?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kgoba/ft8_lib?style=flat) - FT8 エンコード／デコード向け軽量 C ライブラリ。
- [Morse Code World（英語）](https://morsecodeworld.com/) - ブラウザ上のモールス符号化／復号（テキスト・音声・画像）。
- [CWTrainerZero（英語）](https://github.com/gregweir/CWTrainerZero) - Linux 搭載 Cardputer Zero 向けのオフライン・モールス受信練習。

---

## ログ・QSL・アワード

局ログ、電子 QSL、アワード管理。

- [Logbook of The World（LoTW）（英語）](https://www.arrl.org/logbook-of-the-world) - ARRL の電子 QSO 確認システム（TQSL。DXCC／WAS など）。
- [Club Log（英語）](https://clublog.org/) - ログ分析、DXCC 追跡、LoTW Trusted Partner 連携。
- [Wavelog（英語）](https://www.wavelog.org/) ![GitHub stars](https://img.shields.io/github/stars/wavelog/wavelog?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/wavelog/wavelog?style=flat) - モダンなオープンソース Web ログ（Cloudlog 系譜）。LoTW／eQSL 同期、クラブ局、コンテストロガー。（[GitHub](https://github.com/wavelog/wavelog)）
- [Cloudlog（英語）](https://github.com/magicbug/Cloudlog) ![GitHub stars](https://img.shields.io/github/stars/magicbug/Cloudlog?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/magicbug/Cloudlog?style=flat) - 元祖の PHP Web ログ（現在もメンテナンス継続）。Wavelog はそのコミュニティフォーク。
- [QLog（英語）](https://github.com/foldynl/QLog) ![GitHub stars](https://img.shields.io/github/stars/foldynl/QLog?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/foldynl/QLog?style=flat) - Qt 製のオープンソース・クロスプラットフォーム デスクトップロガー。Hamlib リグ制御、LoTW／eQSL／Club Log 同期、WSJT-X 連携。
- [Ham2K Portable Logger（PoLo）（英語）](https://polo.ham2k.com/) ![GitHub stars](https://img.shields.io/github/stars/ham2k/app-polo?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ham2k/app-polo?style=flat) - POTA／SOTA／WWFF や移動運用向けの無料モバイルロガー（iOS／Android）。（[GitHub](https://github.com/ham2k/app-polo)）
- [HamQSO（英語）](https://hamqso.app/) - iOS／Android／Web 対応のログアプリ。ADIF、LoTW／QRZ.com／eQSL へのアップロード、DX クラスタと POTA／SOTA／WWFF のスポット、CAT 制御。基本機能は無料、有料プランあり。
- [Swisslog（英語）](https://www.swisslogforwindows.com/) - 高機能な Windows ログソフト。
- [zLog](https://github.com/jr8ppg/zLog) ![GitHub stars](https://img.shields.io/github/stars/jr8ppg/zLog?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jr8ppg/zLog?style=flat) - 日本で広く使われるコンテスト／一般用ロガー（JR8PPG 系譜）。
- [eQSL.cc（英語）](https://www.eqsl.cc/) - 電子 QSL カード交換。
- [QRZ.com（英語）](https://www.qrz.com/) - コールサイン検索、自己紹介ページ、ログ機能。

---

## リグコントロール（CAT）

- [Hamlib（英語）](https://hamlib.github.io/) ![GitHub stars](https://img.shields.io/github/stars/Hamlib/Hamlib?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Hamlib/Hamlib?style=flat) - 多くのアプリが使うポータブルなリグ制御ライブラリと `rigctl`／`rigctld`。（[GitHub](https://github.com/Hamlib/Hamlib)）
- [flrig（英語）](http://www.w1hkj.com/) - fldigi 向けリグ制御コンパニオン（XML-RPC／CAT）。
- [qdmr（英語）](https://dm3mat.de/software/qdmr/) ![GitHub stars](https://img.shields.io/github/stars/hmatuschek/qdmr?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/hmatuschek/qdmr?style=flat) - 多数の低価格 DMR（および M17）無線機向けオープンソースのコードプラグ編集・書き込みツール（Linux／macOS／Windows）。（[GitHub](https://github.com/hmatuschek/qdmr)）
- [SvxLink（英語）](https://github.com/sm0svx/svxlink) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/sm0svx/svxlink?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sm0svx/svxlink?style=flat) - EchoLink 対応の高機能リピータコントローラ（Linux、Qtel EchoLink クライアント付き）。

---

## APRS・パケット

Automatic Packet Reporting System と関連 TNC。

- [aprs.fi（英語）](https://aprs.fi/) - 定番の APRS-IS トラッキング地図（OH7LZB）。
- [aprs.world（英語）](https://aprs.world/) - 世界地図ベースのライブ APRS。メッセージや多言語 UI。
- [Dire Wolf（英語）](https://github.com/wb2osz/direwolf) ![GitHub stars](https://img.shields.io/github/stars/wb2osz/direwolf?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F11%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/wb2osz/direwolf?style=flat) - ソフトウェア TNC、APRS デジピーター、iGate。
- [Pat（英語）](https://getpat.io/) ![GitHub stars](https://img.shields.io/github/stars/la5nta/pat?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/la5nta/pat?style=flat) - Go 製のクロスプラットフォーム Winlink メールクライアント（Web UI）。AX.25 パケット、ARDOP、VARA、PACTOR に対応し、2026 年に v1.0 に到達。（[GitHub](https://github.com/la5nta/pat)）
- [APRSdroid（英語）](https://github.com/ge0rg/aprsdroid) ![GitHub stars](https://img.shields.io/github/stars/ge0rg/aprsdroid?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ge0rg/aprsdroid?style=flat) - Android 向け APRS クライアント。
- [APRS Track Direct（英語）](https://github.com/qvarforth/trackdirect) ![GitHub stars](https://img.shields.io/github/stars/qvarforth/trackdirect?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/qvarforth/trackdirect?style=flat) - 独自 APRS サイト構築用ツール。
- [Xastir（英語）](https://github.com/Xastir/Xastir) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/Xastir/Xastir?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F03%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Xastir/Xastir?style=flat) - Linux / macOS / FreeBSD 向けの老舗オープンソース APRS クライアント。地図表示、メッセージ、気象、GPS に対応。

---

## 衛星

- [AMSAT（英語）](https://www.amsat.org/) - アマチュア衛星のニュース・状態・教育リソース。
- [SatNOGS（英語）](https://satnogs.org/) - 衛星観測のためのオープンな地上局ネットワーク。（[Wiki](https://wiki.satnogs.org/)）
- [Gpredict（英語）](https://github.com/csete/gpredict) ![GitHub stars](https://img.shields.io/github/stars/csete/gpredict?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/csete/gpredict?style=flat) - リアルタイム衛星追尾・軌道予測。Hamlib 経由でリグ／ローテーター制御（ドップラー補正）が可能。
- [Look4Sat（英語）](https://github.com/rt-bishop/Look4Sat) ![GitHub stars](https://img.shields.io/github/stars/rt-bishop/Look4Sat?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rt-bishop/Look4Sat?style=flat) - Gpredict に着想を得た広告なしの Android 向け衛星追尾・パス予測アプリ（Celestrak／SatNOGS データ、オフライン予測。Google Play／F-Droid で配布）。
- [SatDump（英語）](https://www.satdump.org/) ![GitHub stars](https://img.shields.io/github/stars/SatDump/SatDump?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F11%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/SatDump/SatDump?style=flat) - 汎用の衛星データ処理ソフト。SDR によるライブ受信で気象衛星などをデコード（NOAA APT、Meteor LRPT、GOES など）。2.0 を開発中。（[GitHub](https://github.com/SatDump/SatDump)）
- [CubeSatSim（英語）](https://github.com/alanbjohnston/CubeSatSim) ![GitHub stars](https://img.shields.io/github/stars/alanbjohnston/CubeSatSim?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/alanbjohnston/CubeSatSim?style=flat) - AMSAT の CubeSat シミュレーター。Raspberry Pi ベースの低コストな衛星模型で実際にテレメトリを送信し、教育・STEM デモに使える。
- [IARU 衛星周波数調整（英語）](https://www.iaru.org/reference/satellites/) - アマチュア衛星周波数の調整手順。
- [JARL — アマチュア衛星（English）](https://www.jarl.org/English/) - JARL 経由の日本アマチュア衛星情報。

---

## アンテナ・伝搬

- [ARRL Antenna Book（英語・概要）](https://home.arrl.org/) - アンテナ理論・実践の定番シリーズ（ARRL 経由で販売）。
- [4nec2（英語）](https://www.qsl.net/4nec2/) - Windows 向け無料 NEC-2 アンテナモデラー／最適化ツール。
- [EZNEC（英語）](https://eznec.com/) - グラフィカルな NEC アンテナモデリング。作者 W7EL の引退に伴い販売・サポートを終了し、現在は無料配布（EZNEC Pro/2 v6）。
- [AntennaSim（英語）](https://ea1fuo.github.io/AntennaSim/) ![GitHub stars](https://img.shields.io/github/stars/EA1FUO/AntennaSim?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/EA1FUO/AntennaSim?style=flat) - ブラウザで動く無料の NEC2 アンテナシミュレーター（2026 年登場）。3D 放射パターン、SWR／インピーダンス／スミスチャート、最適化、NanoVNA の .s1p 重ね表示に対応。WebAssembly 単体または Docker で動作。（[GitHub](https://github.com/EA1FUO/AntennaSim)）
- [NanoVNA-Saver（英語）](https://github.com/NanoVNA-Saver/nanovna-saver) ![GitHub stars](https://img.shields.io/github/stars/NanoVNA-Saver/nanovna-saver?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F02%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NanoVNA-Saver/nanovna-saver?style=flat) - NanoVNA の測定データを取得・表示・保存するクロスプラットフォームのデスクトップアプリ（スミスチャート、SWR、リターンロス、校正、Touchstone 出力）。
- [PSK Reporter（英語）](https://pskreporter.info/) - デジタルモードのほぼリアルタイム受信レポート。アンテナ・伝搬の確認に便利。
- [VOACAP Online（英語）](https://www.voacap.com/hf/) - HF 伝搬予測（地点間・カバレッジ）。
- [NOAA SWPC（英語）](https://www.swpc.noaa.gov/) - 米国海洋大気庁の宇宙天気予報センター。HF に影響する太陽・地磁気の予報・警報・指数。
- [RadioBook Antenna Workshop（英語）](https://radiobook.ca/antennas/) - ブラウザで動く無料のアンテナ・給電線設計支援ツール（公開ベータ版）。

---

## コンテスト

- [ARRL Contest Calendar（英語）](https://www.arrl.org/contest-calendar) - ARRL 公式コンテスト日程。
- [WA7BNM Contest Calendar（英語）](https://www.contestcalendar.com/) - 世界のコンテストを網羅したカレンダー。
- [Perfect Clock – contest calendars（英語）](https://perfectclock.cc/ham-radio) - HF・VHF/UHF・RTTY/FT8 コンテストと毎週の CW ミニコンテストを、UTC から現地時刻に変換してタイムライン表示。
- [IARU HF World Championship（英語）](https://www.arrl.org/iaru-hf-championship) - 年次 IARU HF コンテスト（ARRL ページ経由が多い）。
- [CQ World Wide DX Contest（英語）](https://www.cqww.com/) - 大型 DX コンテストシリーズ（CW／SSB／RTTY）。
- [N1MM Logger+（英語）](https://n1mmwp.hamdocs.com/) - CW・フォーン・デジタル対応で世界的に定番の無料 Windows コンテストロガー。
- [Not1MM（英語）](https://github.com/mbridak/not1mm) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/mbridak/not1mm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mbridak/not1mm?style=flat) - Linux / macOS 向けのオープンソース・コンテストロガー（Python / Qt）。N1MM 風の使い勝手の代替。
- [JARL コンテスト](https://www.jarl.org/) - 国内コンテストの日程・規約は JARL サイトを参照。

---

## スポット・アラート

- [HamAlert（英語）](https://hamalert.org/) - DX クラスタ、RBN、SOTA／POTA、WWFF、PSK Reporter などからの設定可能なアラート。
- [DX Summit（英語）](https://www.dxsummit.fi/) - 人気の Web DX クラスタ。
- [SpotMasterDX（英語）](https://spotmasterdx.com/) - Windows 用の無料 DX クラスタクライアント。コールサイン・プリフィックス・エンティティをウォッチパネルに固定、NG3K カレンダーから DXpedition を日付付きで追加、ポップアップと音で通知、LoTW ユーザーを強調表示。コード署名済み、ブラウザでライブデモあり。
- [Reverse Beacon Network（RBN）（英語）](https://www.reversebeacon.net/) - スキマーベースの CW／RTTY スポット網。
- [SOTAWatch（英語）](https://sotawatch.sota.org.uk/) - Summits on the Air のスポット。
- [Parks on the Air（POTA）（英語）](https://parksontheair.com/) - 公園アクティベーションとスポットツール。
- [ShackScreen（英語）](https://github.com/maxhayim/ShackScreen) ![GitHub stars](https://img.shields.io/github/stars/maxhayim/ShackScreen?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/maxhayim/ShackScreen?style=flat) - シャックのテレビ向けの無料・オープンソース（MIT）のランチャー兼ダッシュボード（Android TV、Google TV、Fire TV）。POTA・DXスポット、宇宙天気とバンドコンディション、衛星パス、無線関連Webアプリを表示。
- [OpenHamClock（英語）](https://github.com/accius/openhamclock) ![GitHub stars](https://img.shields.io/github/stars/accius/openhamclock?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/accius/openhamclock?style=flat) - HamClock のオープンソース後継（作者 WB0OEW のサイレントキーに伴い、オリジナルは 2026 年 6 月に動作停止）。コミュニティが保守するリアルタイム・ダッシュボードで、DX クラスタのスポット、伝搬、宇宙天気、地図を表示。ブラウザ、Raspberry Pi キオスク、Docker、Snap で動作。

---

## DSP・開発ライブラリ

自作復調・SDR アプリ・オーディオ処理向け。

- [liquid-dsp（英語）](https://liquidsdr.org/) ![GitHub stars](https://img.shields.io/github/stars/jgaeddert/liquid-dsp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jgaeddert/liquid-dsp?style=flat) - SDR 向けデジタル信号処理ライブラリ。（[GitHub](https://github.com/jgaeddert/liquid-dsp)）
- [FFTW（英語）](https://www.fftw.org/) ![GitHub stars](https://img.shields.io/github/stars/FFTW/fftw3?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2017%2F10%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/FFTW/fftw3?style=flat) - 高速フーリエ変換ライブラリ。（[GitHub](https://github.com/FFTW/fftw3)）
- [Kiss FFT（英語）](https://github.com/mborgerding/kissfft) ![GitHub stars](https://img.shields.io/github/stars/mborgerding/kissfft?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F10%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mborgerding/kissfft?style=flat) - 小さく単純な FFT 実装。
- [RtAudio（英語）](https://www.music.mcgill.ca/~gary/rtaudio/) ![GitHub stars](https://img.shields.io/github/stars/thestk/rtaudio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F08%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/thestk/rtaudio?style=flat) - クロスプラットフォームのリアルタイム音声 I/O API。（[GitHub](https://github.com/thestk/rtaudio)）

---

## 日本

免許、連盟、ログ、国内で特に有用なソフトウェア。

### 免許・行政

- [総務省 電波利用ポータル — アマチュア無線](https://www.tele.soumu.go.jp/j/others/amateur/) - アマチュア無線の公式ポータル。
- [アマチュア局の申請・届出](https://www.tele.soumu.go.jp/j/others/amateur/shinsei/) - 開局・変更などの手続様式。
- [電波利用電子申請](https://www.denpa.soumu.go.jp/) - 無線局の電子申請システム。

### 連盟・イベント

- [JARL](https://www.jarl.org/) - 日本アマチュア無線連盟（ハムフェア、コンテスト、アワードなど）。
- [JARL English](https://www.jarl.org/English/) - 海外向け英語メニュー。

### ソフト・コミュニティ（JA）

- [zLog](https://github.com/jr8ppg/zLog) ![GitHub stars](https://img.shields.io/github/stars/jr8ppg/zLog?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jr8ppg/zLog?style=flat) - 国内で定番のコンテスト／一般用ロガー。
- [nextzlog](https://github.com/nextzlog) - 関連する日本語ログ／コンテストツール群。
- [jr8ppg](https://github.com/jr8ppg) · [StudioZaigo](https://github.com/StudioZaigo) · [ji1udd](https://github.com/ji1udd) - GitHub 上で活発な日本人アマチュア無線開発者。

### ACARS・航空データ（参考）

- [acarsdec（英語）](https://github.com/TLeconte/acarsdec) ![GitHub stars](https://img.shields.io/github/stars/TLeconte/acarsdec?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2022%2F08%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/TLeconte/acarsdec?style=flat) - マルチチャネル ACARS デコーダ（オリジナルのリポジトリはアーカイブ済み。活発にメンテナンスされているフォーク: [f00b4r0/acarsdec](https://github.com/f00b4r0/acarsdec) ![GitHub stars](https://img.shields.io/github/stars/f00b4r0/acarsdec?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/f00b4r0/acarsdec?style=flat)）。
- [JAERO（英語）](https://github.com/jontio/JAERO) ![GitHub stars](https://img.shields.io/github/stars/jontio/JAERO?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2021%2F08%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jontio/JAERO?style=flat) - 航空衛星／ACARS 関連デコーダ。
- [Avicom — ACARS 概要](https://www.avicom.co.jp/service/data-link/) - 国内における ACARS データリンクの解説。

### リグ固有ツール

- [FT-991A interoperability tools（英語）](https://github.com/j0ju/ft991a-interoperability-tools) ![GitHub stars](https://img.shields.io/github/stars/j0ju/ft991a-interoperability-tools?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/j0ju/ft991a-interoperability-tools?style=flat) - Yaesu FT-991A 向け非公式ドキュメント／ツール。
- [RALF FT-991A ExMenu Utils（英語）](https://github.com/AdotGdot/RALF.FT991A.ExMenu.Utils) ![GitHub stars](https://img.shields.io/github/stars/AdotGdot/RALF.FT991A.ExMenu.Utils?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2022%2F03%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/AdotGdot/RALF.FT991A.ExMenu.Utils?style=flat) - FT-991A 拡張メニューのバックアップ／復元。

---

## 関連リスト

- [sindresorhus/awesome（英語）](https://github.com/sindresorhus/awesome) ![GitHub stars](https://img.shields.io/github/stars/sindresorhus/awesome?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sindresorhus/awesome?style=flat) - Awesome のメタリスト。
- [kyleterry/awesome-radio（英語）](https://github.com/kyleterry/awesome-radio) ![GitHub stars](https://img.shields.io/github/stars/kyleterry/awesome-radio?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kyleterry/awesome-radio?style=flat) - より広い無線／SDR 向け Awesome リスト。
- [Awesome Search（英語）](https://awesomelists.calvinjeng.io/) - Awesome リスト横断検索。

---

## コントリビューション

コントリビューション歓迎です。リソース追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式／ドキュメントの耐久性のある URL**、短い説明、継続的にメンテナンスされているプロジェクトを優先してください。製品名・団体名はそのまま。言語や地域が分かるように書くと親切です。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:
- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
