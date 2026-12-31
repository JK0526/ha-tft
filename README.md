# TFT 按鈕控制 Home Assistant

將 TFT 螢幕送出的按鈕指令，經由 Node-RED 與 MQTT 轉為 Home Assistant 自動化動作。

```
TFT（AA 55 XX）→ Node-RED → MQTT tft/button（1～255）→ Home Assistant 藍圖
```

## 需求

- Home Assistant 2024.10.0 以上，並已設定 MQTT 整合
- MQTT Broker（例如 Mosquitto）
- Node-RED

## 1. 匯入藍圖

[![匯入藍圖](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJK0526%2Fha-tft%2Fblob%2Fmain%2FTFT-Buttons.yaml)

或到 **設定 → 自動化與場景 → 藍圖 → 匯入藍圖**，貼上：

```
https://github.com/JK0526/ha-tft/blob/main/TFT-Buttons.yaml
```

匯入後以此藍圖建立自動化，填入各按鈕的功能編號與執行動作。

- 功能編號為十進位，例如 `AA 55 0A` 請填 `10`；填 `0` 停用。
- 編號與指令的對照請見 [TFT-Commands.xlsx](TFT-Commands.xlsx)，內含 1～255 的完整清單，可在「功能名稱」欄填寫各按鈕用途。
- 每個自動化可設定 10 組按鈕；需要更多時，可再建立一個自動化。

## 2. 匯入 Node-RED 流程

1. 在 Node-RED 選單選擇 **匯入**，貼上或選取 [TFT-NodeRED.json](TFT-NodeRED.json)。
2. 開啟 MQTT 節點，確認 Broker 位址。預設為 `mosquitto`；使用 Home Assistant 官方 Mosquitto 附加元件時，通常應改為 `core-mosquitto`，並填入帳號密碼。
3. 將 TFT 的輸入節點（Serial、TCP 等）接到「TFT button 對外指令解析」。流程本身只附測試用的按鈕，不含實體輸入節點。
4. 部署後按下測試按鈕，確認除錯視窗有收到編號。

輸入必須是 Buffer，且每則訊息剛好是一筆 3 bytes 的指令，否則會被忽略。

## 修改 MQTT 主題

預設主題為 `tft/button`。若要修改，請同步調整藍圖的進階設定、Node-RED 的解析函式，以及訂閱節點。
