# 第三方元件與授權

`index.html` 內嵌了以下開放原始碼元件與資料。各元件依照它們自己的授權條款，授權全文放在 `licenses/` 資料夾，程式裡「使用說明 → 關於開發者」也可以展開閱讀。

| 元件 | 用途 | 版權 | 授權 | 授權檔 |
|---|---|---|---|---|
| PDF.js 4.10.38 | 讀取 PDF | Copyright 2024 Mozilla Foundation | Apache-2.0 | licenses/Apache-2.0.txt |
| pdf-lib 1.17.1 | 產生 PDF | Copyright (c) 2019 Andrew Dillon | MIT | licenses/MIT-pdf-lib.txt |
| 　└ pako（包在 pdf-lib 裡，壓縮用） | PDF 壓縮 | Copyright (C) 2014-2017 Vitaly Puzrin and Andrei Tuputcyn | MIT 與 Zlib | licenses/MIT-pako.txt |
| 　└ tslib（包在 pdf-lib 裡） | 程式輔助函式 | Copyright (c) Microsoft Corporation | Apache-2.0（版權說明保留在程式開頭） | licenses/Apache-2.0.txt |
| ONNX Runtime Web 1.20.1 | 執行辨識模型 | Copyright (c) Microsoft Corporation | MIT | licenses/MIT-onnxruntime.txt、licenses/ThirdPartyNotices-onnxruntime.txt |
| Basic Pitch | 音檔扒譜模型 | Copyright 2022 Spotify AB | Apache-2.0 | licenses/Apache-2.0.txt、licenses/NOTICE-basic-pitch.txt |
| PaddleOCR PP-OCRv3 中文辨識模型 | 中文字辨識 | Copyright (c) PaddlePaddle Authors | Apache-2.0 | licenses/Apache-2.0.txt |
| RapidOCR（上面模型的 ONNX 轉換版與字表） | 中文字辨識 | Copyright RapidAI | Apache-2.0 | licenses/Apache-2.0.txt |
| OpenCC 簡轉繁字表（經由 opencc-js） | 把辨識到的簡體字轉成繁體 | OpenCC：Copyright Carbo Kuo (BYVoid) and contributors；opencc-js：Copyright (c) 2020-2021 The nk2028 Project | OpenCC：Apache-2.0；opencc-js：MIT | licenses/Apache-2.0.txt、licenses/MIT-opencc-js.txt |
| lamejs 1.2.1 | 產生 MP3（改寫自 LAME） | Copyright Alex Zhukov | LGPL-3.0 | licenses/LGPL-3.0.txt、licenses/GPL-3.0.txt |
| Adobe CMap 字碼表 | PDF 中文字 | Copyright 1990-2023 Adobe | BSD-3-Clause | licenses/BSD-3-Clause-Adobe-CMap.txt |

ONNX Runtime 本身又用到其他第三方程式，微軟官方的完整第三方聲明放在 `licenses/ThirdPartyNotices-onnxruntime.txt`。

## 關於 lamejs（LGPL-3.0）
- 本工具**沒有修改** lamejs。它在 `index.html` 裡是一個獨立的 `<script>` 區塊（開頭有 lamejs 的版權說明），使用者可以換成其他版本的 lamejs。
- 同一份程式也單獨放在 `third_party/lamejs/lame.min.js`，附 LGPL-3.0 全文與 LAME 專案說明。
- lamejs 原始碼：https://github.com/zhuker/lamejs　LAME 專案：https://lame.sourceforge.net

## 各元件原始碼網址
- PDF.js：https://github.com/mozilla/pdf.js
- pdf-lib：https://github.com/Hopding/pdf-lib　pako：https://github.com/nodeca/pako
- ONNX Runtime：https://github.com/microsoft/onnxruntime
- Basic Pitch：https://github.com/spotify/basic-pitch
- PaddleOCR：https://github.com/PaddlePaddle/PaddleOCR　RapidOCR：https://github.com/RapidAI/RapidOCR
- OpenCC：https://github.com/BYVoid/OpenCC　opencc-js：https://github.com/nk2028/opencc-js
- Adobe CMap：https://github.com/adobe-type-tools/cmap-resources
