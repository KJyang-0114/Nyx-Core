# Nyx-Core — YOLO 即時視覺閱讀與重構實驗

**這是保留技術學習痕跡的歷史衍生專案：用來理解螢幕擷取、YOLO、TensorRT、GUI 與 input adapter 如何串成即時資料流。**

> Historical derivative study of a Windows YOLO pipeline. Kept public for technical reading and provenance, not presented as an independently authored system.

## Provenance 與本人貢獻

這個 repo 保留了 `Passer1072/RookieAI_yolov8` 的上游 commit history。GitHub 顯示的主要 contributors 是 Passer1072 與 molanp，不是 AI agent 帳號。

KJyang 在目前歷史中可驗證的改動有限：

- 將 `RookieAI_YOLOv8.py` 重命名為 `Nyx_Core.py`。
- 調整部分公告 URL、GUI tab 名稱與 README 包裝。
- 沒有證據支持「整體架構與整合由本人獨立完成」，因此不這樣宣稱。

![Nyx-Core data flow](assets/architecture.png)

## 技術閱讀重點

- Windows 螢幕擷取：DXcam / MSS。
- Inference：YOLO `.pt`、ONNX / TensorRT `.engine`。
- 後處理：confidence、class、bounding box、target offset。
- 狀態與 UI：CustomTkinter 參數面板、JSON settings。
- Input adapter：win32、mouse library、Logitech DLL。

## 技術與產品反思

1. **可運行不等於可交付。** Repo 含巨大 model、installer、DLL 與環境檔，重現性與 supply-chain 邊界不夠清楚。
2. **即時系統需要可量測指標。** 應分開 capture latency、inference latency、post-processing latency 與 input latency，不用「毫秒級」籠統宣稱。
3. **來源比包裝重要。** 衍生專案必須保留上游作者、license 與本人 diff，否則 contributor 頁會直接暴露矛盾。
4. **輸入自動化具有濫用風險。** 本 repo 保留既有技術證據，不將線上競技優勢當成作品成效。

## 狀態

**歷史技術學習檔案。** Windows + NVIDIA 環境依賴高；本次沒有在 macOS 上偽造執行結果。原始介面圖保留在 `images/`。
