# Multimedia Learning Hub — Topic #3: Multimedia Transformation and Processing
# 多媒體學習網站：Topic #3 多媒體轉換與處理

本儲存庫為《Introduction to Multimedia Communications》期末小組專題網站（參考範例格式：`yiling930910/multimedia-learning-hub-template`），主題為 **Topic #3 — Multimedia Transformation and Processing**。

## 網站大綱｜Site Map

```text
Home / 首頁 (index.html)
├── Topic, learning objectives, members, navigation / 主題、學習目標、成員與導覽
├── 1. Digital Multimedia Representation / 數位多媒體表示 (section-1.html)
├── 2. Image Resizing and Interpolation / 影像縮放與內插 (section-2.html)
├── 3. Geometric Image Transformations / 幾何影像轉換 (section-3.html)
├── 4. Frequency-Domain Transformations / 頻域轉換 (section-4.html)
├── 5. Color-Space Transformations / 色彩空間轉換 (section-5.html)
├── 6. Efficient Multimedia Processing / 高效率多媒體處理 (section-6.html)
├── Resource library / 資源庫 (resources.html)
└── Team contributions / 小組貢獻紀錄 (contributions.html)
```

## 儲存庫檔案結構｜Repository Layout

```text
.
├── index.html              # 首頁（GitHub Pages 入口頁）
├── section-1.html          # 第 1 章：Digital Multimedia Representation
├── section-2.html          # 第 2 章：Image Resizing and Interpolation
├── section-3.html          # 第 3 章：Geometric Image Transformations
├── section-4.html          # 第 4 章：Frequency-Domain Transformations
├── section-5.html          # 第 5 章：Color-Space Transformations
├── section-6.html          # 第 6 章：Efficient Multimedia Processing
├── resources.html          # 小組資源庫
├── contributions.html      # 小組分工與貢獻紀錄
├── style.css               # 全站共用樣式表
├── .nojekyll               # 停用 Jekyll 處理以確保靜態檔原樣發布
├── en/                     # 英文版全站（index.html、section-1～6.html、resources.html、contributions.html，與繁中版一鍵互切）
├── images/                 # 各章 Markmap 心智圖（section1–6markmap）與附圖
└── section4/               # 第 4 章原始初稿（DFT_DCT_DWT初稿.docx）與工作紀錄
```

## 使用 GitHub Pages 發布｜Publish with GitHub Pages

1. 開啟本儲存庫的 **Settings → Pages**。
2. 在 **Build and deployment → Source** 選擇 **Deploy from a branch**。
3. 分支選擇 `main`，資料夾選擇 `/(root)`，點擊 **Save**。
4. 等待部署完成後，開啟顯示的公開網址並使用無痕視窗測試所有頁面與圖片是否正常載入。
