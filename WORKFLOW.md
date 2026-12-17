# 一支舊手機如何記錄一次列印

[組裝與調機](README.md) · [English](#english)

我把一支舊 Android 手機固定在 Voron 旁邊，讓它兼做監控面板與縮時相機。最有用的地方是把照片、切片版本和耗料紀錄對到同一次列印。下次看到某個卡扣不合，就能回頭找出當時印的是哪一版。

## 從想法到下一盤

| 階段 | AI 協助 | 我會確認 |
| --- | --- | --- |
| 建模 | 把需求整理成尺寸、固定方式與避讓空間 | 實量接觸面，先試印配合部位 |
| 切片 | 比對相似工件的擺法、支撐和耗料 | 在 OrcaSlicer 逐層看接觸面、走線與拆支撐空間 |
| 排程 | 依材料、顏色與版本整理待印盤 | 備料與順序，逐盤決定是否開印 |
| 觀察 | 整理照片、缺陷與當時條件 | 現場看首層，取件後檢查外觀、尺寸和試裝 |
| 結案 | 核對機台送絲與切片估算，整理下一輪要改的參數 | 區分完印、取消、中斷，避免把重印併成同一次 |

## 實例：手機支架與卡扣試片

| 完印盤件 | 材料 | 機台送絲 | 整盤切片估重 |
| --- | --- | ---: | ---: |
| 手機架雙臂、消光罩、上下鎖座 | 黑色 ABS | 29.957 m | 89.35 g |
| 底蓋卡扣試片 | 橘色 ABS | 1.114 m | 3.32 g |

資料取自兩筆完印紀錄。重量沿用當時切片設定，未實秤。送絲長度與估重描述同一盤，分開看。完印只代表作業結束，卡扣鬆緊還要試裝。

## 監控面板與縮時

這套面板叫 Voron Ember。熄屏拍攝模式會定時保存照片，例如每 10 秒一張。它不錄音，也不會留下兩張照片之間的連續畫面。另一支手機上的 Viewer 用來查看進度。

截至 2026-12-17，已在實機確認熄屏存圖、喚醒恢復和縮時預覽播放。第二支手機首次配對、跨網切換和整盤結案後的自動合成仍待完整實機驗收。

這裡分享的是工作紀錄。監控不能代替現場看護。控制程式、配對設定、私人影像和機台連線資料未隨文公開。

## English

An old Android phone doubles as a Voron display and a time-lapse camera. I match each print to its revision, photos and filament record. AI helps compare past parts, prepare CAD and slicing changes, sort the queue and summarize failures. I check clearances, review toolpaths, authorize each start and test the fit in person.

The black ABS phone mount parts used 29.957 m of recorded filament feed. The orange ABS latch sample used 1.114 m. The slicer estimated 89.35 g and 3.32 g respectively. Neither weight was measured.

Screen-off capture, wake recovery and preview playback have been tested on the device. Viewer pairing on the target phone, network changes and automatic end-of-job rendering still need field testing. This log contains no control software, private footage or connection settings.
