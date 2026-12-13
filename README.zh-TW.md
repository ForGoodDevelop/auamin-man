# AuAmin Man｜包准阿明

<p align="center"><img src="assets/branding/01_auamin_public_logo.png" alt="包准阿明公開版標誌" width="176"></p>

**萬事應允，一手包辦。核准疲勞終結者。**

**Public Edition v1.5.0｜Portfolio Preview Release（作品集預覽發行版）**

[English](README.md) · [架構](ARCHITECTURE.md) · [測試證據](TEST_REPORT.md) · [已知限制](KNOWN_ISSUES.md)

> **2026-12-13｜作品集預覽階段。** 本專案源自已有多版本研發及實際使用經驗的 v1.4.0。公開版原始碼、Windows 安裝包、正式 Release 與版本標籤尚未發布或驗收。此頁展示產品、技術架構及歷史研發證據，不代表可下載的正式軟體已完成。

## 讓人類重新做人類：Make Humans Human Again.

當 AI Agent 能夠持續工作，人類卻仍須守在螢幕前處理核准、檢查工作階段、保存執行紀錄。阿明因此誕生：以 Zero-LLM 架構提供 Windows 導向的 AI Agent 工作流程管理、Human-in-the-Loop 授權協助、健康監控及數位證據歸檔。

| 核心功能 | 設計範圍 |
| --- | --- |
| 瀏覽器與工作階段 | Chrome／Edge、多 Profile、指定對話及同 Profile 監控；Chat／Work／Dot／Unknown 模式辨識 |
| 授權及風險管理 | 使用者明確授權的範圍、時間與工作階段；事件歸屬、風險提示、緊急停止 |
| 數位證據 | 核准事件生命週期、Payload、條件式截圖、歷程保存 |
| 本機與雲端 | SQLite、本機歸檔、選用 Google Drive 同步與讀回驗證 |
| 健康及診斷 | 本機 Dashboard、狀態通知、獨立 Watchdog、CLI |
| AI 輔助設定 | 規劃中的外部 Setup Assistant、內建 Prompt Studio，以確定性模板生成提示詞 |

Zero-LLM 指核心執行階段採確定性 Go 邏輯，不呼叫外部語言模型；這與開發過程運用 AI 協作，以及使用者自行將提示詞交給其他 AI 工具不同。

<p align="center"><img src="assets/branding/02_hero_key_visual.png" alt="包准阿明品牌主視覺" width="880"></p>

## 阿明的四種狀態

以下為公開版品牌插圖，呈現預定的狀態語彙，並非軟體實機畫面。

| 正常 | 警示 |
| :---: | :---: |
| <img src="assets/branding/03_mascot_normal.png" alt="正常" width="146"> | <img src="assets/branding/04_mascot_alert.png" alt="警示" width="146"> |
| 服務運作正常或已恢復 | 有狀況需要查看或處理 |

| 待機 | 休眠 |
| :---: | :---: |
| <img src="assets/branding/05_mascot_idle.png" alt="待機" width="146"> | <img src="assets/branding/06_mascot_sleeping.png" alt="休眠" width="146"> |
| 就緒，正等待工作 | 服務暫停或尚未啟動 |

[品牌美術清冊](BRAND_ASSET_MANIFEST.md)

## 研發證據

v1.4.0 正式交付報告記錄全專案自動化回歸測試通過（186.602 秒）、Linux／Headless Chrome 驗證、Windows x64 交叉編譯與 PE 資源檢查。後續 Windows 實機觀測仍有缺陷待修。這些是歷史基線成果，不是 v1.5.0 驗收結果。

詳見 [TEST_REPORT](TEST_REPORT.md)、[KNOWN_ISSUES](KNOWN_ISSUES.md) 與 [發布清單](PUBLIC_RELEASE_CHECKLIST.md)。

## 快速開始

目前公開安裝包尚未提供。請參考[預定首次設定流程](GETTING_STARTED.md)、[Google Drive OAuth 指南](GOOGLE_DRIVE_OAUTH_GUIDE.md)及[提示詞生成器規劃](PROMPT_STUDIO_GUIDE.md)，勿以私人版套件代替公開版本。

## 技術架構

Go 核心、本機主控台、瀏覽器適配器、工作階段及授權引擎、證據與持久化層、雲端同步、健康守護及 CLI 分層協作。公開版規劃獨立安裝與資料位置、泛用設定、靜態公開角色美術，並停用原動態陪伴引擎。[詳細架構](ARCHITECTURE.md)

## 從南島啟航，向 AI 時代應允

Au 取自原始南島語中一聲古老的「是」*au₂*；Amin 取自「全部、完成」*amin*。從泰雅語、巴布拉語，到布農語、排灣語及阿美語，今天仍能找到這些語言的連結。Au 與 all 近音，Amin 諧音阿明，Man 向 Yes Man 及助手型英雄致意；包准則是包辦核准、包準沒問題的雙關。仔細看看，名字還藏著一張微笑的臉：**AuA**。

**AuA — All approved, all accomplished.**

數千年前，語言隨航程跨越海洋；今天，阿明穿梭於 AI 工作流程之間，讓人類把時間留給真正值得投入的事情。

[完整中文品牌故事](BRAND_STORY.zh-TW.md) · [English brand story](BRAND_STORY.md)

Born in Taiwan. Inspired by Austronesian roots. Built for the Agent Era.

## 發行與授權

[ForGoodDevelop](https://github.com/ForGoodDevelop) 旗下研發作品。公開版程式授權策略尚待決定；本儲存庫目前是作品集介紹，非正式原始碼發行。[安全設計](SECURITY.md) · [第三方素材與相依](THIRD_PARTY_NOTICES.md)
