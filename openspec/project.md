# Photo Layout App

## Background

我在發 IG 貼文或是和朋友使用通訊軟體聊天時，會使用照片分享近日的點滴，我有時不希望傳送過多張的照片，導致目標議題失焦或是洗板。喜歡透過 Layout 程式事先做好相簿拼貼，將 2~4 張照片抓重點合併，再傳到 IG 限時動態或是聊天室。問題是現在的軟體 Layout 很多廣告付費感覺再背景偷分析照片，不然就是 Intagram 自家的 layout 軟體功能不夠豐富，所以我希望開發一個自用的 Android App，讓我快速做到照片拼接，另存新檔。

相似軟體:
    1. layout for instagram: https://about.instagram.com/blog/announcements/introducing-layout-photo-app-from-instagram
    2. Funpic: https://play.google.com/store/apps/details?id=photoeditor.piccollage.grid.collagemaker&hl=zh_TW

## Purpose

使用此專案建立一個 Photo Layout App，先做好自用的必要功能，再考慮網友們的需求做後續擴充支援。
App 必要功能
    1. 讓使用者選取 2~5 張照片，每種數量的照片，會對應到一系列的排版造型 (layout)
    2. 每個 layout 支援細微調整，如照片間距的寬度粗細
    3. 使用者可以調整照片欲擺放在哪一格子裡
    4. 使用者可以調整照片的大小和角度，讓照片的重點顯示在格子裡
    5. 使用者可以匯出照片至手機的檔案系統，路徑與檔名可以自行選擇，上次使用的路徑會記憶

Developer side 必要功能
    1. 有幾種 layout 的款式由開發者決定，可以隨版本更新來擴充
    2. 針對新上架的 layout，開發者腦中想的和 AI Agent 做出的可能有出入，所以需要有一個開發小工具，讓開發者先畫出 framework 圖，再由 Agent 讀圖產生 layout config，並模擬呈現這款 layout config 在 App 上會長怎樣，以及如何做細微調整。如果開發者滿意此 layout 才能放行上架。
    3. 使用 github action 發行 App

## App Workflow


## Consideration

1. 目標先放在 Android App 開發，若有親友迴響再開發 Ios App，優先度低。