# Awesome Ham Radio

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of useful **amateur / ham radio** resources — licensing & societies, band plans, SDR, digital modes, logging, antennas, contests, satellites, APRS, and the Japan (JARL) scene. Prefer durable official / project URLs. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Organizations & licensing](#organizations--licensing)
- [Band plans & spectrum](#band-plans--spectrum)
- [Software-defined radio (SDR)](#software-defined-radio-sdr)
- [Digital modes](#digital-modes)
- [Logging, QSL & awards](#logging-qsl--awards)
- [Radio control & CAT](#radio-control--cat)
- [APRS & packet](#aprs--packet)
- [Satellites](#satellites)
- [Antennas & propagation](#antennas--propagation)
- [Contests](#contests)
- [Spotting & alerts](#spotting--alerts)
- [DSP & developer libraries](#dsp--developer-libraries)
- [Japan](#japan)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Organizations & licensing

National and international bodies; start here for rules, exams, and advocacy.

- [International Amateur Radio Union (IARU)](https://www.iaru.org/) - Worldwide voice of amateur radio; spectrum advocacy and Region coordination.
- [IARU Region 1](https://www.iaru-r1.org/) - Europe, Africa, Middle East, northern Asia.
- [IARU Region 2](https://www.iaru-r2.org/en/) - The Americas.
- [IARU Region 3](https://www.iaru-r3.org/) - Asia-Pacific (includes Japan).
- [ARRL](https://www.arrl.org/) - US national association; licensing study, LoTW, contests, QST.
- [JARL (Japan Amateur Radio League)](https://www.jarl.org/) - Japan’s national society ([English](https://www.jarl.org/English/)).
- [ITU Amateur Service](https://www.itu.int/en/ITU-R/terrestrial/Pages/default.aspx) - International Radio Regulations context for the amateur service.
- [Ham Exam Trainer](https://radiobook.ca/trainer/) - Free Canadian and U.S. amateur radio exam practice.

---

## Band plans & spectrum

- [IARU Region 1 band plan](https://www.iaru-r1.org/spectrum/band-plans/) - HF / VHF / UHF band-plan documents for Region 1.
- [IARU Region 2 band plan](https://www.iaru-r2.org/en/resources/band-plans/) - Band-plan resources for the Americas.
- [ARRL band plan / frequency allocations](https://www.arrl.org/band-plan) - US amateur allocations and notes.
- [JARL band plan (Japanese)](https://www.jarl.org/Japanese/A_Shiryo/A-3_Band_Plan/A-3-0.htm) - Japan amateur band plan (current edition effective 2025-07-17, PDF).

---

## Software-defined radio (SDR)

Receive (and often transmit) software and hardware ecosystems.

- [GNU Radio](https://www.gnuradio.org/) ![](https://shvyac.github.io/b/gnuradio/gnuradio.svg) - Free & open-source toolkit of signal-processing blocks for software radios. ([GitHub](https://github.com/gnuradio/gnuradio))
- [SDRangel](https://www.sdrangel.org/) ![](https://shvyac.github.io/b/f4exb/sdrangel.svg) - Multi-platform Rx/Tx SDR application (Airspy, BladeRF, HackRF, LimeSDR, PlutoSDR, RTL-SDR, and more). ([GitHub](https://github.com/f4exb/sdrangel))
- [SDR++](https://www.sdrpp.org/) ![](https://shvyac.github.io/b/AlexandreRouma/SDRPlusPlus.svg) - Lightweight, cross-platform open-source SDR receiver with broad hardware support. ([GitHub](https://github.com/AlexandreRouma/SDRPlusPlus))
- [Gqrx](https://www.gqrx.dk/) ![](https://shvyac.github.io/b/gqrx-sdr/gqrx.svg) - Open-source SDR receiver powered by GNU Radio and Qt. ([GitHub](https://github.com/gqrx-sdr/gqrx))
- [CubicSDR](https://cubicsdr.com/) ![](https://shvyac.github.io/b/cjcliffe/CubicSDR.svg) - Cross-platform SDR application. ([GitHub](https://github.com/cjcliffe/CubicSDR))
- [OpenWebRX+](https://fms.komkon.org/OWRX/) ![](https://shvyac.github.io/b/luarvique/openwebrx.svg) - Extended fork of OpenWebRX: browser-based multi-user SDR receiver with many built-in decoders. ([GitHub](https://github.com/luarvique/openwebrx))
- [SDROxide](https://github.com/dividebysandwich/sdroxide) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/dividebysandwich/sdroxide.svg) - Open-source native SDR client written in Rust for many radios (CAT, TCI, HPSDR, RTL-SDR, SoapySDR, SDRplay), with a web remote UI (WASM), built-in FT8 / RTTY / PSK / SSTV / FreeDV, CW skimmer, logbook, Winlink and satellite mode.
- [Antennaut](https://antennaut.com) - Free SDR receiver with nearly 300 decoders (FT8, APRS, DMR, ADS-B, satellites and more), a logbook and maps; works offline in Chrome / Edge or as a Windows / macOS / Linux app.
- [SoapySDR](https://github.com/pothosware/SoapySDR) ![](https://shvyac.github.io/b/pothosware/SoapySDR.svg) - Vendor- and platform-neutral SDR support library (hardware abstraction).
- [RTL-SDR Blog](https://www.rtl-sdr.com/) - News, tutorials, and drivers around low-cost RTL2832U dongles.
- [Osmocom rtl-sdr](https://osmocom.org/projects/rtl-sdr/wiki) - Classic open-source RTL2832U SDR stack.
- [SkyDial](https://skydialradio.com) - Free web app for listening to public KiwiSDR receivers worldwide from a browser or phone, no account needed.

---

## Digital modes

Weak-signal and keyboard modes popular on HF and VHF.

- [WSJT-X](https://wsjtx.github.io/wsjtx/) ![](https://shvyac.github.io/b/WSJTX/wsjtx.svg) - Official home of FT8, FT4, WSPR, JT65, Q65, MSK144, and related modes (K1JT / WSJT Development Team); 3.x series (since 2026) adds parallel FT8 decoding and full-duplex operation. ([Downloads](https://wsjtx.github.io/wsjtx/downloads.html)) · ([GitHub](https://github.com/WSJTX/wsjtx))
- [JTDX](https://github.com/jtdx-project/jtdx) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/jtdx-project/jtdx.svg) - Popular open-source FT8 / FT4 / JT65 / JT9 decoder fork of WSJT-X, known for sensitive weak-signal decoding on crowded HF bands.
- [FT4 / FT8 protocol paper (QEX)](https://wsjt.sourceforge.io/FT4_FT8_QEX.pdf) - Design notes for FT4 and FT8.
- [JS8Call](https://js8call.com/) ![](https://shvyac.github.io/b/JS8Call-improved/JS8Call-improved.svg) - Keyboard messaging built on a robust FSK layer inspired by FT8; now developed by the JS8Call-Improved team (original repo archived), 3.x series. ([GitHub](https://github.com/JS8Call-improved/JS8Call-improved))
- [MSHV](http://lz2hv.org/mshv) - Free, open-source (GPLv3) digital-mode software by LZ2HV for Windows and Linux; supports FT8/FT4, MSK144, Q65, JT65 and more, with multi-stream FT8 operation. ([SourceForge](https://sourceforge.net/projects/mshv/))
- [fldigi](http://www.w1hkj.com/) - Multi-mode digital modem suite (PSK, RTTY, Olivia, CW, and more) by W1HKJ.
- [FreeDV](https://freedv.org/) ![](https://shvyac.github.io/b/freedv/freedv-gui.svg) - Open-source HF digital voice over ordinary SSB rigs, including the ML-based RADE mode. ([GitHub](https://github.com/freedv/freedv-gui))
- [FreeDATA](https://github.com/DJ2LS/FreeDATA) ![](https://shvyac.github.io/b/DJ2LS/FreeDATA.svg) - Free, open-source multi-platform app for sending files and messages over HF using the codec2 data modems.
- [GridTracker](https://gridtracker.org/) - Companion map, alerts, and logging bridge for WSJT-X / JTDX style apps. ([Docs](https://docs.gridtracker.org/latest/))
- [M17 Project](https://m17project.org/) - Open-source digital radio protocol for VHF/UHF voice and data (Codec 2), with open hardware and gateway software.
- [OpenRTX](https://openrtx.org/) ![](https://shvyac.github.io/b/OpenRTX/OpenRTX.svg) - Modular open-source firmware for handheld radios (e.g. TYT MD-380/390, Module17) with native M17 support. ([GitHub](https://github.com/OpenRTX/OpenRTX))
- [ft8_lib](https://github.com/kgoba/ft8_lib) ![](https://shvyac.github.io/b/kgoba/ft8_lib.svg) - Lightweight C library for FT8 encoding/decoding.
- [Morse Code Translator](https://translatorcodemorse.com/) - Browser-based Morse encoder/decoder (text, audio, photos).
- [Online Morse Code](https://onlinemorsecode.com/) - Free browser-based Morse code translator with adjustable-speed CW audio, WAV download, audio decoding, printable chart and learning guides.
- [CWTrainerZero](https://github.com/gregweir/CWTrainerZero) - Offline Morse copying practice for the Linux Cardputer Zero.

---

## Logging, QSL & awards

Station logs, electronic QSL, and award tracking.

- [Logbook of The World (LoTW)](https://www.arrl.org/logbook-of-the-world) - ARRL’s electronic QSO confirmation system (TQSL certificates; DXCC / WAS credit).
- [Club Log](https://clublog.org/) - Log analysis, DXCC tracking, and LoTW Trusted Partner uploads.
- [Wavelog](https://www.wavelog.org/) ![](https://shvyac.github.io/b/wavelog/wavelog.svg) - Modern open-source web logbook (Cloudlog lineage); LoTW / eQSL sync, club stations, contest logger. ([GitHub](https://github.com/wavelog/wavelog))
- [Cloudlog](https://github.com/magicbug/Cloudlog) ![](https://shvyac.github.io/b/magicbug/Cloudlog.svg) - Original PHP web logbook (still maintained); Wavelog is its community fork.
- [QLog](https://github.com/foldynl/QLog) ![](https://shvyac.github.io/b/foldynl/QLog.svg) - Open-source cross-platform desktop logger (Qt) with Hamlib rig control, LoTW / eQSL / Club Log sync, and WSJT-X integration.
- [Ham2K Portable Logger (PoLo)](https://polo.ham2k.com/) ![](https://shvyac.github.io/b/ham2k/app-polo.svg) - Free mobile logger for POTA / SOTA / WWFF and portable operation (iOS / Android). ([GitHub](https://github.com/ham2k/app-polo))
- [HamQSO](https://hamqso.app/) - Logbook app for iOS / Android / web with ADIF, LoTW / QRZ.com / eQSL uploads, DX cluster and POTA / SOTA / WWFF spots, and CAT control; core features free, paid plans add extras.
- [Swisslog](https://www.swisslogforwindows.com/) - Feature-rich Windows logging suite.
- [zLog](https://github.com/jr8ppg/zLog) ![](https://shvyac.github.io/b/jr8ppg/zLog.svg) - Popular Japanese contest / general logger for Windows (JR8PPG lineage).
- [eQSL.cc](https://www.eqsl.cc/) - Electronic QSL card exchange.
- [QRZ.com](https://www.qrz.com/) - Callsign lookup, bio pages, and logbook features.

---

## Radio control & CAT

- [Hamlib](https://hamlib.github.io/) ![](https://shvyac.github.io/b/Hamlib/Hamlib.svg) - Portable radio-control library and `rigctl` / `rigctld` daemons used by many apps. ([GitHub](https://github.com/Hamlib/Hamlib))
- [flrig](http://www.w1hkj.com/) - Rig-control companion to fldigi (XML-RPC / CAT).
- [qdmr](https://dm3mat.de/software/qdmr/) ![](https://shvyac.github.io/b/hmatuschek/qdmr.svg) - Open-source codeplug editor / programmer for many low-cost DMR (and M17) radios on Linux, macOS, and Windows. ([GitHub](https://github.com/hmatuschek/qdmr))
- [RadioFoundry](https://radiofoundry.org/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/RadioFoundry/RadioFoundry.svg) - Free MIT-licensed multi-mode firmware for low-cost DMR radios (DMR Tier II/III, P25, NXDN, YSF, FM, APRS) with a browser-based web installer and codeplug editor. ([GitHub](https://github.com/RadioFoundry/RadioFoundry))
- [SvxLink](https://github.com/sm0svx/svxlink) ![](https://shvyac.github.io/b/sm0svx/svxlink.svg) - Advanced repeater controller software with EchoLink support for Linux, including the Qtel EchoLink client.

---

## APRS & packet

Automatic Packet Reporting System and related TNCs.

- [aprs.fi](https://aprs.fi/) - Classic APRS-IS tracking map (OH7LZB).
- [aprs.world](https://aprs.world/) - Live worldwide APRS map with messaging and multi-language UI.
- [Dire Wolf](https://github.com/wb2osz/direwolf) ![](https://shvyac.github.io/b/wb2osz/direwolf.svg) - Software TNC, APRS digipeater, and iGate.
- [Pat](https://getpat.io/) ![](https://shvyac.github.io/b/la5nta/pat.svg) - Cross-platform Winlink email client (Go) with web UI; supports AX.25 packet, ARDOP, VARA, and PACTOR; reached v1.0 in 2026. ([GitHub](https://github.com/la5nta/pat))
- [APRSdroid](https://github.com/ge0rg/aprsdroid) ![](https://shvyac.github.io/b/ge0rg/aprsdroid.svg) - APRS client for Android.
- [APRS Track Direct](https://github.com/qvarforth/trackdirect) ![](https://shvyac.github.io/b/qvarforth/trackdirect.svg) - Tools to run your own APRS website.
- [Xastir](https://github.com/Xastir/Xastir) ![](https://shvyac.github.io/b/Xastir/Xastir.svg) - Long-running open-source APRS client for Linux / macOS / FreeBSD with mapping, messaging, weather and GPS support.

---

## Satellites

- [AMSAT](https://www.amsat.org/) - Radio Amateur Satellite Corporation — news, status, and educational resources.
- [SatNOGS](https://satnogs.org/) - Open global network of ground stations for observing satellites. ([Wiki](https://wiki.satnogs.org/))
- [Gpredict](https://github.com/csete/gpredict) ![](https://shvyac.github.io/b/csete/gpredict.svg) - Real-time satellite tracking and orbit prediction with Hamlib radio / rotator control (Doppler correction).
- [Look4Sat](https://github.com/rt-bishop/Look4Sat) ![](https://shvyac.github.io/b/rt-bishop/Look4Sat.svg) - Ad-free Android satellite tracker and pass predictor inspired by Gpredict (Celestrak / SatNOGS data, offline prediction; Google Play / F-Droid).
- [SatDump](https://www.satdump.org/) ![](https://shvyac.github.io/b/SatDump/SatDump.svg) - Generic satellite data processing software: live SDR reception and decoding of weather and other satellites (NOAA APT, Meteor LRPT, GOES, and more); 2.0 in development. ([GitHub](https://github.com/SatDump/SatDump))
- [CubeSatSim](https://github.com/alanbjohnston/CubeSatSim) ![](https://shvyac.github.io/b/alanbjohnston/CubeSatSim.svg) - AMSAT CubeSat Simulator: low-cost Raspberry Pi based satellite model that transmits real telemetry, for education and STEM demos.
- [IARU satellite frequency coordination](https://www.iaru.org/reference/satellites/) - How amateur satellite frequencies are coordinated.
- [JARL — Fuji / amateur satellites (English)](https://www.jarl.org/English/) - Japan amateur-satellite notes via JARL.

---

## Antennas & propagation

- [ARRL Antenna Book (shop / overview)](https://home.arrl.org/) - Long-running reference series on antenna theory and practice (editions sold via ARRL).
- [4nec2](https://www.qsl.net/4nec2/) - Free NEC-2 based antenna modeler / optimizer for Windows.
- [EZNEC](https://eznec.com/) - Graphical NEC antenna modeling; now a free download (EZNEC Pro/2 v6), no longer sold or supported since W7EL retired.
- [AntennaSim](https://ea1fuo.github.io/AntennaSim/) ![](https://shvyac.github.io/b/EA1FUO/AntennaSim.svg) - Free browser-based NEC2 antenna simulator (new in 2026): 3D radiation patterns, SWR / impedance / Smith charts, optimizer, NanoVNA .s1p overlay; runs fully in WebAssembly or via Docker. ([GitHub](https://github.com/EA1FUO/AntennaSim))
- [NanoVNA-Saver](https://github.com/NanoVNA-Saver/nanovna-saver) ![](https://shvyac.github.io/b/NanoVNA-Saver/nanovna-saver.svg) - Cross-platform desktop app for capturing, displaying, and saving NanoVNA sweeps (Smith chart, SWR, return loss, calibration, Touchstone export).
- [tosmithchart](https://tosmithchart.com/) - Free browser-based Smith chart for NanoVNA `.s1p` files and pasted impedance tables, with SWR, return loss, and L-C matching; also available in Japanese.
- [Link Budget Calculator](https://www.rfelement.com/link-budget-calculator.html) - Free browser-based FSPL, received-power and maximum-range calculator; transmit power, frequency (30-40,000 MHz), distance, TX/RX antenna gain, cable and additional losses, receiver sensitivity and fade margin are all user-entered, with no product catalogue or recommended hardware. No signup.
- [PSK Reporter](https://pskreporter.info/) - Near-real-time digimode reception reports — great for checking antennas and propagation.
- [DXLook](https://dxlook.com/) - Free web map of HF / VHF spots from PSK Reporter, WSPRnet, RBN, and DX clusters, with MUF, VOACAP, and space-weather views; no account needed.
- [VOACAP Online](https://www.voacap.com/hf/) - HF propagation prediction (Point-to-Point and coverage tools).
- [NOAA SWPC](https://www.swpc.noaa.gov/) - Official space-weather forecasts, alerts, and solar / geomagnetic indices relevant to HF.
- [RadioBook Antenna Workshop](https://radiobook.ca/antennas/) - Free browser-based antenna and feedline planning tools (public beta).
- [Fallback Atlas RF Calculator](https://fallbackatlas.com/rf-calculator/) - Free browser calculator for the 4/3 Earth radio horizon, coax feedline loss (RG-58, RG-8X, RG-213, LMR-240, LMR-400) and ERP/EIRP at VHF, UHF and 915 MHz.
- [AetherWeather (RealAether)](https://geebs369.github.io/realaether/) ![](https://shvyac.github.io/b/Geebs369/realaether.svg) - Free public dashboard of NOAA SWPC Kp, solar wind, flares, aurora outlook, ISS passes, and meteor showers, useful as a quick space-weather check for HF / VHF planning. Includes Sky Companion, a phone web app (https://geebs369.github.io/realaether/sky/). ([GitHub](https://github.com/Geebs369/realaether))

---

## Contests

- [ARRL Contest Calendar](https://www.arrl.org/contest-calendar) - Official ARRL contest dates and links.
- [WA7BNM Contest Calendar](https://www.contestcalendar.com/) - Comprehensive worldwide contest calendar.
- [Perfect Clock – contest calendars](https://perfectclock.cc/ham-radio) - HF, VHF/UHF, RTTY/FT8 and weekly CW contests on a timeline.
- [IARU HF World Championship](https://www.arrl.org/iaru-hf-championship) - Annual IARU HF event (often hosted via ARRL pages).
- [CQ World Wide DX Contest](https://www.cqww.com/) - Major DX contest series (CW / SSB / RTTY).
- [N1MM Logger+](https://n1mmwp.hamdocs.com/) - Widely used free Windows contest logger for CW, phone, and digital modes.
- [Not1MM](https://github.com/mbridak/not1mm) ![](https://shvyac.github.io/b/mbridak/not1mm.svg) - Open-source amateur radio contest logger for Linux and macOS (Python / Qt); a not-N1MM alternative.
- [JARL contests (Japanese)](https://www.jarl.org/) - National contest calendar and rules via JARL.

---

## Spotting & alerts

- [HamAlert](https://hamalert.org/) - Configurable alerts from DX cluster, RBN, SOTA/POTA, WWFF, PSK Reporter, and more.
- [DX Summit](https://www.dxsummit.fi/) - Popular web DX cluster.
- [SpotMasterDX](https://spotmasterdx.com/) - Free Windows DX cluster client: pin calls, prefixes or countries to a watch panel, add announced DXpeditions with their dates, pop-up and sound alerts, LoTW users highlighted; code-signed, with a live browser demo.
- [Reverse Beacon Network (RBN)](https://www.reversebeacon.net/) - Skimmer-based CW / RTTY spotting network.
- [SOTAWatch](https://sotawatch.sota.org.uk/) - Summits on the Air spotting.
- [Parks on the Air (POTA)](https://parksontheair.com/) - Parks activation program and spotting tools.
- [ShackScreen](https://github.com/maxhayim/ShackScreen) ![](https://shvyac.github.io/b/maxhayim/ShackScreen.svg) - Free, open-source (MIT) launcher dashboard for the shack TV (Android TV, Google TV, Fire TV): POTA and DX spots, space weather and band conditions, satellite passes, and your radio web apps.
- [OpenHamClock](https://github.com/accius/openhamclock) ![](https://shvyac.github.io/b/accius/openhamclock.svg) - Open-source, community-maintained successor to HamClock (the original stopped working in June 2026 after its creator WB0OEW became a Silent Key): real-time dashboard with DX cluster spots, propagation, space weather, and maps; runs in a browser, on a Raspberry Pi kiosk, via Docker, or as a Snap.

---

## DSP & developer libraries

Useful when building your own demodulators, SDR apps, or audio tools.

- [liquid-dsp](https://liquidsdr.org/) ![](https://shvyac.github.io/b/jgaeddert/liquid-dsp.svg) - Digital signal processing library aimed at SDRs. ([GitHub](https://github.com/jgaeddert/liquid-dsp))
- [FFTW](https://www.fftw.org/) ![](https://shvyac.github.io/b/FFTW/fftw3.svg) - Fast Fourier Transform library. ([GitHub](https://github.com/FFTW/fftw3))
- [Kiss FFT](https://github.com/mborgerding/kissfft) ![](https://shvyac.github.io/b/mborgerding/kissfft.svg) - Small, simple FFT implementation.
- [RtAudio](https://www.music.mcgill.ca/~gary/rtaudio/) ![](https://shvyac.github.io/b/thestk/rtaudio.svg) - Cross-platform realtime audio I/O API. ([GitHub](https://github.com/thestk/rtaudio))
- [kym-rf-math](https://github.com/Kymopsis/rf-math) ![](https://shvyac.github.io/b/Kymopsis/rf-math.svg) - MIT-licensed RF formulas in plain JavaScript and Python, with reference tests: VSWR / return loss, dBm / watts / volts, coax impedance, attenuator pads, free-space path loss, and link budget. ([Browser calculators](https://kymopsis.com/tools/))
- [koch-morse-data](https://github.com/simplemorse/koch-morse-data) ![](https://shvyac.github.io/b/simplemorse/koch-morse-data.svg) - Public-domain (CC0) Koch lesson order, Morse codes and practice words grouped by lesson, as JSON and CSV, for building Morse trainers.

---

## Japan

Licensing, society, logging, and local software of particular interest to JA operators.

### Licensing & administration

- [総務省 電波利用ポータル — アマチュア無線](https://www.tele.soumu.go.jp/j/others/amateur/) - Official MIC portal for amateur radio.
- [アマチュア局の申請・届出](https://www.tele.soumu.go.jp/j/others/amateur/shinsei/) - Application / notification forms for amateur stations.
- [電波利用電子申請](https://www.denpa.soumu.go.jp/) - Electronic radio-station application system.

### Society & events

- [JARL](https://www.jarl.org/) - 日本アマチュア無線連盟（ハムフェア、コンテスト、アワードなど）.
- [JARL English](https://www.jarl.org/English/) - English menu for international visitors.

### Software & community (JA)

- [zLog](https://github.com/jr8ppg/zLog) ![](https://shvyac.github.io/b/jr8ppg/zLog.svg) - Contest / general logger popular in Japan.
- [nextzlog](https://github.com/nextzlog) - Related Japanese logging / contest tooling.
- [jr8ppg](https://github.com/jr8ppg) · [StudioZaigo](https://github.com/StudioZaigo) · [ji1udd](https://github.com/ji1udd) - Active Japanese amateur-radio developers on GitHub.

### ACARS & aviation data (JA references)

- [acarsdec](https://github.com/TLeconte/acarsdec) ![](https://shvyac.github.io/b/TLeconte/acarsdec.svg) - Multi-channel ACARS decoder (original repo archived; actively maintained fork: [f00b4r0/acarsdec](https://github.com/f00b4r0/acarsdec) ![](https://shvyac.github.io/b/f00b4r0/acarsdec.svg)).
- [JAERO](https://github.com/jontio/JAERO) ![](https://shvyac.github.io/b/jontio/JAERO.svg) - Aero satcom / ACARS related decoder.
- [Avicom — ACARS overview (Japanese)](https://www.avicom.co.jp/service/data-link/) - Industry notes on ACARS data-link use in Japan.

### Radio-specific tooling

- [FT-991A interoperability tools](https://github.com/j0ju/ft991a-interoperability-tools) ![](https://shvyac.github.io/b/j0ju/ft991a-interoperability-tools.svg) - Unofficial docs and tools for Yaesu FT-991A.
- [RALF FT-991A ExMenu Utils](https://github.com/AdotGdot/RALF.FT991A.ExMenu.Utils) ![](https://shvyac.github.io/b/AdotGdot/RALF.FT991A.ExMenu.Utils.svg) - Backup & restore for FT-991A extended menu.

---

## Related lists

- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - The Awesome meta-list.
- [kyleterry/awesome-radio](https://github.com/kyleterry/awesome-radio) ![](https://shvyac.github.io/b/kyleterry/awesome-radio.svg) - Broader radio / SDR awesome list.
- [Awesome Search](https://awesomelists.calvinjeng.io/) - Quick search across Awesome lists.

---

## Contributing

Contributions welcome — open a pull request to add a resource, fix a broken link, or suggest a category.

Prefer **durable official / docs URLs**, short blurbs, and actively maintained projects. Keep product and organization names; mark language or region when helpful. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):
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
