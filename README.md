# llm_teach｜跟 AI 一起工作：給老師的五單元課程

把 bai-collab 各 repo 中與 **LLM／Agent Harness／Claude Code** 相關的內容，整理成一門由淺入深的課。
**網站版（含動畫）：<https://bai-collab.github.io/llm_teach/>**
**遊戲版：<https://bai-collab.github.io/llm_teach/world/>**（操控 3D 老師走過四座島，每座島對應單元一到四；第一島西邊還有 Skill 圖書館）
**Skill 藏書：[skills/](skills/README.md)**（24 本教學相關 skill 原檔，依用途與目的整理）
**風格參考：[SVG 動畫圖鑑 6 種畫風](references/svg-scene-atlas/README.md)**（剪紙層疊、扁平插畫、水彩感、線稿、極簡幾何、3D 說明圖；附風格指令、完整提示詞與縮圖）

## 🧭 課程地圖

```text
[單元一] 認識 AI 協作｜所有老師｜約 23 分鐘
  動畫：老師當導演 → 教師儀表板 → 闖關教材（2D＋3D）→ 用 AI 處理學校行政（剪紙風）→ 學校行政知識庫怎麼建（剪紙風）→ 大膽用 AI，但先備份、寫交接單（剪紙風）
  │
  ▼
[單元二] 為什麼要這樣管 AI｜觀念｜約 35 分鐘
  動畫：電腦怎麼懂字 → 下一個字怎麼選 → 講義 01 什麼是 Harness → 動畫：為什麼要換家審查（3D）→ 講義 07 Agent 架構
  │
  ▼
[單元三] 本工作區怎麼做｜實務｜約 40 分鐘
  動畫：本工作區的 Harness → 講義 02 本機 Harness → 03 eduHarness Skill → 04 Nooa 雲端版
  │
  ▼
[單元四] 動手改造工具｜進階・開發者｜約 40 分鐘
  講義 05 Claude Code Mod Hook → 06 延伸專案
  │
  ▼
[單元五] 教育領域｜所有老師｜約 15 分鐘
  動畫：教師 AI 素養 → 學生 AI 素養
```

講義編號沿用建立時的順序（01～07），上課順序以這張地圖為準；每篇講義開頭都有「上一步／下一步」導覽。

### 單元一　認識 AI 協作（所有老師）

**學完能說出**：老師在 AI 協作裡扮演導演；AI 可以加快速度、協助發想、分析、批判、整理。

| 步驟 | 內容 | 形式 |
|---|---|---|
| 1 | [老師當導演](https://bai-collab.github.io/llm_teach/animations/teacher-as-director/)：AI 五種角色與備課流程 | 動畫 123 秒 |
| 2 | [教師儀表板導覽](https://bai-collab.github.io/llm_teach/animations/teacher-dashboard/)：看懂全班作答，再請 AI 分析 | 動畫 60 秒 |
| 3 | [闖關教材製作](https://bai-collab.github.io/llm_teach/animations/quest-material/)：用 Claude Code 做出 2D＋3D 關卡 | 動畫 92 秒 |
| 4 | [用 AI 處理學校行政](https://bai-collab.github.io/llm_teach/animations/admin-ai-papercut/)：五天 72 個對話整理出的四種作法；附 [我的規則與做法（分享版）](https://bai-collab.github.io/llm_teach/animations/admin-ai-papercut/ai-admin-rules-share.docx?v=4)（[網頁版](https://bai-collab.github.io/llm_teach/animations/admin-ai-papercut/rules-share/)，可直接貼網址給 AI）：工作守則、hook、行政技能與經驗筆記、知識庫整理六件事，附請 AI 建立 AGENTS.md 的指令 | 動畫 169 秒（剪紙風）＋Word 文件 |
| 5 | [學校行政知識庫怎麼建](https://bai-collab.github.io/llm_teach/animations/school-admin-kb/)：從公文、舊資料、雲端三段整理經驗學到的六件事 | 動畫 149 秒（剪紙風） |
| 6 | [大膽用 AI，但先備份、寫交接單](https://bai-collab.github.io/llm_teach/animations/ai-backup-handoff/)：沒有退路 vs 有退路的對照，加上交接單怎麼寫 | 動畫 150 秒（剪紙風） |

**課堂提問**：你下一個單元，最想請 AI 扮演五種角色中的哪一種？為什麼？

### 單元二　為什麼要這樣管 AI（觀念）

**學完能說出**：模型怎麼一個字一個字選出回答；模型外面為什麼需要一層 Harness；為什麼同家族做的要交給不同家族審查。

| 步驟 | 內容 | 形式 |
|---|---|---|
| 1 | [電腦怎麼慢慢「懂」字？](https://bai-collab.github.io/llm_teach/animations/meaning-and-neural-nets-history/)：從關鍵字規則、開關式神經元到向量、注意力與人類回饋 | 動畫 139 秒 |
| 2 | [下一個字怎麼選出來？](https://bai-collab.github.io/llm_teach/animations/token-selection-vector/)：字是方向、整句變箭頭、溫度與 top-p | 動畫 128 秒 |
| 3 | [01 什麼是 Harness](lessons/01-what-is-a-harness.md)：上下文、工具、護欄、狀態、驗證 | 講義 |
| 4 | [為什麼要換家審查](https://bai-collab.github.io/llm_teach/animations/review-landscape/)：答案地形、局部解、盲點 | 動畫 100 秒（3D） |
| 5 | [07 AI Agent 架構 V4.1](lessons/07-ai-agent-architecture-v4-1.md)：Harness → Agent → 核心循環 → Hooks | 講義（附互動圖） |

**課堂提問**：你自己檢查自己的作業時，最容易漏掉什麼？換別人看會不同嗎？

### 單元三　本工作區怎麼做（實務）

**學完能說出**：一件任務從分類、路線圖、老師核准、派工到驗證的完整流程，以及 Skill 怎麼讓流程可重複。

| 步驟 | 內容 | 形式 |
|---|---|---|
| 1 | [本工作區的 Harness](https://bai-collab.github.io/llm_teach/animations/harness-tour/)：十段規則總覽 | 動畫 110 秒 |
| 2 | [為什麼要先寫計畫書？](https://bai-collab.github.io/llm_teach/animations/why-plan-first/)：注意力、上下文與長任務走偏 | 動畫 130 秒 |
| 3 | [新工作區怎麼運作](https://bai-collab.github.io/llm_teach/animations/eduharness-new-workspace/)：知識庫、索引檔與權重、hook、審查迴圈 | 動畫 148 秒 |
| 4 | [02 本機 Harness](lessons/02-local-harness-adaptive-loop.md)：Adaptive Loop、Route Plan、分工、驗證預算 | 講義 |
| 5 | [03 eduHarness Skill](lessons/03-eduharness-skills-workflow.md)：Skill 套件與用途 → 工作流程 | 講義 |
| 6 | [04 eduHarness_Nooa](lessons/04-eduharness-nooa-cloud-registry-v3.md)：雲端版與 Registry v3 | 講義 |

**課堂提問**：你的備課流程中，哪一步最需要「老師核准」才能往下走？

### 單元四　動手改造工具（進階・開發者）

**學完能說出**：Hook 怎麼在事件管線中插入檢查；還有哪些 LLM 專案可以拿來當案例。

| 步驟 | 內容 | 形式 |
|---|---|---|
| 1 | [05 Claude Code Mod Hook 流程](lessons/05-claude-code-mod-hook-flow.md)：prompt-optimizer 拆解 | 講義（附練習） |
| 2 | [06 延伸專案](lessons/06-related-llm-projects.md)：瀏覽器端模型、教師工作台等 | 講義 |
| 3 | [程式變成神經網路？拆解 Handwired](https://bai-collab.github.io/llm_teach/animations/handwired-explained/)：if、迴圈改寫成電路，精確與梯度的前提 | 動畫 134 秒 |
| 4 | [Harness²：改的不是模型，是外面那層](https://bai-collab.github.io/llm_teach/animations/harness2-eval/)：借設計評估與一次 A/B 小實驗 | 動畫 144 秒 |
| 5 | [Colab 模型實驗室＋Harness² 架構](https://bai-collab.github.io/llm_teach/animations/colab-harness2-arch/)：本機遙控雲端、批次索引、A100 對 Opus 評測結果 | 動畫 150 秒 |
| 6 | [三家模型怎麼一起找漏洞？](https://bai-collab.github.io/llm_teach/animations/tri-family-swarm/)：組內紅藍、組間只對相反點、並列統整交人裁決；附 [技能原文](skills/tri-family-conjecture-swarm/SKILL.md) | 動畫 136 秒 |
| 7 | [只輸出機率的 AI 怎麼做選擇題？](https://bai-collab.github.io/llm_teach/animations/typed-decision-heads/)：先看一般 LLM 架構，再看論文改了哪四處——輸入排法、上鎖加小外掛、新接讀出頭、校準 | 動畫 204 秒 |
| 8 | [不用大模型，也能幫對話貼標籤？](https://bai-collab.github.io/llm_teach/animations/autocode-training/)：三種做法——人寫線索也寫分量、人寫線索讓資料學分量、線索與分量都交給資料；以學生為單位分折、選強度與門檻的兩條同分規則、五折合併評估；播放區下方附重做規格 | 動畫 205 秒（剪紙風） |

**課堂提問**：如果要寫一個 hook 擋住你最怕 AI 犯的錯，你會擋什麼？

### 單元五　教育領域（所有老師）

**學完能說出**：臺灣中小學教師與學生 AI 素養框架的四向度三層級；師生在 AI 協作中如何守住人類能動性與知識能動性。

| 步驟 | 內容 | 形式 |
|---|---|---|
| 1 | [教師 AI 素養](https://bai-collab.github.io/llm_teach/animations/ai-literacy-teacher/)：用前畫邊界、用中只給初稿、用後看真學會 | 動畫 120 秒 |
| 2 | [學生 AI 素養](https://bai-collab.github.io/llm_teach/animations/ai-literacy-student/)：定、問、查、留，守住學習主導權 | 動畫 120 秒 |

**課堂提問**：你的課堂裡，哪一個環節最不該交給 AI？

出處：教育部《臺灣中小學教師與學生 AI 素養框架》（2026 年 3 月）；動畫中「用前／用中／用後」「定、問、查、留」的分法與例子為作者觀點，畫面上已標示。

### 三種上課路線

- **只有一堂課（50 分鐘）**：單元一的動畫 1 → 單元二全部 → 單元三的動畫 1。
- **教師研習（半天）**：單元一 → 單元二 → 單元三（講義 04 可只講 §3 Human Gate）。
- **開發者工作坊**：單元二的講義 07 §6（Hooks）→ 單元三的講義 02 → 單元四全部。

## 🎨 風格參考：SVG 動畫圖鑑 6 種畫風

做教學動畫前可以先挑一種畫風。點圖片或風格名稱，看該風格的風格指令、完整提示詞、白天夜晚縮圖與可播放的代表場景。整理自 [SVG 動畫圖鑑](https://svg-scene-atlas.pages.dev/)（程式 MIT、圖像 CC BY 4.0），完整說明見 [references/svg-scene-atlas/](references/svg-scene-atlas/README.md)。

<table>
<tr><td width="33%" valign="top"><a href="references/svg-scene-atlas/README.md#剪紙層疊"><img src="references/svg-scene-atlas/thumbs/sc-42-day.jpg" alt="剪紙層疊：SC-42 猴麵包樹大道" width="100%"></a><br><b><a href="references/svg-scene-atlas/README.md#剪紙層疊">剪紙層疊</a></b><br><sub>多層紙板剪影加柔和投影，滑鼠移動有遠近視差<br>代表場景：SC-42 猴麵包樹大道</sub></td><td width="33%" valign="top"><a href="references/svg-scene-atlas/README.md#扁平插畫"><img src="references/svg-scene-atlas/thumbs/sc-04-day.jpg" alt="扁平插畫：SC-04 海港漁村" width="100%"></a><br><b><a href="references/svg-scene-atlas/README.md#扁平插畫">扁平插畫</a></b><br><sub>無描邊平塗色塊，兩到三階明暗，色彩明亮<br>代表場景：SC-04 海港漁村</sub></td><td width="33%" valign="top"><a href="references/svg-scene-atlas/README.md#水彩感"><img src="references/svg-scene-atlas/thumbs/sc-12-day.jpg" alt="水彩感：SC-12 塞納河畔秋日" width="100%"></a><br><b><a href="references/svg-scene-atlas/README.md#水彩感">水彩感</a></b><br><sub>暈染邊緣、紙紋與透明疊色<br>代表場景：SC-12 塞納河畔秋日</sub></td></tr>
<tr><td width="33%" valign="top"><a href="references/svg-scene-atlas/README.md#線稿"><img src="references/svg-scene-atlas/thumbs/sc-01-day.jpg" alt="線稿：SC-01 台灣老街" width="100%"></a><br><b><a href="references/svg-scene-atlas/README.md#線稿">線稿</a></b><br><sub>統一粗細的墨線，大面積留白，少量點綴色<br>代表場景：SC-01 台灣老街</sub></td><td width="33%" valign="top"><a href="references/svg-scene-atlas/README.md#極簡幾何"><img src="references/svg-scene-atlas/thumbs/sc-08-day.jpg" alt="極簡幾何：SC-08 廟口夜市" width="100%"></a><br><b><a href="references/svg-scene-atlas/README.md#極簡幾何">極簡幾何</a></b><br><sub>只用圓、矩形、膠囊與三角形，以節奏取代細節<br>代表場景：SC-08 廟口夜市</sub></td><td width="33%" valign="top"><a href="references/svg-scene-atlas/README.md#3d-說明圖"><img src="references/svg-scene-atlas/thumbs/sc-37-day.jpg" alt="3D 說明圖：SC-37 吉薩金字塔群" width="100%"></a><br><b><a href="references/svg-scene-atlas/README.md#3d-說明圖">3D 說明圖</a></b><br><sub>教科書式斜投影立體圖解<br>代表場景：SC-37 吉薩金字塔群</sub></td></tr>
</table>

## 🔎 快速查找：我要講…（依主題）

| 我要講… | 看這篇 | 關鍵字 |
|---|---|---|
| LLM 怎麼選出下一個字？ | [下一個字怎麼選出來？](https://bai-collab.github.io/llm_teach/animations/token-selection-vector/)（動畫） | 字向量、比對、機率、溫度、top-p |
| 電腦理解文字的歷史：從規則到神經網路 | [電腦怎麼慢慢「懂」字？](https://bai-collab.github.io/llm_teach/animations/meaning-and-neural-nets-history/)（動畫） | 感知器、XOR、反向傳播、LSTM、word2vec、注意力、人類回饋 |
| Harness 是什麼？跟模型差在哪？ | [01 什麼是 Harness](lessons/01-what-is-a-harness.md) | context、tools、guardrails、state、verification |
| Agent 完整架構：Harness／Agent／核心循環三層 | [07 AI Agent 架構 V4.1](lessons/07-ai-agent-architecture-v4-1.md) §1–§4 | Orchestration、Planner、Think→Act→Observe |
| Skill、Tool、MCP 差在哪 | [07](lessons/07-ai-agent-architecture-v4-1.md) §5 | Skill 編排 Tool、MCP 是連接方式 |
| **Hooks 生命週期介入點（Pre-Agent / Pre-Tool / Post-Tool…）** | [07](lessons/07-ai-agent-architecture-v4-1.md) §6 | 對照 Claude Code hooks |
| Reflection 與回饋迴圈、Final Answer vs Artifact | [07](lessons/07-ai-agent-architecture-v4-1.md) §7 | Feedback Loop |
| AI 任務怎麼一步步跑（分類→規劃→核准→執行→驗證） | [02 本機 Harness](lessons/02-local-harness-adaptive-loop.md) §2 | adaptive loop、11 blocks |
| Route Plan 是什麼、每個節點要寫什麼 | [02](lessons/02-local-harness-adaptive-loop.md) §3 | objective、depends_on、fallback、verifier |
| Claude / Codex / agy 怎麼分工、怎麼派工 | [02](lessons/02-local-harness-adaptive-loop.md) §5 | 腦／手／眼、codex-rescue、advisory |
| 驗證要做多少？「誰做的不由自己審」 | [02](lessons/02-local-harness-adaptive-loop.md) §6 | Simple / Standard / Complex、verifier budget |
| 使用者權限為什麼最高 | [02](lessons/02-local-harness-adaptive-loop.md) §1、§5 | user-authority、Human Gate |
| Skill 是什麼、和 prompt 差在哪 | [03 eduHarness Skills](lessons/03-eduharness-skills-workflow.md) §1 | Registry、按需載入、package hash |
| 教育用 Skill 清單（教案、命題、遊戲…） | [03](lessons/03-eduharness-skills-workflow.md) §2 | 17 Skills |
| 一個需求怎麼變成 Skill 工作流程 | [03](lessons/03-eduharness-skills-workflow.md) §3–§5 | Skill resolution、dependency 條件、PDF→教案→題庫 |
| eduHarness 雲端版（ChatGPT / Gemini） | [04 eduHarness_Nooa](lessons/04-eduharness-nooa-cloud-registry-v3.md) | Descriptor、ENV、Notion、Dropbox |
| Official / Local 雙層 Registry | [04](lessons/04-eduharness-nooa-cloud-registry-v3.md) §4 | Registry v3、snapshot、Effective Routing View |
| 四代架構比較表 | [04](lessons/04-eduharness-nooa-cloud-registry-v3.md) §6 | 基本 → 本機 → eduHarness → Nooa |
| **Claude Code mod / plugin 怎麼寫** | [05 Claude Code Mod Hook 流程](lessons/05-claude-code-mod-hook-flow.md) | plugin.json、hooks.json、register.ts |
| **hook 事件流程（session.start / command.run / prompt.submit）** | [05](lessons/05-claude-code-mod-hook-flow.md) §3–§4 | middleware、`next(e)`、context 注入 |
| plugin 狀態保存與測試 | [05](lessons/05-claude-code-mod-hook-flow.md) §5–§6 | atom、claude-code/testing |
| 瀏覽器端小模型、離線去個資化、教師工作台 | [06 其他 LLM 專案](lessons/06-related-llm-projects.md) | WebLLM、Transformers.js、teacher_UI |
| **跟老師介紹 AI 怎麼用（教師研習開場動畫）** | [老師當導演（網頁動畫）](https://bai-collab.github.io/llm_teach/animations/teacher-as-director/)｜[原始檔](animations/teacher-as-director/index.html) | AI 五種角色、四處找資料、路網圖整理、換人檢查、錯誤筆記本 |
| **教師儀表板怎麼用（作答紀錄＋AI 分析）** | [教師儀表板導覽（網頁動畫）](https://bai-collab.github.io/llm_teach/animations/teacher-dashboard/)｜[原始檔](animations/teacher-dashboard/index.html) | 找學生、作答時間軸、最後有效成績、按送出才呼叫 AI、引用回查 |
| **老師用 Claude Code 做闖關教材（2D＋3D）** | [闖關教材製作（網頁動畫）](https://bai-collab.github.io/llm_teach/animations/quest-material/)｜[原始檔](animations/quest-material/index.html) | 下指令、先出規格再核准、2D 關卡作答、three.js 地形與淹水情境、三道驗收 |
| **老師用 AI 處理學校行政（公文、LINE、雲端整理）** | [用 AI 處理學校行政（剪紙風動畫）](https://bai-collab.github.io/llm_teach/animations/admin-ai-papercut/)｜[原始檔](animations/admin-ai-papercut/index.html) | 每小時排程查公文、有新公文才推 LINE、歷史公文當範本、初期討論習慣存記憶、Chrome 擴充與內建瀏覽器、不碰帳密 |
| **學校行政知識庫怎麼建（扁平化、索引檔、讓 AI 找得到）** | [學校行政知識庫怎麼建（剪紙風動畫）](https://bai-collab.github.io/llm_teach/animations/school-admin-kb/)｜[原始檔](animations/school-admin-kb/index.html) | 為什麼要做、最多 4 層、一個正本、命名規則、索引檔欄位、公文進件流程、只搬不刪、權限與個資 |
| **放手讓 AI 做行政，但先留退路（備份、交接單）** | [大膽用 AI，但先備份、寫交接單（剪紙風動畫）](https://bai-collab.github.io/llm_teach/animations/ai-backup-handoff/)｜[原始檔](animations/ai-backup-handoff/index.html) | 改之前先存一份、只搬不刪、先預覽再正式、做完要核對、交接單寫什麼、接手先核對、人交接也一樣 |
| **為什麼同家族做的要給不同家族審（局部解）** | [為什麼要換家審查（3D 動畫）](https://bai-collab.github.io/llm_teach/animations/review-landscape/)｜[原始檔](animations/review-landscape/index.html) | 答案地形（比喻）、最佳解與局部解、同家族盲點相近、反例跳出局部解 |
| **教師 AI 素養：四向度三層級、怎麼守住能動性** | [教師 AI 素養（2D 動畫）](https://bai-collab.github.io/llm_teach/animations/ai-literacy-teacher/)｜[原始檔](animations/ai-literacy-teacher/index.html) | 引導者／學習設計師／倫理守門人、人類能動性、知識能動性、慢 AI、過程導向評量 |
| **學生 AI 素養：主導權、螺旋三層級、定問查留** | [學生 AI 素養（2D 動畫）](https://bai-collab.github.io/llm_teach/animations/ai-literacy-student/)｜[原始檔](animations/ai-literacy-student/index.html) | 學習方向、知識判斷、價值選擇、情境工程、虛假精熟、認知掙扎 |
| **本工作區的 Harness 怎麼運作** | [本工作區的 Harness（2D 動畫）](https://bai-collab.github.io/llm_teach/animations/harness-tour/)｜[原始檔](animations/harness-tour/index.html) | 分類、翻筆記、路線圖、老師核准、派工、review-loop、錯誤紀錄、交接 |

## 🗂️ 目錄

```text
llm_teach/
├─ index.html                        # 網站首頁（課程地圖＋動畫入口）
├─ world/index.html                  # 遊戲版：AI 協作群島（四座島＋Skill 圖書館）
├─ skills/                           # 24 本教學相關 skill 原檔與索引（README.md）
├─ README.md                         # ← 你在這裡：課程地圖與主題索引
├─ animations/                       # 教學動畫（單檔 HTML，GitHub Pages 可直接播放）
│  ├─ teacher-as-director/index.html # 老師當導演：跟 AI 一起備課（123 秒・10 段，成果牆可點開作品）
│  ├─ teacher-dashboard/index.html   # 教師儀表板導覽（60 秒・6 段，假資料）
│  ├─ quest-material/index.html      # 闖關教材製作（92 秒・8 段，2D＋three.js 3D）
│  ├─ admin-ai-papercut/index.html   # 用 AI 處理學校行政（169 秒・12 段，剪紙風 2D）
│  ├─ school-admin-kb/index.html     # 學校行政知識庫怎麼建（149 秒・11 段，剪紙風 2D）
│  ├─ ai-backup-handoff/index.html   # 大膽用 AI，但先備份、寫交接單（150 秒・11 段，剪紙風 2D）
│  ├─ review-landscape/index.html    # 為什麼要換家審查（100 秒・8 段，3D 答案地形）
│  ├─ harness-tour/index.html        # 本工作區的 Harness（110 秒・10 段，2D）
│  ├─ ai-literacy-teacher/index.html # 教師 AI 素養（120 秒・9 段，2D）
│  └─ ai-literacy-student/index.html # 學生 AI 素養（120 秒・9 段，2D）
├─ lessons/                          # 講義（Markdown，GitHub 上可直接看 Mermaid 圖）
│  ├─ 01-what-is-a-harness.md
│  ├─ 02-local-harness-adaptive-loop.md
│  ├─ 03-eduharness-skills-workflow.md
│  ├─ 04-eduharness-nooa-cloud-registry-v3.md
│  ├─ 05-claude-code-mod-hook-flow.md
│  ├─ 06-related-llm-projects.md
│  └─ 07-ai-agent-architecture-v4-1.md
└─ references/                       # 原始資料快照（離線可用）
   ├─ ai_agent_architecture/         # AI Agent 完整架構 V4.1 互動 HTML
   ├─ eduHarness_Nooa/               # harness-map.html、architecture.html、流程圖 png
   ├─ claude_code_mod/               # prompt-optimizer plugin 原始碼＋marketplace.json
   └─ svg-scene-atlas/               # SVG 動畫圖鑑 6 種風格參考（風格指令、完整提示詞、7 個代表場景）
```

## 🔗 原始來源

| 來源 | 線上 | 本地快照 |
|---|---|---|
| 治理 Harness 全景圖 | [harness-map.html](https://bai-collab.github.io/eduHarness_Nooa/docs/harness-map.html) | [references/eduHarness_Nooa/harness-map.html](references/eduHarness_Nooa/harness-map.html) |
| Harness → eduHarness → Nooa 架構視覺化 | [harness-eduharness-nooa-architecture.html](https://bai-collab.github.io/eduHarness_Nooa/docs/harness-eduharness-nooa-architecture.html) | [references/eduHarness_Nooa/harness-eduharness-nooa-architecture.html](references/eduHarness_Nooa/harness-eduharness-nooa-architecture.html) |
| eduHarness_Nooa 流程圖 | [repo docs/](https://github.com/bai-collab/eduHarness_Nooa/tree/main/docs) | [references/eduHarness_Nooa/eduHarness_Nooa-flow.png](references/eduHarness_Nooa/eduHarness_Nooa-flow.png) |
| AI Agent 完整架構 V4.1 | （使用者提供） | [references/ai_agent_architecture/ai_agent_architecture_v4_1.html](references/ai_agent_architecture/ai_agent_architecture_v4_1.html) |
| claude_code_mod | [bai-collab/claude_code_mod](https://github.com/bai-collab/claude_code_mod) | [references/claude_code_mod/](references/claude_code_mod/) |
| SVG 動畫圖鑑（6 種風格） | [svg-scene-atlas.pages.dev](https://svg-scene-atlas.pages.dev/) | [references/svg-scene-atlas/README.md](references/svg-scene-atlas/README.md) |

快照版本：eduHarness_Nooa `dfd42ae`、claude_code_mod `e1ee8a0`（2026-10-11 擷取）。原 repo 更新後，以線上版本為準。

## ⚠️ 講課時注意

- 各來源的 Skill 數量不一致（17 / 27 / 40），隨版本成長；以 `skill-registry.json` 為準。
- Nooa README 仍寫 v0.2 / Registry v2，但 active Distribution 已是 v0.3 / Registry v3。
- Claude Code function hooks 是 early access API，介面可能變動。
- 原文中的模型版本名稱（如 Opus 4.8、gpt-5.6-luna）照原文引用，可能已更新。
