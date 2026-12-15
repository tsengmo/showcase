# T12+E組 社區獨居活動感測（PIR 版）

> 2026-12-24 跨域 Capstone 學生專題構想成果發表交流會展示專用 repo（LB0105，13:40 報到，E 組於 15:25 後段發表）。

社區獨居長者居家活動感測系統：以**非影像**方式守護獨居長者的安全——不使用鏡頭、不錄音，只用 PIR 紅外線動作感測偵測家中活動；長時間無活動時觸發關懷警示，提醒關懷志工電話確認或到宅訪視。

## 問題背景

- 獨居與「偽獨居」長者在宅發生跌倒、身體不適時，往往無人即時發現。
- 影像式監控雖能偵測異常，卻侵入長者隱私、容易被拒絕安裝。
- 本專題以 PIR 活動感測取代鏡頭：只知道「有沒有活動」，不知道「在做什麼」，兼顧安全與尊嚴。
- 警示後續由關懷志工訪視接手，訪視簡記可整理為標準化紀錄草稿，經社區據點社工確認後生效；個案僅以去識別化代號（如 `home01`）記錄。

## 系統架構

```
HC-SR501 PIR ──GPIO27──┐
蜂鳴器 ────────GPIO26──┤ ESP32 ──Wi-Fi/MQTT──> EMQX Broker ──WSS──> 展示 Dashboard（瀏覽器）
18650 分壓 ────GPIO34──┘                                          └─> 志工/社工關懷確認
```

- **感測端**：ESP32 + HC-SR501 PIR 動作感測器 + 有源蜂鳴器 + 18650 電池檢測
- **傳輸**：MQTT（EMQX 公開 Broker `broker.emqx.io`），每 2 秒上傳狀態
- **儀表板**：`index.html`（GitHub Pages），含模擬展示模式與即時 MQTT 模式

## 硬體接線

| 元件 | 接線 | 說明 |
|---|---|---|
| HC-SR501 PIR | OUT → GPIO 27，VCC → 5V，GND → GND | 人體紅外線動作感測 |
| 有源蜂鳴器 | + → GPIO 26，− → GND | 警示輸出 |
| 18650 電池檢測 | 100k:100k 分壓 → GPIO 34（ADC1） | 電壓換算電量（3.30–4.20V 對應 0–100%） |

## 韌體

- 位置：`firmware/main.cpp`（Arduino 架構，需安裝 PubSubClient 函式庫，開發板選 ESP32 Dev Module）
- Wi-Fi 僅支援 2.4GHz；檔案開頭 `ssid` / `password` 為**佔位符**，燒錄前改為現場網路，**請勿把真實帳密 commit 進 repo**
- 暖機 30 秒（`WARMUP`），30 秒無移動即警示（`ALERT`，**展示測試門檻**；正式部署請把 `NO_MOTION_LIMIT` 改為 4 小時）
- 電池偵測每 2 秒取 16 次 ADC 平均；`CALIB_FACTOR` 預設 2.00，可用三用電表微調

## MQTT 訊息格式

- Topic：`t12/elderly_care/room01`
- Broker：韌體 `broker.emqx.io:1883`；Dashboard `wss://broker.emqx.io:8084/mqtt`
- Payload：`{"status":"WARMUP|NORMAL|ALERT","idle":未偵測移動秒數,"battery":電量百分比,"voltage":電壓}`

## 展示 Dashboard

**線上展示：https://tsengmo.github.io/t12-e-community-elderly-activity-sensing-showcase/**

- **模擬展示模式**（預設）：自動產生暖機→正常活動→警報→恢復的循環數據，現場無網路、無硬體也能完整展示
- **即時感測模式**：透過 MQTT WSS 訂閱感測器即時狀態（活動狀態、未偵測移動時間、最後活動時間、警報次數、電池電量）
- 活動趨勢圖即時繪製未偵測移動秒數與 30 秒警示門檻
- 響應式介面，手機與桌面皆可使用

## 展示資訊

- 活動：跨域 Capstone 學生專題構想成果發表交流會
- 時間：2026-12-24（四）14:00–17:00，13:40 報到；E 組於 15:25 後段發表
- 地點：LB0105
- 講稿大綱：[`docs/展示講稿大綱.md`](docs/展示講稿大綱.md)

## 與原 repo 的關係

本 repo 為發表會展示整合版，主軸採老師一開始確定的 T12 PIR 版，整合 E 組社區訪視應用情境：

- T12 本體：[t12-community-elderly-non-video-activity-sensing](https://github.com/tsengmo/t12-community-elderly-non-video-activity-sensing)（PIR 感測韌體與儀表板）
- E 組：[group-e-community-activity-sensing](https://github.com/tsengmo/group-e-community-activity-sensing)（社區獨居與偽獨居訪視系統、警示分級與訪視草稿邏輯）

## 隱私與倫理

- 全程非影像、非錄音偵測，不設鏡頭；個案僅以去識別化代號記錄。
- 部署前須取得長輩（或家屬）知情同意，並告知可隨時要求拆除。
- 系統僅提供活動警示，不做醫療診斷；高風險轉介評估屬社工專業判斷。

## 已知限制

- PIR 無法偵測靜止不動的人（久坐、睡眠、跌倒昏迷），正式部署建議搭配門磁或多點 PIR，並以 4 小時為警示門檻降低誤報。
