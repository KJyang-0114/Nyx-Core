# Nyx-Core

Windows 即時視覺管線，串接螢幕擷取、YOLO 推論、目標後處理、GUI 設定與 input adapter。

![Nyx-Core pipeline](assets/pipeline.svg)

## 開源基礎

Nyx-Core 基於 [Passer1072/RookieAI_yolov8](https://github.com/Passer1072/RookieAI_yolov8)，沿用 MIT License，保留原始 commit history 與 contributors。

這個 fork 依現有架構進行適應性修改：

- 主要入口改為 `Nyx_Core.py`。
- 調整 GUI 分頁、介面文字與公告連結。
- 整理操作入口與技術文件。
- 依模組邊界調整 capture、inference、post-processing、settings 與 input adapter。

## 技術架構

| 階段 | 實作 |
|---|---|
| Capture | DXcam / MSS |
| Inference | YOLO `.pt`、ONNX、TensorRT `.engine` |
| Post-processing | Confidence、class、bounding box、target offset |
| GUI / State | CustomTkinter、JSON settings |
| Input adapter | Win32、mouse library、Logitech DLL |

## 實作重點

### 模組分工

Capture、inference、post-processing 與 input 各自處理不同責任。拆開資料流後，可以分別定位畫面取得、模型格式、輸出解析與裝置介面問題。

### 效能量測

即時管線需要分開觀察 capture latency、inference latency、post-processing latency 與 input latency。GPU、模型、解析度與擷取方式都會影響結果。

### 環境相容

模型、CUDA、TensorRT、Python package 與 DLL 版本需要彼此相容。排查時先確認載入檔案、版本與裝置，再檢查程式流程。

## 執行環境

- Windows
- NVIDIA GPU
- 相容 CUDA / TensorRT 環境
- Python dependencies 依 `requirements.txt`

```bash
pip install -r requirements.txt
python Nyx_Core.py
```

## 限制

- 需要 Windows 與 NVIDIA 執行環境。
- 不同硬體與模型沒有共用效能數字。
- Input adapter 依裝置與驅動程式而異。

## License

沿用上游 MIT License，詳見 [LICENSE](LICENSE)。

