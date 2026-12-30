# Awesome Ham Radio（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**アマチュア無線（ハム）**向けの有用なリソースの厳選リストです。免許・団体、バンドプラン、SDR、デジタルモード、ログ、アンテナ、コンテスト、衛星、APRS、そして日本（JARL）の情報を中心にまとめています。できるだけ公式／プロジェクトの耐久性のある URL を優先しています。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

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

- [GNU Radio（英語）](https://www.gnuradio.org/) ![](https://shvyac.github.io/b/gnuradio/gnuradio.svg) - ソフトウェア無線向け信号処理ブロックのオープンソース・ツールキット。（[GitHub](https://github.com/gnuradio/gnuradio)）
- [SDRangel（英語）](https://www.sdrangel.org/) ![](https://shvyac.github.io/b/f4exb/sdrangel.svg) - マルチプラットフォームの Rx／Tx SDR アプリ（Airspy、BladeRF、HackRF、LimeSDR、PlutoSDR、RTL-SDR など）。（[GitHub](https://github.com/f4exb/sdrangel)）
- [SDR++（英語）](https://www.sdrpp.org/) ![](https://shvyac.github.io/b/AlexandreRouma/SDRPlusPlus.svg) - 軽量でシンプルなクロスプラットフォームのオープンソース SDR 受信ソフト。対応ハードウェアが豊富。（[GitHub](https://github.com/AlexandreRouma/SDRPlusPlus)）
- [Gqrx（英語）](https://www.gqrx.dk/) ![](https://shvyac.github.io/b/gqrx-sdr/gqrx.svg) - GNU Radio と Qt ベースのオープンソース SDR 受信機。（[GitHub](https://github.com/gqrx-sdr/gqrx)）
- [CubicSDR（英語）](https://cubicsdr.com/) ![](https://shvyac.github.io/b/cjcliffe/CubicSDR.svg) - クロスプラットフォーム SDR アプリ。（[GitHub](https://github.com/cjcliffe/CubicSDR)）
- [OpenWebRX+（英語）](https://fms.komkon.org/OWRX/) ![](https://shvyac.github.io/b/luarvique/openwebrx.svg) - OpenWebRX の拡張フォーク。ブラウザから使える複数ユーザー対応 SDR 受信機で、多数のデコーダを内蔵。（[GitHub](https://github.com/luarvique/openwebrx)）
- [SDROxide（英語）](https://github.com/dividebysandwich/sdroxide) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/dividebysandwich/sdroxide.svg) - Rust 製のオープンソースのネイティブ SDR クライアント。CAT／TCI／HPSDR／RTL-SDR／SoapySDR／SDRplay などに対応し、Web リモート UI（WASM）、FT8・RTTY・PSK・SSTV・FreeDV、CW スキマー、ログブック、Winlink、衛星モードを内蔵。
- [Antennaut（英語）](https://antennaut.com) - 約300のデコーダ（FT8、APRS、DMR、ADS-B、衛星など）、ログブック、地図を備えた無料の SDR 受信アプリ。オフラインで動作し、Chrome / Edge または Windows / macOS / Linux アプリで使える。
- [SoapySDR（英語）](https://github.com/pothosware/SoapySDR) ![](https://shvyac.github.io/b/pothosware/SoapySDR.svg) - ベンダー非依存の SDR サポートライブラリ（ハードウェア抽象化）。
- [RTL-SDR Blog（英語）](https://www.rtl-sdr.com/) - 安価な RTL2832U ドングル周辺のニュース・チュートリアル・ドライバ。
- [Osmocom rtl-sdr（英語）](https://osmocom.org/projects/rtl-sdr/wiki) - 定番の RTL2832U オープンソース SDR スタック。
- [SkyDial（英語）](https://skydialradio.com) - 世界中の公開 KiwiSDR 受信機をブラウザやスマホで聴ける無料の Web アプリ。アカウント不要。

---

## デジタルモード

HF／VHF で人気の弱信号・キーボード系モード。

- [WSJT-X（英語）](https://wsjtx.github.io/wsjtx/) ![](https://shvyac.github.io/b/WSJTX/wsjtx.svg) - FT8、FT4、WSPR、JT65、Q65、MSK144 などの公式ホーム（K1JT／WSJT 開発チーム）。2026 年からの 3.x 系で FT8 並列デコードや全二重運用に対応。（[Downloads](https://wsjtx.github.io/wsjtx/downloads.html)）·（[GitHub](https://github.com/WSJTX/wsjtx)）
- [JTDX（英語）](https://github.com/jtdx-project/jtdx) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/jtdx-project/jtdx.svg) - WSJT-X の人気オープンソース派生版。FT8／FT4／JT65／JT9 に対応し、混雑した HF バンドでの高感度な微弱信号デコードで知られる。
- [FT4／FT8 プロトコル解説（QEX）（英語）](https://wsjt.sourceforge.io/FT4_FT8_QEX.pdf) - FT4／FT8 の設計メモ。
- [JS8Call（英語）](https://js8call.com/) ![](https://shvyac.github.io/b/JS8Call-improved/JS8Call-improved.svg) - FT8 系の堅牢な FSK 層をベースにしたキーボード・メッセージング。現在は JS8Call-Improved チームが開発を継承（オリジナルのリポジトリはアーカイブ済み）し、3.x 系を公開中。（[GitHub](https://github.com/JS8Call-improved/JS8Call-improved)）
- [MSHV（英語）](http://lz2hv.org/mshv) - LZ2HV 作の無料・オープンソース（GPLv3）デジタルモードソフト。Windows／Linux 対応。FT8／FT4、MSK144、Q65、JT65 などに対応し、FT8 の複数同時交信も可能。（[SourceForge](https://sourceforge.net/projects/mshv/)）
- [fldigi（英語）](http://www.w1hkj.com/) - PSK、RTTY、Olivia、CW など多モードのデジタルモデム群（W1HKJ）。
- [FreeDV（英語）](https://freedv.org/) ![](https://shvyac.github.io/b/freedv/freedv-gui.svg) - 一般的な SSB 機で使えるオープンソースの HF デジタル音声。機械学習ベースの RADE モードを含む。（[GitHub](https://github.com/freedv/freedv-gui)）
- [FreeDATA（英語）](https://github.com/DJ2LS/FreeDATA) ![](https://shvyac.github.io/b/DJ2LS/FreeDATA.svg) - codec2 データモデムで HF 上のファイル・メッセージ送受信を行う、無料のオープンソース・マルチプラットフォームアプリ。
- [GridTracker（英語）](https://gridtracker.org/) - WSJT-X／JTDX 系のマップ・アラート・ログ連携コンパニオン。（[Docs](https://docs.gridtracker.org/latest/)）
- [M17 Project（英語）](https://m17project.org/) - VHF／UHF の音声・データ向けオープンソース・デジタル無線プロトコル（Codec 2）。オープンハードウェアやゲートウェイソフトも開発。
- [OpenRTX（英語）](https://openrtx.org/) ![](https://shvyac.github.io/b/OpenRTX/OpenRTX.svg) - ハンディ機（TYT MD-380／390、Module17 など）向けのモジュール型オープンソース・ファームウェア。M17 をネイティブにサポート。（[GitHub](https://github.com/OpenRTX/OpenRTX)）
- [ft8_lib（英語）](https://github.com/kgoba/ft8_lib) ![](https://shvyac.github.io/b/kgoba/ft8_lib.svg) - FT8 エンコード／デコード向け軽量 C ライブラリ。
- [Morse Code Translator（英語）](https://translatorcodemorse.com/) - ブラウザ上のモールス符号化／復号（テキスト・音声・画像）。
- [Online Morse Code（英語）](https://onlinemorsecode.com/) - ブラウザで使える無料のモールス符号変換ツール。速度を調整できる CW 音声、WAV ダウンロード、音声の解読、印刷用の符号表、学習ガイドを備える。
- [CWTrainerZero（英語）](https://github.com/gregweir/CWTrainerZero) - Linux 搭載 Cardputer Zero 向けのオフライン・モールス受信練習。

---

## ログ・QSL・アワード

局ログ、電子 QSL、アワード管理。

- [Logbook of The World（LoTW）（英語）](https://www.arrl.org/logbook-of-the-world) - ARRL の電子 QSO 確認システム（TQSL。DXCC／WAS など）。
- [Club Log（英語）](https://clublog.org/) - ログ分析、DXCC 追跡、LoTW Trusted Partner 連携。
- [Wavelog（英語）](https://www.wavelog.org/) ![](https://shvyac.github.io/b/wavelog/wavelog.svg) - モダンなオープンソース Web ログ（Cloudlog 系譜）。LoTW／eQSL 同期、クラブ局、コンテストロガー。（[GitHub](https://github.com/wavelog/wavelog)）
- [Cloudlog（英語）](https://github.com/magicbug/Cloudlog) ![](https://shvyac.github.io/b/magicbug/Cloudlog.svg) - 元祖の PHP Web ログ（現在もメンテナンス継続）。Wavelog はそのコミュニティフォーク。
- [QLog（英語）](https://github.com/foldynl/QLog) ![](https://shvyac.github.io/b/foldynl/QLog.svg) - Qt 製のオープンソース・クロスプラットフォーム デスクトップロガー。Hamlib リグ制御、LoTW／eQSL／Club Log 同期、WSJT-X 連携。
- [Ham2K Portable Logger（PoLo）（英語）](https://polo.ham2k.com/) ![](https://shvyac.github.io/b/ham2k/app-polo.svg) - POTA／SOTA／WWFF や移動運用向けの無料モバイルロガー（iOS／Android）。（[GitHub](https://github.com/ham2k/app-polo)）
- [HamQSO（英語）](https://hamqso.app/) - iOS／Android／Web 対応のログアプリ。ADIF、LoTW／QRZ.com／eQSL へのアップロード、DX クラスタと POTA／SOTA／WWFF のスポット、CAT 制御。基本機能は無料、有料プランあり。
- [Swisslog（英語）](https://www.swisslogforwindows.com/) - 高機能な Windows ログソフト。
- [zLog](https://github.com/jr8ppg/zLog) ![](https://shvyac.github.io/b/jr8ppg/zLog.svg) - 日本で広く使われるコンテスト／一般用ロガー（JR8PPG 系譜）。
- [eQSL.cc（英語）](https://www.eqsl.cc/) - 電子 QSL カード交換。
- [QRZ.com（英語）](https://www.qrz.com/) - コールサイン検索、自己紹介ページ、ログ機能。

---

## リグコントロール（CAT）

- [Hamlib（英語）](https://hamlib.github.io/) ![](https://shvyac.github.io/b/Hamlib/Hamlib.svg) - 多くのアプリが使うポータブルなリグ制御ライブラリと `rigctl`／`rigctld`。（[GitHub](https://github.com/Hamlib/Hamlib)）
- [flrig（英語）](http://www.w1hkj.com/) - fldigi 向けリグ制御コンパニオン（XML-RPC／CAT）。
- [qdmr（英語）](https://dm3mat.de/software/qdmr/) ![](https://shvyac.github.io/b/hmatuschek/qdmr.svg) - 多数の低価格 DMR（および M17）無線機向けオープンソースのコードプラグ編集・書き込みツール（Linux／macOS／Windows）。（[GitHub](https://github.com/hmatuschek/qdmr)）
- [RadioFoundry（英語）](https://radiofoundry.org/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/RadioFoundry/RadioFoundry.svg) - 低価格 DMR 無線機向けの無料（MIT ライセンス）マルチモードファームウェア（DMR Tier II/III、P25、NXDN、YSF、FM、APRS）。ブラウザ上の Web インストーラとコードプラグエディタ付き。（[GitHub](https://github.com/RadioFoundry/RadioFoundry)）
- [SvxLink（英語）](https://github.com/sm0svx/svxlink) ![](https://shvyac.github.io/b/sm0svx/svxlink.svg) - EchoLink 対応の高機能リピータコントローラ（Linux、Qtel EchoLink クライアント付き）。

---

## APRS・パケット

Automatic Packet Reporting System と関連 TNC。

- [aprs.fi（英語）](https://aprs.fi/) - 定番の APRS-IS トラッキング地図（OH7LZB）。
- [aprs.world（英語）](https://aprs.world/) - 世界地図ベースのライブ APRS。メッセージや多言語 UI。
- [Dire Wolf（英語）](https://github.com/wb2osz/direwolf) ![](https://shvyac.github.io/b/wb2osz/direwolf.svg) - ソフトウェア TNC、APRS デジピーター、iGate。
- [Pat（英語）](https://getpat.io/) ![](https://shvyac.github.io/b/la5nta/pat.svg) - Go 製のクロスプラットフォーム Winlink メールクライアント（Web UI）。AX.25 パケット、ARDOP、VARA、PACTOR に対応し、2026 年に v1.0 に到達。（[GitHub](https://github.com/la5nta/pat)）
- [APRSdroid（英語）](https://github.com/ge0rg/aprsdroid) ![](https://shvyac.github.io/b/ge0rg/aprsdroid.svg) - Android 向け APRS クライアント。
- [APRS Track Direct（英語）](https://github.com/qvarforth/trackdirect) ![](https://shvyac.github.io/b/qvarforth/trackdirect.svg) - 独自 APRS サイト構築用ツール。
- [Xastir（英語）](https://github.com/Xastir/Xastir) ![](https://shvyac.github.io/b/Xastir/Xastir.svg) - Linux / macOS / FreeBSD 向けの老舗オープンソース APRS クライアント。地図表示、メッセージ、気象、GPS に対応。

---

## 衛星

- [AMSAT（英語）](https://www.amsat.org/) - アマチュア衛星のニュース・状態・教育リソース。
- [SatNOGS（英語）](https://satnogs.org/) - 衛星観測のためのオープンな地上局ネットワーク。（[Wiki](https://wiki.satnogs.org/)）
- [Gpredict（英語）](https://github.com/csete/gpredict) ![](https://shvyac.github.io/b/csete/gpredict.svg) - リアルタイム衛星追尾・軌道予測。Hamlib 経由でリグ／ローテーター制御（ドップラー補正）が可能。
- [Look4Sat（英語）](https://github.com/rt-bishop/Look4Sat) ![](https://shvyac.github.io/b/rt-bishop/Look4Sat.svg) - Gpredict に着想を得た広告なしの Android 向け衛星追尾・パス予測アプリ（Celestrak／SatNOGS データ、オフライン予測。Google Play／F-Droid で配布）。
- [SatDump（英語）](https://www.satdump.org/) ![](https://shvyac.github.io/b/SatDump/SatDump.svg) - 汎用の衛星データ処理ソフト。SDR によるライブ受信で気象衛星などをデコード（NOAA APT、Meteor LRPT、GOES など）。2.0 を開発中。（[GitHub](https://github.com/SatDump/SatDump)）
- [CubeSatSim（英語）](https://github.com/alanbjohnston/CubeSatSim) ![](https://shvyac.github.io/b/alanbjohnston/CubeSatSim.svg) - AMSAT の CubeSat シミュレーター。Raspberry Pi ベースの低コストな衛星模型で実際にテレメトリを送信し、教育・STEM デモに使える。
- [IARU 衛星周波数調整（英語）](https://www.iaru.org/reference/satellites/) - アマチュア衛星周波数の調整手順。
- [JARL — アマチュア衛星（English）](https://www.jarl.org/English/) - JARL 経由の日本アマチュア衛星情報。

---

## アンテナ・伝搬

- [ARRL Antenna Book（英語・概要）](https://home.arrl.org/) - アンテナ理論・実践の定番シリーズ（ARRL 経由で販売）。
- [4nec2（英語）](https://www.qsl.net/4nec2/) - Windows 向け無料 NEC-2 アンテナモデラー／最適化ツール。
- [EZNEC（英語）](https://eznec.com/) - グラフィカルな NEC アンテナモデリング。作者 W7EL の引退に伴い販売・サポートを終了し、現在は無料配布（EZNEC Pro/2 v6）。
- [AntennaSim（英語）](https://ea1fuo.github.io/AntennaSim/) ![](https://shvyac.github.io/b/EA1FUO/AntennaSim.svg) - ブラウザで動く無料の NEC2 アンテナシミュレーター（2026 年登場）。3D 放射パターン、SWR／インピーダンス／スミスチャート、最適化、NanoVNA の .s1p 重ね表示に対応。WebAssembly 単体または Docker で動作。（[GitHub](https://github.com/EA1FUO/AntennaSim)）
- [NanoVNA-Saver（英語）](https://github.com/NanoVNA-Saver/nanovna-saver) ![](https://shvyac.github.io/b/NanoVNA-Saver/nanovna-saver.svg) - NanoVNA の測定データを取得・表示・保存するクロスプラットフォームのデスクトップアプリ（スミスチャート、SWR、リターンロス、校正、Touchstone 出力）。
- [tosmithchart](https://tosmithchart.com/ja/) - NanoVNA の `.s1p` ファイルや貼り付けたインピーダンス表を表示する無料のブラウザ版スミスチャート（SWR、リターンロス、L-C 整合）。
- [Link Budget Calculator（英語）](https://www.rfelement.com/link-budget-calculator.html) - ブラウザで動く無料のリンクバジェット計算ツール（自由空間伝搬損失・受信電力・最大通信距離）。送信電力、周波数（30〜40,000 MHz）、距離、送受信アンテナ利得、ケーブル損失、受信感度、フェードマージンはすべてユーザー入力。製品カタログや推奨ハードウェアはなく、登録も不要。
- [PSK Reporter（英語）](https://pskreporter.info/) - デジタルモードのほぼリアルタイム受信レポート。アンテナ・伝搬の確認に便利。
- [DXLook（日本語対応）](https://dxlook.com/?lang=ja) - PSK Reporter、WSPRnet、RBN、DX クラスタのスポットを地図に表示する無料の Web アプリ（HF／VHF）。MUF、VOACAP、宇宙天気も確認可能。アカウント不要。
- [VOACAP Online（英語）](https://www.voacap.com/hf/) - HF 伝搬予測（地点間・カバレッジ）。
- [NOAA SWPC（英語）](https://www.swpc.noaa.gov/) - 米国海洋大気庁の宇宙天気予報センター。HF に影響する太陽・地磁気の予報・警報・指数。
- [RadioBook Antenna Workshop（英語）](https://radiobook.ca/antennas/) - ブラウザで動く無料のアンテナ・給電線設計支援ツール（公開ベータ版）。
- [Fallback Atlas RF Calculator（英語）](https://fallbackatlas.com/rf-calculator/) - 4/3 地球モデルの電波見通し距離、同軸給電線の損失（RG-58、RG-8X、RG-213、LMR-240、LMR-400）、VHF・UHF・915 MHz の ERP／EIRP を計算する無料のブラウザ計算ツール。
- [AetherWeather (RealAether)（英語）](https://geebs369.github.io/realaether/) ![](https://shvyac.github.io/b/Geebs369/realaether.svg) - NOAA SWPCのKp・太陽風・フレア、オーロラ見通し、ISS通過、流星群をまとめた無料の公開ダッシュボード。HF / VHF の伝搬判断の確認用。Sky Companion（スマートフォン向けウェブアプリ、https://geebs369.github.io/realaether/sky/）も含む。（[GitHub](https://github.com/Geebs369/realaether)）

---

## コンテスト

- [ARRL Contest Calendar（英語）](https://www.arrl.org/contest-calendar) - ARRL 公式コンテスト日程。
- [WA7BNM Contest Calendar（英語）](https://www.contestcalendar.com/) - 世界のコンテストを網羅したカレンダー。
- [Perfect Clock – contest calendars（英語）](https://perfectclock.cc/ham-radio) - HF・VHF/UHF・RTTY/FT8 コンテストと毎週の CW ミニコンテストを、UTC から現地時刻に変換してタイムライン表示。
- [IARU HF World Championship（英語）](https://www.arrl.org/iaru-hf-championship) - 年次 IARU HF コンテスト（ARRL ページ経由が多い）。
- [CQ World Wide DX Contest（英語）](https://www.cqww.com/) - 大型 DX コンテストシリーズ（CW／SSB／RTTY）。
- [N1MM Logger+（英語）](https://n1mmwp.hamdocs.com/) - CW・フォーン・デジタル対応で世界的に定番の無料 Windows コンテストロガー。
- [Not1MM（英語）](https://github.com/mbridak/not1mm) ![](https://shvyac.github.io/b/mbridak/not1mm.svg) - Linux / macOS 向けのオープンソース・コンテストロガー（Python / Qt）。N1MM 風の使い勝手の代替。
- [JARL コンテスト](https://www.jarl.org/) - 国内コンテストの日程・規約は JARL サイトを参照。

---

## スポット・アラート

- [HamAlert（英語）](https://hamalert.org/) - DX クラスタ、RBN、SOTA／POTA、WWFF、PSK Reporter などからの設定可能なアラート。
- [DX Summit（英語）](https://www.dxsummit.fi/) - 人気の Web DX クラスタ。
- [SpotMasterDX（英語）](https://spotmasterdx.com/) - Windows 用の無料 DX クラスタクライアント。コールサイン・プリフィックス・エンティティをウォッチパネルに固定、DXpedition を日付付きで追加、ポップアップと音で通知、LoTW ユーザーを強調表示。コード署名済み、ブラウザでライブデモあり。
- [Reverse Beacon Network（RBN）（英語）](https://www.reversebeacon.net/) - スキマーベースの CW／RTTY スポット網。
- [SOTAWatch（英語）](https://sotawatch.sota.org.uk/) - Summits on the Air のスポット。
- [Parks on the Air（POTA）（英語）](https://parksontheair.com/) - 公園アクティベーションとスポットツール。
- [ShackScreen（英語）](https://github.com/maxhayim/ShackScreen) ![](https://shvyac.github.io/b/maxhayim/ShackScreen.svg) - シャックのテレビ向けの無料・オープンソース（MIT）のランチャー兼ダッシュボード（Android TV、Google TV、Fire TV）。POTA・DXスポット、宇宙天気とバンドコンディション、衛星パス、無線関連Webアプリを表示。
- [OpenHamClock（英語）](https://github.com/accius/openhamclock) ![](https://shvyac.github.io/b/accius/openhamclock.svg) - HamClock のオープンソース後継（作者 WB0OEW のサイレントキーに伴い、オリジナルは 2026 年 6 月に動作停止）。コミュニティが保守するリアルタイム・ダッシュボードで、DX クラスタのスポット、伝搬、宇宙天気、地図を表示。ブラウザ、Raspberry Pi キオスク、Docker、Snap で動作。

---

## DSP・開発ライブラリ

自作復調・SDR アプリ・オーディオ処理向け。

- [liquid-dsp（英語）](https://liquidsdr.org/) ![](https://shvyac.github.io/b/jgaeddert/liquid-dsp.svg) - SDR 向けデジタル信号処理ライブラリ。（[GitHub](https://github.com/jgaeddert/liquid-dsp)）
- [FFTW（英語）](https://www.fftw.org/) ![](https://shvyac.github.io/b/FFTW/fftw3.svg) - 高速フーリエ変換ライブラリ。（[GitHub](https://github.com/FFTW/fftw3)）
- [Kiss FFT（英語）](https://github.com/mborgerding/kissfft) ![](https://shvyac.github.io/b/mborgerding/kissfft.svg) - 小さく単純な FFT 実装。
- [RtAudio（英語）](https://www.music.mcgill.ca/~gary/rtaudio/) ![](https://shvyac.github.io/b/thestk/rtaudio.svg) - クロスプラットフォームのリアルタイム音声 I/O API。（[GitHub](https://github.com/thestk/rtaudio)）
- [kym-rf-math（英語）](https://github.com/Kymopsis/rf-math) ![](https://shvyac.github.io/b/Kymopsis/rf-math.svg) - RF 計算式の MIT ライセンスライブラリ（JavaScript／Python、検証テスト付き）。VSWR／リターンロス、dBm／W／V 換算、同軸インピーダンス、アッテネーター、自由空間損失、リンクバジェットに対応。（[ブラウザ版計算ツール](https://kymopsis.com/tools/)）
- [koch-morse-data（英語）](https://github.com/simplemorse/koch-morse-data) ![](https://shvyac.github.io/b/simplemorse/koch-morse-data.svg) - モールス練習ソフト作成向けのパブリックドメイン（CC0）データ。Koch 法のレッスン順、各文字の符号、レッスン別の練習用単語（JSON／CSV）。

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

- [zLog](https://github.com/jr8ppg/zLog) ![](https://shvyac.github.io/b/jr8ppg/zLog.svg) - 国内で定番のコンテスト／一般用ロガー。
- [nextzlog](https://github.com/nextzlog) - 関連する日本語ログ／コンテストツール群。
- [jr8ppg](https://github.com/jr8ppg) · [StudioZaigo](https://github.com/StudioZaigo) · [ji1udd](https://github.com/ji1udd) - GitHub 上で活発な日本人アマチュア無線開発者。

### ACARS・航空データ（参考）

- [acarsdec（英語）](https://github.com/TLeconte/acarsdec) ![](https://shvyac.github.io/b/TLeconte/acarsdec.svg) - マルチチャネル ACARS デコーダ（オリジナルのリポジトリはアーカイブ済み。活発にメンテナンスされているフォーク: [f00b4r0/acarsdec](https://github.com/f00b4r0/acarsdec) ![](https://shvyac.github.io/b/f00b4r0/acarsdec.svg)）。
- [JAERO（英語）](https://github.com/jontio/JAERO) ![](https://shvyac.github.io/b/jontio/JAERO.svg) - 航空衛星／ACARS 関連デコーダ。
- [Avicom — ACARS 概要](https://www.avicom.co.jp/service/data-link/) - 国内における ACARS データリンクの解説。

### リグ固有ツール

- [FT-991A interoperability tools（英語）](https://github.com/j0ju/ft991a-interoperability-tools) ![](https://shvyac.github.io/b/j0ju/ft991a-interoperability-tools.svg) - Yaesu FT-991A 向け非公式ドキュメント／ツール。
- [RALF FT-991A ExMenu Utils（英語）](https://github.com/AdotGdot/RALF.FT991A.ExMenu.Utils) ![](https://shvyac.github.io/b/AdotGdot/RALF.FT991A.ExMenu.Utils.svg) - FT-991A 拡張メニューのバックアップ／復元。

---

## 関連リスト

- [sindresorhus/awesome（英語）](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - Awesome のメタリスト。
- [kyleterry/awesome-radio（英語）](https://github.com/kyleterry/awesome-radio) ![](https://shvyac.github.io/b/kyleterry/awesome-radio.svg) - より広い無線／SDR 向け Awesome リスト。
- [Awesome Search（英語）](https://awesomelists.calvinjeng.io/) - Awesome リスト横断検索。

---

## コントリビューション

コントリビューション歓迎です。リソース追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式／ドキュメントの耐久性のある URL**、短い説明、継続的にメンテナンスされているプロジェクトを優先してください。製品名・団体名はそのまま。言語や地域が分かるように書くと親切です。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:
- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
