# Awesome Garmin

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-garmin?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-123-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-garmin?color=blue)](https://github.com/abordage/awesome-garmin/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-34,625-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-garmin)](LICENSE)

**Automated. Curated. Ranked.**

Connect IQ apps, Garmin Connect API, FIT tools, maps, and integrations. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

The list selects live projects by topic and activity. Repository code, dependencies, and behavior are not checked for security or vulnerabilities. Evaluate a project yourself before installing or connecting it.

**Daily process:** Merge community PRs -> Scan repos -> Filter stale projects -> Recalculate scores -> Rebuild list

<details>
<summary>Contents</summary>

- [API Clients](#api-clients)
- [Companion & Mobile SDK](#companion--mobile-sdk)
- [Connect IQ](#connect-iq)
  - [Data Fields](#connect-iq--data-fields)
  - [Games](#connect-iq--games)
  - [Sailing](#connect-iq--sailing)
  - [Smart Home](#connect-iq--smart-home)
  - [Sports & Workouts](#connect-iq--sports--workouts)
  - [Timers](#connect-iq--timers)
  - [Utilities](#connect-iq--utilities)
  - [Watch Faces](#connect-iq--watch-faces)
  - [Widgets](#connect-iq--widgets)
- [Data](#data)
  - [Export & Backup](#data--export--backup)
  - [FIT](#data--fit)
  - [Maps](#data--maps)
  - [Visualization](#data--visualization)
- [Developer Tools](#developer-tools)
  - [Editors & LSP](#developer-tools--editors--lsp)
  - [Samples](#developer-tools--samples)
  - [SDK & Tooling](#developer-tools--sdk--tooling)
- [Integrations](#integrations)
  - [Scales](#integrations--scales)
  - [Sync](#integrations--sync)
- [MCP Servers](#mcp-servers)

</details>


## API Clients

- Python 3 wrapper to read and write Garmin Connect [cyberjunky/python-garminconnect](https://github.com/cyberjunky/python-garminconnect) ☆`3,366`
- Python client and CLI for Garmin Connect [garmin/connect-personal-api-python](https://github.com/garmin/connect-personal-api-python) ☆`166`
- Command line tool for managing Garmin workouts. [mkuthan/garmin-workouts](https://github.com/mkuthan/garmin-workouts) ☆`129`
- .NET client for Connect activity and health [sealbro/dotnet.garmin.connect](https://github.com/sealbro/dotnet.garmin.connect) ☆`47`
- Uploads FIT activities to Garmin Connect [lswiderski/yet-another-garmin-connect-client](https://github.com/lswiderski/yet-another-garmin-connect-client) ☆`45`
- Python library to interact with Garmin Connect API [bes-dev/garmy](https://github.com/bes-dev/garmy) ☆`66`
- CLI for Connect activities, health, workouts, and devices [bpauli/gccli](https://github.com/bpauli/gccli) ☆`32`
## Companion & Mobile SDK

- TAKWatch is an ATAK plugin that communicates with Garmin devices [TDF-PL/TAKWatch](https://github.com/TDF-PL/TAKWatch) ☆`115`
- Connect IQ Mobile SDK for Android [garmin/connectiq-android-sdk](https://github.com/garmin/connectiq-android-sdk) ☆`83`
- iOS SDK for companion apps talking to Monkey C [garmin/connectiq-companion-app-sdk-ios](https://github.com/garmin/connectiq-companion-app-sdk-ios) ☆`83`
- Android and Garmin Sleep as Android addon [urbandroid-team/Sleep-as-Android-Garmin-Addon](https://github.com/urbandroid-team/Sleep-as-Android-Garmin-Addon) ☆`60`
- Garmin Connect App to import GPX and FIT files [gimportexportdevs/gimporter](https://github.com/gimportexportdevs/gimporter) ☆`32`
- Android App to export GPX and FIT to garmin devices [gimportexportdevs/gexporter](https://github.com/gimportexportdevs/gexporter) ☆`30`
- Example iOS app using the Companion App SDK [garmin/connectiq-companion-app-example-ios](https://github.com/garmin/connectiq-companion-app-example-ios) ☆`34`
- Sends GPX routes to the breadcrumb watch app [pauljohnston2025/breadcrumb-mobile](https://github.com/pauljohnston2025/breadcrumb-mobile) ☆`21`
- Make your phone calls from Garmin watch [grigorye/Handsfree](https://github.com/grigorye/Handsfree) ☆`16`
- Two-way iOS companion and Connect IQ sample [MatyasKriz/ios-connect-iq-comms](https://github.com/MatyasKriz/ios-connect-iq-comms) ☆`17`
## Connect IQ


<a id="connect-iq--data-fields"></a>
**Data Fields**

- Garmin application for ANT+ bike lights [maca88/SmartBikeLights](https://github.com/maca88/SmartBikeLights) ☆`174`
- Configurable Garmin Watch datafield [gcormier9/GRun](https://github.com/gcormier9/GRun) ☆`123`
- Free walking data field with stats for Garmin watches [wwarby/walker](https://github.com/wwarby/walker) ☆`70`
- Garmin watch datafield that shows breadcrumb trail [pauljohnston2025/breadcrumb-garmin](https://github.com/pauljohnston2025/breadcrumb-garmin) ☆`25`
- Controls a GoPro 9 or newer during an activity [sam-dumont/GarminGoProDatafield](https://github.com/sam-dumont/GarminGoProDatafield) ☆`16`
- ANT+ LEV e-bike fields on Garmin Edge [maca88/E-Bike-Edge-MultiField](https://github.com/maca88/E-Bike-Edge-MultiField) ☆`18`
- Shows live workout metrics in ActiveLook glasses [ActiveLook/Garmin-Datafield-sample-code](https://github.com/ActiveLook/Garmin-Datafield-sample-code) ☆`16`

<a id="connect-iq--games"></a>
**Games**

- Tamagotchi Gen 1 Emulator for Garmin Instinct 3. [Gualor/garmin-gotchi](https://github.com/Gualor/garmin-gotchi) ☆`18`

<a id="connect-iq--sailing"></a>
**Sailing**

- Sailing app with knots, heading, and race countdown [dmrrlc/connectiq-sailing](https://github.com/dmrrlc/connectiq-sailing) ☆`37`

<a id="connect-iq--smart-home"></a>
**Smart Home**

- Home Assistant dashboard on a Garmin watch [house-of-abbey/GarminHomeAssistant](https://github.com/house-of-abbey/GarminHomeAssistant) ☆`399`

<a id="connect-iq--sports--workouts"></a>
**Sports & Workouts**

- Varia radar vehicle counting on Connect IQ [kartoone/mybiketraffic](https://github.com/kartoone/mybiketraffic) ☆`66`
- Variometer and live tracker for free flight [ydutertre/myvario](https://github.com/ydutertre/myvario) ☆`38`
- Badminton application for Garmin watches [matco/badminton](https://github.com/matco/badminton) ☆`37`
- Track navigation for Garmin watches [andan67/wormnav](https://github.com/andan67/wormnav) ☆`17`
- Cycling data field that shows W-prime balance [chanezgr/IQwprimebal](https://github.com/chanezgr/IQwprimebal) ☆`22`
- Seizure detector data source for Garmin IQ watches [OpenSeizureDetector/Garmin_SD](https://github.com/OpenSeizureDetector/Garmin_SD) ☆`16`

<a id="connect-iq--timers"></a>
**Timers**

- Contrast shower timer app for Garmin watches [aiMonster/Garmin-Contrast-Shower](https://github.com/aiMonster/Garmin-Contrast-Shower) ☆`20`

<a id="connect-iq--utilities"></a>
**Utilities**

- Pomodoro for Garmin devices using Connect IQ [klimeryk/garmodoro](https://github.com/klimeryk/garmodoro) ☆`111`
- My Garmin weather app. [BleachDev/Rainy](https://github.com/BleachDev/Rainy) ☆`32`

<a id="connect-iq--watch-faces"></a>
**Watch Faces**

- Garmin Connect IQ watch face [warmsound/crystal-face](https://github.com/warmsound/crystal-face) ☆`470`
- 34-segment watch face with moon, weather, and health [ludw/Segment34mkII](https://github.com/ludw/Segment34mkII) ☆`231`
- Expanse-style watch face with broken letters [blotspot/garmin-watchface-protomolecule](https://github.com/blotspot/garmin-watchface-protomolecule) ☆`91`
- Watch face with weather, a second zone, and rates [Laverlin/Yet-Another-WatchFace](https://github.com/Laverlin/Yet-Another-WatchFace) ☆`69`
- Vivomove-style face with health, weather, and comms [fevieira27/MoveToBeActive](https://github.com/fevieira27/MoveToBeActive) ☆`48`
- Watch face with calendar and a 24-hour forecast [myneur/late](https://github.com/myneur/late) ☆`67`
- Watch face that says the time in many dialects [samuelmr/garmin-abouttime](https://github.com/samuelmr/garmin-abouttime) ☆`38`
- Watchface for Garmin Fenix 6 with a 34 Segment display [ludw/Segment34](https://github.com/ludw/Segment34) ☆`61`
- Analog Swiss railway clock watch face [ahuggel/SwissRailwayClock](https://github.com/ahuggel/SwissRailwayClock) ☆`34`
- This is Fine watch face that animates with stress [causeri3/fine-o-clock](https://github.com/causeri3/fine-o-clock) ☆`47`
- An animated Nyan Cat watchface for Garmin's wearable lineup. [sunpazed/garmin-nyan-cat](https://github.com/sunpazed/garmin-nyan-cat) ☆`23`
- Watch faces listed on the Connect IQ store [victorpaul/garmin-watchFace](https://github.com/victorpaul/garmin-watchFace) ☆`35`
- Home for Garmin Connect IQ Projects [dennybiasiolli/garmin-connect-iq](https://github.com/dennybiasiolli/garmin-connect-iq) ☆`24`
- Crystal watch face fork with a Tesla battery [SylvainGa/crystal-face](https://github.com/SylvainGa/crystal-face) ☆`20`

<a id="connect-iq--widgets"></a>
**Widgets**

- Runs Home Assistant scenes and toggles lights and switches [hatl/hasscontrol](https://github.com/hatl/hasscontrol) ☆`277`
- HOTP, TOTP, and Steam Guard widget for Connect IQ [ch1bo/garmin-otp-authenticator](https://github.com/ch1bo/garmin-otp-authenticator) ☆`121`
- Store and show barcodes and QR codes on the watch [macherel/Barcode-Wallet](https://github.com/macherel/Barcode-Wallet) ☆`77`
- Connect IQ widget for sunrise, sunset, dawn, dusk and blue hour [haraldh/SunCalc](https://github.com/haraldh/SunCalc) ☆`40`
- Connect IQ widget for TOTP codes [uaraven/otpauth-ciq](https://github.com/uaraven/otpauth-ciq) ☆`20`
- Early Bluetooth remote for the Insta360 One R [arsfabula/Insta360-Remote-CIQ](https://github.com/arsfabula/Insta360-Remote-CIQ) ☆`17`
- Charts battery drain and estimates time left [individual-it/BatteryGuesstimate](https://github.com/individual-it/BatteryGuesstimate) ☆`16`
- Garmin widget for controlling ANT+ lights [maca88/BikeLightsControl](https://github.com/maca88/BikeLightsControl) ☆`22`
- Phone notifications as bitmaps on a Connect IQ widget [starryalley/Unquestionify](https://github.com/starryalley/Unquestionify) ☆`18`
- ConnectIQ widget for Tesla vehicle control [SylvainGa/Tesla-Link](https://github.com/SylvainGa/Tesla-Link) ☆`16`
## Data


<a id="data--export--backup"></a>
**Export & Backup**

- Parse Connect, FIT, Fitbit, and MS Health into SQLite [tcgoetz/GarminDB](https://github.com/tcgoetz/GarminDB) ☆`3,381`
- Download Garmin Connect stats and GPX tracks [pe-st/garmin-connect-export](https://github.com/pe-st/garmin-connect-export) ☆`498`
- CLI to download Connect data into local SQLite [diegoscarabelli/garmin-health-data](https://github.com/diegoscarabelli/garmin-health-data) ☆`137`

<a id="data--fit"></a>
**FIT**

- Python library to parse ANT/Garmin .FIT files [dtcooper/python-fitparse](https://github.com/dtcooper/python-fitparse) ☆`828`
- Parses and decodes FIT files in Python [polyvertex/fitdecode](https://github.com/polyvertex/fitdecode) ☆`225`
- Go FIT SDK for protocol v2 encode and decode [muktihari/fit](https://github.com/muktihari/fit) ☆`189`
- Parses FIT, GPX, and TCX into activity models [sports-alliance/sports-lib](https://github.com/sports-alliance/sports-lib) ☆`178`
- Official Garmin FIT Python SDK [garmin/fit-python-sdk](https://github.com/garmin/fit-python-sdk) ☆`177`
- Edit and upload virtual-cycling FIT files to Connect [jat255/Fit-File-Faker](https://github.com/jat255/Fit-File-Faker) ☆`102`
- Official Garmin FIT JavaScript SDK [garmin/fit-javascript-sdk](https://github.com/garmin/fit-javascript-sdk) ☆`82`
- Rust library to parse FIT formatted files [stadelmanma/fitparse-rs](https://github.com/stadelmanma/fitparse-rs) ☆`75`
- Cross-platform FIT file analyzer for Windows, Mac, Linux [Nick2bad4u/FitFileViewer](https://github.com/Nick2bad4u/FitFileViewer) ☆`74`
- Create FIT workouts, schedules, and courses [jpickup/GarminTools](https://github.com/jpickup/GarminTools) ☆`68`
- Converts FIT files to text and repairs damaged ones [garmin/fit-sdk-tools](https://github.com/garmin/fit-sdk-tools) ☆`62`
- Edits, converts, merges FIT, GPX, and TCX in the browser [openivity/openivity.github.io](https://github.com/openivity/openivity.github.io) ☆`44`
- Official Garmin FIT Java SDK [garmin/fit-java-sdk](https://github.com/garmin/fit-java-sdk) ☆`39`
- Official Garmin FIT Objective-C SDK [garmin/fit-objective-c-sdk](https://github.com/garmin/fit-objective-c-sdk) ☆`35`
- Official Garmin FIT Swift SDK [garmin/fit-swift-sdk](https://github.com/garmin/fit-swift-sdk) ☆`27`
- Official C# SDK to encode and decode FIT files [garmin/fit-csharp-sdk](https://github.com/garmin/fit-csharp-sdk) ☆`29`
- No_std Rust library that reads and writes Garmin FIT files [muktihari/rustyfit](https://github.com/muktihari/rustyfit) ☆`18`
- Convert FIT to GPX, CSV, HR, HRV, SpO2, and SQLite [MaksVasilev/fit2gpx](https://github.com/MaksVasilev/fit2gpx) ☆`39`

<a id="data--maps"></a>
**Maps**

- Mkgmap style sheets for OSM Garmin vector maps [ligfietser/mkgmap-style-sheets](https://github.com/ligfietser/mkgmap-style-sheets) ☆`53`

<a id="data--visualization"></a>
**Visualization**

- Make your own running home page [yihong0618/running_page](https://github.com/yihong0618/running_page) ☆`4,605`
- Fetch Connect health data into InfluxDB and Grafana [arpanghosh8453/garmin-grafana](https://github.com/arpanghosh8453/garmin-grafana) ☆`3,595`
- GPS log viewer and analyzer for GPX, TCX, KML, and FIT [tumic0/GPXSee](https://github.com/tumic0/GPXSee) ☆`1,278`
- Analyze data from swim, bike and run activities [alex-hhh/ActivityLog2](https://github.com/alex-hhh/ActivityLog2) ☆`373`
- Telemetry (GPS) data overlay on videos [peregin/gps-overlay-on-video](https://github.com/peregin/gps-overlay-on-video) ☆`364`
- Strava and Garmin activities as GitHub-style graphs [aspain/git-sweaty](https://github.com/aspain/git-sweaty) ☆`275`
- Builds a video with a GPX telemetry overlay [progweb/gpx2video](https://github.com/progweb/gpx2video) ☆`314`
- Offline desktop dashboard for Garmin FIT files [arpanghosh8453/fit-dashboard](https://github.com/arpanghosh8453/fit-dashboard) ☆`273`
- Collects and charts Garmin, Suunto, Coros, and Wahoo data [jimmykane/quantified-self](https://github.com/jimmykane/quantified-self) ☆`252`
- Builds a training report and a 4-week plan from Connect [leonzzz435/garmin-ai-coach](https://github.com/leonzzz435/garmin-ai-coach) ☆`156`
- Annual activity heatmaps from Garmin and other data [Aebel-Shajan/year-in-data](https://github.com/Aebel-Shajan/year-in-data) ☆`107`
- Local dashboard of Connect activities, maps, and fitness [RafaTatay/garming-stats](https://github.com/RafaTatay/garming-stats) ☆`81`
## Developer Tools


<a id="developer-tools--editors--lsp"></a>
**Editors & LSP**

- Prettier extension for Monkey C in VS Code [markw65/prettier-extension-monkeyc](https://github.com/markw65/prettier-extension-monkeyc) ☆`19`
- Prettier plugin for Monkey C [markw65/prettier-plugin-monkeyc](https://github.com/markw65/prettier-plugin-monkeyc) ☆`18`

<a id="developer-tools--samples"></a>
**Samples**

- Official Connect IQ examples and Monkey Barrel libraries [garmin/connectiq-apps](https://github.com/garmin/connectiq-apps) ☆`599`
- Connect IQ samples and FAQ notes [Likenttt/garmin-connectiq-samples-brief-explanations](https://github.com/Likenttt/garmin-connectiq-samples-brief-explanations) ☆`145`

<a id="developer-tools--sdk--tooling"></a>
**SDK & Tooling**

- Creating a Garmin watch-face 101 [AndrewKhassapov/connect-iq](https://github.com/AndrewKhassapov/connect-iq) ☆`82`
- Shell scripts that list Connect IQ devices and SDKs [flocsy/garmin-dev-tools](https://github.com/flocsy/garmin-dev-tools) ☆`25`
- Optimizes Monkey C projects [markw65/monkeyc-optimizer](https://github.com/markw65/monkeyc-optimizer) ☆`19`
## Integrations


<a id="integrations--scales"></a>
**Scales**

- Syncs Withings weight and blood pressure to Connect [jaroslawhartman/withings-sync](https://github.com/jaroslawhartman/withings-sync) ☆`709`
- Syncs Xiaomi scale and Omron blood pressure to Connect [RobertWojtowicz/export2garmin](https://github.com/RobertWojtowicz/export2garmin) ☆`277`
- BLE scale bridge to Connect, Strava, MQTT, and files [KristianP26/ble-scale-sync](https://github.com/KristianP26/ble-scale-sync) ☆`256`
- Exports Mi Scale body composition to Connect [lswiderski/mi-scale-exporter](https://github.com/lswiderski/mi-scale-exporter) ☆`246`
- Moves scale data between Garmin, Xiaomi, Zepp, and files [AlexxIT/SmartScaleConnect](https://github.com/AlexxIT/SmartScaleConnect) ☆`176`
- Syncs Withings weight, body composition, and blood pressure [sodelalbert/Withings2Garmin](https://github.com/sodelalbert/Withings2Garmin) ☆`115`

<a id="integrations--sync"></a>
**Sync**

- Self-hosted fitness tracker focused on privacy [endurain-project/endurain](https://github.com/endurain-project/endurain) ☆`2,505`
- Home Assistant sensors and uploads for Connect [cyberjunky/home-assistant-garmin_connect](https://github.com/cyberjunky/home-assistant-garmin_connect) ☆`605`
- Convert Peloton workouts to FIT and upload [philosowaffle/peloton-to-garmin](https://github.com/philosowaffle/peloton-to-garmin) ☆`360`
- Sync Hevy workouts, sets, and HR to Garmin Connect [drkostas/hevy2garmin](https://github.com/drkostas/hevy2garmin) ☆`222`
- Defines and schedules Connect workouts from a short notation [mgifos/quick-plan](https://github.com/mgifos/quick-plan) ☆`157`
- Fixes MyWhoosh FIT files and uploads them to Connect [JayQueue/MyWhoosh2Garmin](https://github.com/JayQueue/MyWhoosh2Garmin) ☆`130`
- Export Fitbit body, activity, and GPS for Connect [simonepri/fitbit2garmin](https://github.com/simonepri/fitbit2garmin) ☆`112`
- Syncs FIT files from a Garmin watch to a Raspberry Pi [alex-hhh/PiFitSync](https://github.com/alex-hhh/PiFitSync) ☆`16`
- Chrome extension to share Garmin Connect workouts [fulippo/share-your-garmin-workout](https://github.com/fulippo/share-your-garmin-workout) ☆`27`
## MCP Servers

- MCP that reads and edits Connect activities and health [Taxuspt/garmin_mcp](https://github.com/Taxuspt/garmin_mcp) ☆`1,699`
- MCP with 61 Garmin Connect health and fitness tools [Nicolasvegam/garmin-connect-mcp](https://github.com/Nicolasvegam/garmin-connect-mcp) ☆`196`
- Local SQLite archive of Connect data with MCP [nrvim/garmin-givemydata](https://github.com/nrvim/garmin-givemydata) ☆`183`
- MCP for Connect activities, health, sleep, and training [eddmann/garmin-connect-mcp](https://github.com/eddmann/garmin-connect-mcp) ☆`74`
- Garmin Connect MCP server based on Garth [matin/garth-mcp-server](https://github.com/matin/garth-mcp-server) ☆`65`
- Connect MCP that signs in through a browser [etweisberg/garmin-connect-mcp](https://github.com/etweisberg/garmin-connect-mcp) ☆`45`
- Local-first Windows archive of Connect health data [Wewoc/Garmin_Local_Archive](https://github.com/Wewoc/Garmin_Local_Archive) ☆`31`


---

## 🏆 Top 50 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Make your own running home page [yihong0618/running_page](https://github.com/yihong0618/running_page) ☆`4,605`
1. Fetch Connect health data into InfluxDB and Grafana [arpanghosh8453/garmin-grafana](https://github.com/arpanghosh8453/garmin-grafana) ☆`3,595`
1. Parse Connect, FIT, Fitbit, and MS Health into SQLite [tcgoetz/GarminDB](https://github.com/tcgoetz/GarminDB) ☆`3,381`
1. Python 3 wrapper to read and write Garmin Connect [cyberjunky/python-garminconnect](https://github.com/cyberjunky/python-garminconnect) ☆`3,366`
1. Self-hosted fitness tracker focused on privacy [endurain-project/endurain](https://github.com/endurain-project/endurain) ☆`2,505`
1. MCP that reads and edits Connect activities and health [Taxuspt/garmin_mcp](https://github.com/Taxuspt/garmin_mcp) ☆`1,699`
1. GPS log viewer and analyzer for GPX, TCX, KML, and FIT [tumic0/GPXSee](https://github.com/tumic0/GPXSee) ☆`1,278`
1. Python library to parse ANT/Garmin .FIT files [dtcooper/python-fitparse](https://github.com/dtcooper/python-fitparse) ☆`828`
1. Syncs Withings weight and blood pressure to Connect [jaroslawhartman/withings-sync](https://github.com/jaroslawhartman/withings-sync) ☆`709`
1. Home Assistant sensors and uploads for Connect [cyberjunky/home-assistant-garmin_connect](https://github.com/cyberjunky/home-assistant-garmin_connect) ☆`605`
1. Official Connect IQ examples and Monkey Barrel libraries [garmin/connectiq-apps](https://github.com/garmin/connectiq-apps) ☆`599`
1. Download Garmin Connect stats and GPX tracks [pe-st/garmin-connect-export](https://github.com/pe-st/garmin-connect-export) ☆`498`
1. Garmin Connect IQ watch face [warmsound/crystal-face](https://github.com/warmsound/crystal-face) ☆`470`
1. Home Assistant dashboard on a Garmin watch [house-of-abbey/GarminHomeAssistant](https://github.com/house-of-abbey/GarminHomeAssistant) ☆`399`
1. Analyze data from swim, bike and run activities [alex-hhh/ActivityLog2](https://github.com/alex-hhh/ActivityLog2) ☆`373`
1. Telemetry (GPS) data overlay on videos [peregin/gps-overlay-on-video](https://github.com/peregin/gps-overlay-on-video) ☆`364`
1. Convert Peloton workouts to FIT and upload [philosowaffle/peloton-to-garmin](https://github.com/philosowaffle/peloton-to-garmin) ☆`360`
1. Builds a video with a GPX telemetry overlay [progweb/gpx2video](https://github.com/progweb/gpx2video) ☆`314`
1. Syncs Xiaomi scale and Omron blood pressure to Connect [RobertWojtowicz/export2garmin](https://github.com/RobertWojtowicz/export2garmin) ☆`277`
1. Runs Home Assistant scenes and toggles lights and switches [hatl/hasscontrol](https://github.com/hatl/hasscontrol) ☆`277`
1. Strava and Garmin activities as GitHub-style graphs [aspain/git-sweaty](https://github.com/aspain/git-sweaty) ☆`275`
1. Offline desktop dashboard for Garmin FIT files [arpanghosh8453/fit-dashboard](https://github.com/arpanghosh8453/fit-dashboard) ☆`273`
1. BLE scale bridge to Connect, Strava, MQTT, and files [KristianP26/ble-scale-sync](https://github.com/KristianP26/ble-scale-sync) ☆`256`
1. Collects and charts Garmin, Suunto, Coros, and Wahoo data [jimmykane/quantified-self](https://github.com/jimmykane/quantified-self) ☆`252`
1. Exports Mi Scale body composition to Connect [lswiderski/mi-scale-exporter](https://github.com/lswiderski/mi-scale-exporter) ☆`246`
1. 34-segment watch face with moon, weather, and health [ludw/Segment34mkII](https://github.com/ludw/Segment34mkII) ☆`231`
1. Parses and decodes FIT files in Python [polyvertex/fitdecode](https://github.com/polyvertex/fitdecode) ☆`225`
1. Sync Hevy workouts, sets, and HR to Garmin Connect [drkostas/hevy2garmin](https://github.com/drkostas/hevy2garmin) ☆`222`
1. MCP with 61 Garmin Connect health and fitness tools [Nicolasvegam/garmin-connect-mcp](https://github.com/Nicolasvegam/garmin-connect-mcp) ☆`196`
1. Go FIT SDK for protocol v2 encode and decode [muktihari/fit](https://github.com/muktihari/fit) ☆`189`
1. Local SQLite archive of Connect data with MCP [nrvim/garmin-givemydata](https://github.com/nrvim/garmin-givemydata) ☆`183`
1. Parses FIT, GPX, and TCX into activity models [sports-alliance/sports-lib](https://github.com/sports-alliance/sports-lib) ☆`178`
1. Official Garmin FIT Python SDK [garmin/fit-python-sdk](https://github.com/garmin/fit-python-sdk) ☆`177`
1. Moves scale data between Garmin, Xiaomi, Zepp, and files [AlexxIT/SmartScaleConnect](https://github.com/AlexxIT/SmartScaleConnect) ☆`176`
1. Garmin application for ANT+ bike lights [maca88/SmartBikeLights](https://github.com/maca88/SmartBikeLights) ☆`174`
1. Python client and CLI for Garmin Connect [garmin/connect-personal-api-python](https://github.com/garmin/connect-personal-api-python) ☆`166`
1. Defines and schedules Connect workouts from a short notation [mgifos/quick-plan](https://github.com/mgifos/quick-plan) ☆`157`
1. Builds a training report and a 4-week plan from Connect [leonzzz435/garmin-ai-coach](https://github.com/leonzzz435/garmin-ai-coach) ☆`156`
1. Connect IQ samples and FAQ notes [Likenttt/garmin-connectiq-samples-brief-explanations](https://github.com/Likenttt/garmin-connectiq-samples-brief-explanations) ☆`145`
1. CLI to download Connect data into local SQLite [diegoscarabelli/garmin-health-data](https://github.com/diegoscarabelli/garmin-health-data) ☆`137`
1. Fixes MyWhoosh FIT files and uploads them to Connect [JayQueue/MyWhoosh2Garmin](https://github.com/JayQueue/MyWhoosh2Garmin) ☆`130`
1. Command line tool for managing Garmin workouts. [mkuthan/garmin-workouts](https://github.com/mkuthan/garmin-workouts) ☆`129`
1. Configurable Garmin Watch datafield [gcormier9/GRun](https://github.com/gcormier9/GRun) ☆`123`
1. HOTP, TOTP, and Steam Guard widget for Connect IQ [ch1bo/garmin-otp-authenticator](https://github.com/ch1bo/garmin-otp-authenticator) ☆`121`
1. Syncs Withings weight, body composition, and blood pressure [sodelalbert/Withings2Garmin](https://github.com/sodelalbert/Withings2Garmin) ☆`115`
1. TAKWatch is an ATAK plugin that communicates with Garmin devices [TDF-PL/TAKWatch](https://github.com/TDF-PL/TAKWatch) ☆`115`
1. Export Fitbit body, activity, and GPS for Connect [simonepri/fitbit2garmin](https://github.com/simonepri/fitbit2garmin) ☆`112`
1. Pomodoro for Garmin devices using Connect IQ [klimeryk/garmodoro](https://github.com/klimeryk/garmodoro) ☆`111`
1. Annual activity heatmaps from Garmin and other data [Aebel-Shajan/year-in-data](https://github.com/Aebel-Shajan/year-in-data) ☆`107`
1. Edit and upload virtual-cycling FIT files to Connect [jat255/Fit-File-Faker](https://github.com/jat255/Fit-File-Faker) ☆`102`


---

## 🌱 47 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. GPX and FIT route viewer with 3D terrain, heatmaps, and sync [moje-rute-app/moje-rute](https://github.com/moje-rute-app/moje-rute) ☆`1`
1. Digital watch face with a time-driven Lissajous curve [Norulab/phosphore-connect-iq](https://github.com/Norulab/phosphore-connect-iq) ☆`1`
1. Google Keep lists on the watch, via a self-hosted server [suskozaver/gkg](https://github.com/suskozaver/gkg) ☆`1`
1. Dive-site weather on a Garmin watch [mikeller/garmin-divesite-weather-widget](https://github.com/mikeller/garmin-divesite-weather-widget) ☆`3`
1. [mpl75/anyaBike](https://github.com/mpl75/anyaBike) ☆`4`
1. Monkey C linter, formatter, language server, and coverage [bombsimon/rafiki](https://github.com/bombsimon/rafiki) ☆`7`
1. Official Garmin FIT C++ SDK [garmin/fit-cpp-sdk](https://github.com/garmin/fit-cpp-sdk) ☆`4`
1. Official Garmin FIT C SDK [garmin/fit-c-sdk](https://github.com/garmin/fit-c-sdk) ☆`7`
1. Bridge between garmin-monkeyc.nvim and markw65/monkeyc-optimizer [bombsimon/monkeyc-optimizer.nvim](https://github.com/bombsimon/monkeyc-optimizer.nvim) ☆`1`
1. Neovim port of the official Monkey C VS Code extension [bombsimon/garmin-monkeyc.nvim](https://github.com/bombsimon/garmin-monkeyc.nvim) ☆`4`
1. Seaside - A minimalistic Garmin Watch Face [bombsimon/garmin-seaside](https://github.com/bombsimon/garmin-seaside) ☆`8`
1. Simple temperature widget for Garmin watches [zivke/SimpTemp](https://github.com/zivke/SimpTemp) ☆`2`
1. [App no longer mainteined] - Totally free application developed by vtrifonov and compiled/enhanced for newer Garmin watch models by dliedke. Published in Garmin Connect IQ store at https://apps.garmin.com/en-US/apps/c5fc5ea5-7d12-4fb9-be9c-701663a39db7 [dliedke/Meditate](https://github.com/dliedke/Meditate) ☆`4`
1. Garmin widget for the current pregnancy week and trimester [Marios007/WoP](https://github.com/Marios007/WoP) ☆`0`
1. Records meditation with heart rate, HRV, stress, and breath [floriangeigl/Meditate](https://github.com/floriangeigl/Meditate) ☆`11`
1. Generates QR codes and barcodes on the watch [zetxek/garmin-qr](https://github.com/zetxek/garmin-qr) ☆`7`
1. Garmin connect app for finding your way on the water [blackshadev/wayfinder](https://github.com/blackshadev/wayfinder) ☆`2`
1. GitHub Action that exports a Connect IQ app [blackshadev/garmin-connectiq-release-action](https://github.com/blackshadev/garmin-connectiq-release-action) ☆`3`
1. Garmin watch face for venue sq 2 [Holger-L/EasyDisplay](https://github.com/Holger-L/EasyDisplay) ☆`0`
1. Controls a BLE GoPro from a Connect IQ widget [ad220/gopro-remote-connectiq](https://github.com/ad220/gopro-remote-connectiq) ☆`13`
1. Garmin widget for an openHAB home-automation server [openhab/openhab-garmin](https://github.com/openhab/openhab-garmin) ☆`7`
1. Bus departures in Christchurch on a Garmin watch [mikeller/garmin-christchurch-bus-widget](https://github.com/mikeller/garmin-christchurch-bus-widget) ☆`6`
1. Shows nearby Budapest public transport stops and times [electrofloat/BPTransport-Garmin](https://github.com/electrofloat/BPTransport-Garmin) ☆`2`
1. Connect IQ workouts for steel mace and club training [serroba/mace-clubs](https://github.com/serroba/mace-clubs) ☆`1`
1. Scores hike difficulty from distance and elevation gain [AlexBarinov/GarminHikeDifficulty](https://github.com/AlexBarinov/GarminHikeDifficulty) ☆`5`
1. Garmin Watch Face [zRenard/zRenardWatch](https://github.com/zRenard/zRenardWatch) ☆`0`
1. Shows glider altitude, heading, speeds, and records flights [gaetanmarti/glidator](https://github.com/gaetanmarti/glidator) ☆`1`
1. Garmin widget for evcc solar-powered EV charging [METIQ-Solutions/evcc-garmin](https://github.com/METIQ-Solutions/evcc-garmin) ☆`7`
1. Shows each lap's peak and best sustained speed [holubp/Connect-IQ-lap-max-speed](https://github.com/holubp/Connect-IQ-lap-max-speed) ☆`2`
1. Garmin glance that runs actions on an Android phone [Karth01/Garmin-TaskerRemote](https://github.com/Karth01/Garmin-TaskerRemote) ☆`0`
1. Plays a treadmill video at the pace streamed by the watch [Lallassu/garmin-runner](https://github.com/Lallassu/garmin-runner) ☆`6`
1. PWM and battery for Begode, Leaperkim, Kingsong, and InMotion [blkfribourg/WheelDash](https://github.com/blkfribourg/WheelDash) ☆`7`
1. Reads, writes, and merges Garmin FIT files [zzyandzzy/fit-rust](https://github.com/zzyandzzy/fit-rust) ☆`13`
1. Shows speed, heart rate, and cadence on fenix 3 and D2 Bravo [Bimtino/ActivityMonitor](https://github.com/Bimtino/ActivityMonitor) ☆`3`
1. Shows AndroidAPS glucose on Garmin watches [buessow/garmin](https://github.com/buessow/garmin) ☆`12`
1. Fenix Chronos watch face with weather, wind, and heart rate [voseldop/timeless](https://github.com/voseldop/timeless) ☆`1`
1. Shows the pace of the last kilometer or mile [stirnim/garmin-lastsplit](https://github.com/stirnim/garmin-lastsplit) ☆`1`
1. Shows nearby Stockholm transit stops and departures [felwal/avganar](https://github.com/felwal/avganar) ☆`12`
1. Docker image with the Connect IQ SDK and simulator for tests [matco/connectiq-tester](https://github.com/matco/connectiq-tester) ☆`11`
1. Keeps a padel score with sets, games, and tie-breaks [pedrorijo91/garmin-padel](https://github.com/pedrorijo91/garmin-padel) ☆`6`
1. Plugins that import extra FIT fields into GarminDB [tcgoetz/GarminDbPlugins](https://github.com/tcgoetz/GarminDbPlugins) ☆`11`
1. Bazel rules to build, simulate, and test Connect IQ apps [semolina-solutions/rules_ciq](https://github.com/semolina-solutions/rules_ciq) ☆`0`
1. Tracks curling ends, brush strokes, and rock split times [phil-mitchell/garmin-curling](https://github.com/phil-mitchell/garmin-curling) ☆`1`
1. Records long activities on fewer screens to save battery [rexMingla/low-battery-mode](https://github.com/rexMingla/low-battery-mode) ☆`2`
1. Cleans Bosch Flow FIT files so other apps can import them [hacdias/flowfit](https://github.com/hacdias/flowfit) ☆`5`
1. Sets a land-nav course of random points and beeps on arrival [ikelw2/LandNavApp](https://github.com/ikelw2/LandNavApp) ☆`8`
1. Unofficial Orange Theory-style workout display [werkkrew/ciq-hiit-tracker](https://github.com/werkkrew/ciq-hiit-tracker) ☆`9`



## Related

- [awesome-indoor-cycling](https://github.com/abordage/awesome-indoor-cycling) - Smart trainers, FTMS stacks, and virtual rides
- [awesome-fitness](https://github.com/abordage/awesome-fitness) - Workout apps, wearables, and training tools

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request - contributions are welcome!

## Credits

- [bombsimon/awesome-garmin](https://github.com/bombsimon/awesome-garmin)
- [All Contributors](https://github.com/abordage/awesome-garmin/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
