# Formbot Voron 2.4 R2 Ultra 300 | 組裝與調機紀錄 · Build and Tuning Log

**[舊手機監控、AI 輔助切片與線料管理 · Phone monitoring and print workflow](WORKFLOW.md)**

[繁體中文](#zh-tw) · [English](#english)

<a id="zh-tw"></a>

## 繁體中文

台灣 110 V 版本，使用 Klipper 與 OrcaSlicer。2026/11/20 首次成功印出 30 × 30 mm 單層片，後續已進行實際列印與速度調整。本文記錄這一台的裝配選擇、量測和測試條件，供同版本組裝及日後維修對照。

**第一次組這款套件，可以照下面三個檢查點閱讀。**

1. **鎖好機構後**，先量框架對角線、確認線軌滑動順暢，再核對兩條 A/B 皮帶的齒數與路徑。
2. **第一次歸零前**，用 `QUERY_ENDSTOPS` 確認 X、Y 限位放開時各自顯示 `open`，按下時對應軸顯示 `TRIGGERED`。依 Klipper 的單馬達測試逐顆核對馬達位置及方向，特別確認四顆 Z 馬達各自帶動預期的龍門角。確認 XY 運動正常後，再到床中央量噴嘴與床面的實際間隙，並核對 Cartographer 的有效距離。讀到 `inf` 代表沒有可用的距離值，此時先停下核對間隙。[Klipper 馬達檢查](https://www.klipper3d.org/Config_checks.html#verify-stepper-motors)
3. **第一次試印時**，用單層片記下床網溫度、實際列印床溫與 Z offset。下文的 QGL 高差、行程及溫度是這台機器在各階段的紀錄，方便讀者與自己的結果對照。

### 9/23 起｜選型與購買內容

考量開源、社群支援、約新台幣三萬元預算及未來多色擴充，選定 Ultra 300，另購 V6 版 Only Functional Parts。主套件與功能件分兩箱寄送。11/03 已確認到貨並開始組裝。

| 部位 | 本機規格 |
|---|---|
| 機構 | 300 mm 版，MOONS 馬達、VIVEDINO 線軌、9 mm Z 皮帶 |
| 控制器 | BTT Manta M8P V2.0、CB1 V2.2、六顆 TMC2209 |
| 主頭 | StealthBurner、Clockwork 2（CW2）、EBB SB2209 RP2040 CAN、SB0000 |
| 熱端 | Formbot TZ‑V6‑2.0 藍色 D 版，0.4 mm 噴嘴、24 V／50 W 加熱器、NTC 100K B3950 |
| 熱床 | 110 V／450 W，Omron G3NB-210B SSR |
| 探頭 | Cartographer，CAN 通訊 |

機構以 [Voron 2.4 R2 組裝手冊](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/Manual/Assembly_Manual_2.4r2.pdf) 為底，搭配 [Formbot Build Notes](https://github.com/FORMBOT/Voron-2.4/blob/main/Build%20Notes/README.md)。Formbot 的部分圖例採用 Tap 和較早期的主板配置。本機探頭查 [Cartographer 文件](https://docs.cartographer3d.com/)，底板腳位查 [M8P V2.0 資料夾](https://github.com/bigtreetech/Manta-M8P/tree/master/V2.0)。

### 11 月上旬至 11/08｜框架、Z Drive、熱床與龍門

1. **框架與線軌。** 組好主框後量對角線，兩條長度差在 2 mm 內。300 mm 版各位置的線軌鎖孔配置有差別。對照 Formbot 筆記引用的主手冊 p.25、88、101，其中 p.88 所示位置從第二孔開始鎖，保留端孔供後續 T 型螺母使用。組裝期間保留滑塊止擋。
2. **Z Drive。** 組裝時核對 80T／20T、培林與 M5 shim 的順序。**本機依組裝影片在中間位置墊了 2 mm**。裝上馬達與皮帶、合上藍色張緊把手後，曾觀察到軸向約偏移 1 mm。前者是裝入的墊片厚度，後者是合把手時觀察到的位移。紀錄中沒有之後復量的偏移值。
3. **床板與熱床。** 熱床左右置中，中心量到約 150 mm，前後組裝時暫放 30–32 mm。到 11/08 床板已裝好。若拆卸重裝，要重新核對噴嘴與探頭在前後邊界的可達位置。
4. **龍門與 Z 接點。** 11/08 龍門框已組好，當時尚待裝入主框。曾遇到兩組 M5×40 收緊時接點跑位，重組時可在收緊前後各量一次方正度，並比較線軌全程滑動阻力。後續已完成整機歸零和龍門調平。
5. **A/B 皮帶。** Formbot 在主手冊 p.122 的補充說明要求核對兩條皮帶的長度與齒數，再依 CoreXY 路徑繞帶。官方張力參考是在指定的 150 mm 自由跨距撥動皮帶，量約 110 Hz。本機最後的量測頻率待補。[Voron 皮帶張力測法](https://docs.vorondesign.com/tuning/secondary_printer_tuning.html#belt-tension)

### 11/08–11/17｜StealthBurner、CAN 線束與底部電控

| 安裝項目 | 實機紀錄與重裝對照 |
|---|---|
| CW2 與熱端座 | 使用 V6 功能件。組 CW2 時依 StealthBurner 手冊 p.30 及 Formbot 補充影片核對齒輪嚙合和 anti-squish，裝入熱端前檢查耗材通道對中。 |
| SB0000、SB2209 與風扇 | 依 Formbot 對 StealthBurner p.56–58 的補充，用 SB0000 一起固定 5015，再與 SB2209 對接。排針方向、風扇端口和電壓依 RP2040 版板圖與風扇標籤核對。首印前已確認熱端散熱風扇有轉。 |
| Cartographer 與線束 | 組裝時核對 M3 平頭鎖點、CAN 線、支撐鋼絲與固定件 Printed_Part_for_CAN_Cable_V1.2。本機探頭偏移 X 0、Y +20 mm。螺絲長度和安裝高度待實測補錄。 |
| 熱端溫感 | 加熱棒實測約 12 Ω。另一對線在室溫約 101 kΩ，手溫下降至約 93 kΩ，接工具頭 TH0。11/20 取得 Formbot 對藍色 D 版 B3950 曲線的確認。早期討論過的 31865 DIP 最終位置待複核。 |
| 工具頭 LED | 三顆 GRBW 燈已實測可設 50% 白光。購買明細沒有燈珠晶片料號。 |
| 主板與馬達 | 依本機 11/26 設定對照 M8P V2.0 板圖，X、Y 分別用 M1、M2；四顆 Z 依序為 **Z → M8、Z1 → M7、Z2 → M5、Z3 → M4**。M3、M6 留空。重裝時依絲印核對 UART、DIAG、驅動器方向與馬達接頭。[BTT 官方腳位表](https://github.com/bigtreetech/Manta-M8P/blob/master/V2.0/Firmware/generic-bigtreetech-manta-m8p-V2_0.cfg) |
| 熱床 SSR 與溫感 | 11/18 追線確認 SSR 低壓控制接 HE1／PA1，床溫接 THB／PB1，床墊實測約 27–28 Ω。上述腳位是 Klipper 控制與感測對照。市電側另依完整電路圖核對保護接地、端子及 SSR 配線。 |
| XY 限位 | X、Y 皆為常閉機械開關。若更動線束，先以 QUERY_ENDSTOPS 比較放開及按下的狀態，再驗證歸零。 |

組裝圖與接線參考：[StealthBurner 手冊與原始圖檔](https://github.com/VoronDesign/Voron-Stealthburner) · [BTT EBB 文件，選 SB2209 CAN (RP2040)](https://github.com/bigtreetech/EBB) · [Voron 電氣配線](https://docs.vorondesign.com/build/electrical/) · [Klipper 初次設定檢查](https://www.klipper3d.org/Config_checks.html)。

### 11/18–11/20｜開機、歸零與龍門調平

- **11/18**　CB1 可開機，手機可 SSH 並開啟 Mainsail。M8P 從 USB 序列模式切換至 1 Mbps USB–CAN 橋接，辨認出 M8P、SB2209 與 Cartographer 三個節點。[CB1 映像版本](https://github.com/bigtreetech/CB1/releases) · [Klipper CANBUS](https://www.klipper3d.org/CANBUS.html)
- **11/19**　建立首印檢查項目，核對行程、探頭保護、四點龍門調平（QGL）、床網與 Orca 起迄 G-code。
- **11/20**　確認手機透過 Wi-Fi／Tailscale 可用 Mainsail 與 SSH。簡化 Z 設定巨集，修正儀表板在探頭初始化期間查詢引起的停機，新增攝影機與探頭距離輪詢的獨立開關。
- **QGL 測試**　兩個開關一同關閉後，同次開機連續完成三輪。修正前四點高差依序為 **0.219、0.023、0.003 mm**。先前的 Timer too close 與哪一項服務有關仍待獨立測試。[QGL 參數](https://www.klipper3d.org/Config_Reference.html#quad_gantry_level)
- **當時的行程**　X 21–301 mm、Y 22–302 mm，Z 軟體上限 150 mm。XY 第一段歸零設 30 mm/s，當次受全域 20 mm/s 限制。第二段 2 mm/s，退回 10 mm。

### 11/20｜加熱、進料與第一張成功的測試片

熱端採 Generic 3950、上限 230°C、最大功率 50%。先驗證熱床 60°C 與熱端 210°C。進料曾卡住，熱退料後剪除變形線頭，再裝料即確認噴嘴出料。第一張單層片黏床不良而取消，第二張按下表完成。

| 項目 | 成功條件 |
|---|---|
| 材料與模型 | SUNLU 黑色 PLA，30 × 30 mm 單層片 |
| 噴嘴／熱床 | 210°C／65°C |
| 首層厚度／速度 | 0.20 mm／20 mm/s |
| 床網 | 沿用 60°C 建立的床網，高低差約 0.074 mm |

當晚完成 65°C 重印檔與 20 mm 方塊 3MF、G-code。修正首次匯出帶入的 35°C 床溫及加速度覆寫。方塊切片為 100 層、預估 38 分 26 秒、約 4 g，切片預估與實物尺寸驗收分開記錄。[Klipper 床網](https://www.klipper3d.org/Bed_Mesh.html)

### 首印後至 11 月下旬｜列印中調整

空中送料正常，曾只有第一層出現擠出機「答答」聲，後面各層正常。列印中將 Z offset 累加到 **+0.08 mm** 後，現場回報首層看起來正常，隨後持續列印並逐步試加速。這是該次列印的調整量，重開機後是否保留仍待確認。

後續回報的運動限制如下，供比較當次試印。速度百分比與實際達到的速度沒有完整量測紀錄。

| Klipper 參數 | 回報值 |
|---|---|
| max_velocity | 100 mm/s |
| max_accel | 1500 mm/s² |
| minimum_cruise_ratio | 0.5 |
| square_corner_velocity | 5 mm/s |

**11/26 冷開機 Z 歸零紀錄。** 本機手動流程曾在床中央量到噴嘴間隙約 5 mm，靠近約 1 mm 後探頭回報 4.343 mm，隨後歸零成功。這是單次觀測。當天也重寫了本機的 `Z_SETUP_AUTO` 巨集，其 `GAP` 參數採床中央實測的噴嘴間隙；當日紀錄將新版自動流程列為待機旁驗證。

待補實測包含冷開機後在 65°C 重建床網的首層結果、20 mm 方塊的 XYZ 尺寸、流量與壓力提前值、馬達電流額定值的表示方式，以及 Z 傳動實際齒數。11/26 另討論了原廠過濾器、多色擴充與自動斷電，這些仍屬改裝規劃。[Klipper 壓力提前校正](https://www.klipper3d.org/Pressure_Advance.html)

### 影音與原始紀錄索引

- [組裝播放清單](https://www.youtube.com/playlist?list=PLXcVv43EZh9DzcPPF0IUVnpVdxQTQX8nE)
- [StealthBurner 工具頭初步組裝](https://youtu.be/nUXnAp33F-E)
- [電路手冊影片](https://youtu.be/QlRJuOgBb7Y)

實機工作目錄名為 voron-recovery。11/18 連線與追線見 2026-11-18.md，校正與首印見 CALIBRATION_RESULTS.md，設定審查見 CONFIG_REVIEW.md。首印前後的操作紀錄另見 CALIBRATION_PLAN.md、PRE_PRINT_CHECKLIST.md、PLA_TEST_SETUP.md。這些檔名供持有原始工作目錄者查找。本篇依組裝者回報整理，未隨文附上原始設定、照片或可直接執行的 G-code。

<a id="english"></a>

## English

This log follows the assembly and commissioning of one Taiwan-market 110 V printer running Klipper and OrcaSlicer. It printed its first successful 30 × 30 mm single-layer test on 20 November 2026. The measurements and settings below belong to the stages of the build when they were recorded.

**If this is your first build of this kit, start with these three checkpoints.**

1. **After assembling the frame**, measure its diagonals and check that the rail carriages move freely. Then check the tooth counts and routing of both A/B belts.
2. **Before the first homing move**, use `QUERY_ENDSTOPS` to check that each X/Y endstop reads `open` when released and that pressing it changes the corresponding axis to `TRIGGERED`. Follow Klipper’s individual motor test to verify each motor’s position and direction, including which gantry corner each Z motor moves. Once XY motion is verified, measure the physical nozzle-to-bed gap at the center of the bed and check the Cartographer probe’s usable range. If it reports `inf`, pause and check the gap before homing Z. [Klipper stepper motor checks](https://www.klipper3d.org/Config_checks.html#verify-stepper-motors)
3. **For the first print**, use a single-layer test and record the bed temperature used for meshing, the bed temperature during printing and the Z offset. The QGL spreads, travel limits and temperatures below are dated observations from this machine for comparison with your own results.

### From 23 September | Kit selection and hardware

I chose the Ultra 300 for its open-source design, community support and potential for a future multicolor upgrade, with a budget of about NT$30,000. I ordered the V6 “Only Functional Parts” set separately. The main kit and printed parts shipped in two boxes. By 3 November, both had arrived and assembly had started.

| Component | Installed hardware |
|---|---|
| Motion system | 300 mm version, MOONS motors, VIVEDINO linear rails, 9 mm Z belts |
| Controller | BTT Manta M8P V2.0, CB1 V2.2, six TMC2209 drivers |
| Toolhead | StealthBurner, Clockwork 2 (CW2), EBB SB2209 RP2040 CAN and SB0000 |
| Hotend | Formbot TZ‑V6‑2.0, blue D version, 0.4 mm nozzle, 24 V / 50 W heater, 100 kΩ B3950 NTC thermistor |
| Heated bed | 110 V / 450 W, Omron G3NB-210B solid-state relay (SSR) |
| Probe | Cartographer over CAN |

I used the Voron manual alongside Formbot’s build notes. Some Formbot illustrations show Tap and an earlier controller layout. For this build, I used the Cartographer documentation for the probe and the M8P V2.0 pinout for the controller. [Voron 2.4 R2 assembly manual](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/Manual/Assembly_Manual_2.4r2.pdf) · [Formbot build notes](https://github.com/FORMBOT/Voron-2.4/blob/main/Build%20Notes/README.md) · [Cartographer documentation](https://docs.cartographer3d.com/) · [M8P V2.0 board files](https://github.com/bigtreetech/Manta-M8P/tree/master/V2.0)

### Early November through 8 November | Frame, Z drives, bed and gantry

1. **Frame and rails.** The frame diagonals were within 2 mm of each other. Rail mounting holes vary by position on the 300 mm version. Formbot references pages 25, 88 and 101 of the main manual. At the location on page 88, start at the second hole and leave the end hole free for a T-nut. Keep the rail carriage stops in place during assembly.
2. **Z drives.** I checked the order of the 80T and 20T components, bearings and M5 shims. Following the assembly video, I fitted a **2 mm shim** in the middle position. After installing the motor and belt, I observed about **1 mm of axial movement** when closing the blue tensioning lever. The final axial position still needs to be measured.
3. **Bed.** I centered the bed left to right, with the center at approximately 150 mm. The provisional front-to-back spacing was 30–32 mm. The bed was installed by 8 November. After reinstalling it, recheck nozzle and probe reach at the front and rear edges.
4. **Gantry and Z joints.** On 8 November the gantry frame was assembled and awaiting installation. Two joints shifted as their M5×40 fasteners were tightened. During reassembly, check squareness before and after tightening and compare carriage resistance along the full rail. The printer subsequently completed homing and gantry leveling.
5. **A/B belts.** Formbot’s supplement to page 122 calls for checking the lengths and tooth counts of both belts before routing them along the CoreXY path. Voron’s reference is approximately 110 Hz when plucking the specified 150 mm free span. This printer’s final frequency still needs to be measured. [Voron belt tension procedure](https://docs.vorondesign.com/tuning/secondary_printer_tuning.html#belt-tension)

### 8–17 November | StealthBurner, CAN harness and electronics bay

| Assembly | Build and service notes |
|---|---|
| CW2 and hotend mount | I used the V6 printed parts. I checked gear mesh and the anti-squish adjustment against page 30 of the StealthBurner manual and the Formbot video, then checked filament-path alignment before fitting the hotend. |
| SB0000, SB2209 and fans | Following Formbot’s supplement to pages 56–58, I installed the 5015 blower together with the SB0000 and mated the board to the SB2209. Check header orientation, fan ports and voltage against the RP2040 board drawing and fan labels. I confirmed the hotend cooling fan spun before the first print. |
| Cartographer and harness | I checked the M3 flat-head mounting points, CAN cable, support wire and `Printed_Part_for_CAN_Cable_V1.2`. Probe offsets on this build were X 0 mm and Y +20 mm. Screw length and mounting height still need measurement. |
| Hotend temperature sensing | The heater cartridge measured about 12 Ω. The thermistor pair measured about 101 kΩ at room temperature and fell to about 93 kΩ when warmed by hand. It connects to TH0 on the toolhead. On 20 November, Formbot confirmed the B3950 curve for the blue D version. The final 31865 DIP switch positions remain unverified. |
| Toolhead LEDs | All three GRBW LEDs produced white light at 50%. The purchase record did not identify the LED chip. |
| Controller and motors | The 26 November configuration maps X and Y to M1 and M2 on the M8P V2.0. The four Z drivers are **Z → M8, Z1 → M7, Z2 → M5, Z3 → M4**. M3 and M6 are unused. On reassembly, check UART, DIAG, driver orientation and motor connectors against the board silkscreen. [BTT pin mapping](https://github.com/bigtreetech/Manta-M8P/blob/master/V2.0/Firmware/generic-bigtreetech-manta-m8p-V2_0.cfg) |
| Bed SSR and thermistor | On 18 November I traced the low-voltage SSR control to HE1 / PA1 and the bed thermistor to THB / PB1. The bed heater measured about 27–28 Ω. For mains-side protective earth, terminals and SSR wiring, refer to the complete wiring diagram. |
| XY endstops | Both axes use normally closed mechanical switches. After harness changes, compare released and pressed states with `QUERY_ENDSTOPS` before testing homing. |

[StealthBurner manual and drawings](https://github.com/VoronDesign/Voron-Stealthburner) · [BTT EBB documentation for SB2209 CAN (RP2040)](https://github.com/bigtreetech/EBB) · [Voron electrical wiring](https://docs.vorondesign.com/build/electrical/) · [Klipper initial configuration checks](https://www.klipper3d.org/Config_checks.html)

### 18–20 November | Startup, homing and quad gantry leveling

- **18 November.** The CB1 booted. I could connect from my phone using SSH and open Mainsail. I switched the M8P from USB serial to a 1 Mbps USB-to-CAN bridge and identified three nodes on the bus: M8P, SB2209 and Cartographer. [CB1 image releases](https://github.com/bigtreetech/CB1/releases) · [Klipper CAN bus documentation](https://www.klipper3d.org/CANBUS.html)
- **19 November.** I prepared the first-print checklist and reviewed travel limits, probe safeguards, quad gantry leveling (QGL), bed meshing and the OrcaSlicer start and end G-code.
- **20 November.** I confirmed Mainsail and SSH access from my phone over Wi-Fi / Tailscale. I simplified the Z setup macro, fixed a shutdown triggered by dashboard queries during probe initialization and added independent controls for the camera and probe-distance polling.
- **QGL test.** With both controls off, three consecutive QGL runs completed in one boot. Before correction, the height spreads across the four points were **0.219, 0.023 and 0.003 mm**, respectively. Isolating the cause of the earlier `Timer too close` error would require testing the two services separately. [Klipper QGL parameters](https://www.klipper3d.org/Config_Reference.html#quad_gantry_level)
- **Travel at this stage.** X was 21–301 mm, Y was 22–302 mm and the Z software limit was 150 mm. The first XY homing pass was configured for 30 mm/s and subject to a 20 mm/s global limit during this test. The second pass was 2 mm/s with 10 mm of homing retract.

### 20 November | Heating, filament loading and first successful print

The hotend used Klipper’s Generic 3950 sensor setting, a 230°C limit and a 50% maximum heater power setting. I first verified heating to 60°C at the bed and 210°C at the hotend. After a loading jam, I unloaded the filament hot, trimmed the deformed tip and reloaded until it extruded. I canceled the first single-layer print because of poor adhesion. The second print completed under these conditions.

| Item | Successful test conditions |
|---|---|
| Material and part | SUNLU black PLA, 30 × 30 mm single-layer test |
| Nozzle / bed | 210°C / 65°C |
| First-layer height / speed | 0.20 mm / 20 mm/s |
| Bed mesh | Reused a mesh measured at 60°C, with a height range of about 0.074 mm |

That evening I prepared a 65°C reprint file and the 3MF and G-code for a 20 mm cube. I corrected a 35°C bed setting and an acceleration override in the original export. The slicer estimated 100 layers, 38 min 26 s and about 4 g for the cube. Its printed dimensions still need measurement. [Klipper bed mesh](https://www.klipper3d.org/Bed_Mesh.html)

### After the first print through late November | Adjustments during printing

Filament extruded normally in free air, but on one print the extruder clicked during the first layer. The later layers ran normally. After the cumulative Z-offset adjustment reached **+0.08 mm** during printing, the first layer looked normal and testing continued at progressively higher speeds. Whether that adjustment persisted after reboot remains unverified.

These are the motion limits reported for that trial. Measurements of actual speed at each speed override are incomplete.

| Klipper parameter | Reported value |
|---|---|
| `max_velocity` | 100 mm/s |
| `max_accel` | 1500 mm/s² |
| `minimum_cruise_ratio` | 0.5 |
| `square_corner_velocity` | 5 mm/s |

**26 November cold-start Z homing test.** During a manual test, the measured nozzle-to-bed gap at the bed center was about 5 mm. After the gap was reduced by about 1 mm, the probe reported 4.343 mm and Z homing succeeded. These values describe a single test. The machine-specific `Z_SETUP_AUTO` macro was also revised that day. Its `GAP` parameter takes the measured nozzle-to-bed gap at the bed center. The 26 November log lists the revised automatic sequence as awaiting verification at the printer.

Items still to verify include the first layer after a cold boot with a fresh 65°C mesh, the cube’s X/Y/Z dimensions, flow and pressure advance, the convention used for motor current ratings, and the installed Z drivetrain tooth counts. On 26 November we also discussed the stock filter, multicolor expansion and automatic power-off as future modifications. [Klipper pressure advance calibration](https://www.klipper3d.org/Pressure_Advance.html)

### Videos and original build records

- [Assembly playlist](https://www.youtube.com/playlist?list=PLXcVv43EZh9DzcPPF0IUVnpVdxQTQX8nE)
- [StealthBurner toolhead initial assembly](https://youtu.be/nUXnAp33F-E)
- [Wiring manual video](https://youtu.be/QlRJuOgBb7Y)

The original working directory is named `voron-recovery`. In that directory, `2026-11-18.md` covers connectivity and wiring, `CALIBRATION_RESULTS.md` covers calibration and the first print, and `CONFIG_REVIEW.md` covers the configuration review. For the surrounding first-print work, see `CALIBRATION_PLAN.md`, `PRE_PRINT_CHECKLIST.md` and `PLA_TEST_SETUP.md`. This account is based on the builder’s reports. The original configuration, photos and executable G-code are kept separately.
