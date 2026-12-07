# SVG 動畫圖鑑｜6 種風格參考

這個資料夾整理自「SVG 動畫圖鑑」（SVG Scene Atlas），收錄 6 種畫風各一到兩個代表場景，供製作教學動畫時挑風格、複製「風格指令」與完整提示詞範例。

- 原站：https://svg-scene-atlas.pages.dev/
- 原 repo：https://github.com/erwin50331/svg-scene-atlas （取自 commit 9f2ae51，2026-12-05）
- 授權：程式碼為 MIT；圖像與場景設計為 CC BY 4.0。使用時請標註「場景出自『SVG 動畫圖鑑』」並附上 https://svg-scene-atlas.pages.dev/。原作者未公開姓名，一律稱「原作者」。授權全文見 LICENSE 與 LICENSE-ARTWORK.md。
- 範圍：本資料夾只收 6 種風格、7 個代表場景（scenes/ 為原檔未改，thumbs/ 為白天與夜晚縮圖）。其餘 15 種風格請看原站。

## 6 種風格總覽

- 剪紙層疊（原站 16（含紙雕 3） 件）：由遠到近多層紙板剪影，每層有柔和投影與紙纖維紋理，滑鼠移動產生視差。代表場景：SC-42 馬達加斯加猴麵包樹大道的落日、SC-29 哥本哈根的聖誕燈籠夜。
- 扁平插畫（原站 13 件）：無描邊的平塗色塊，簡化幾何造型，用兩到三階明暗表現體積，色彩明亮飽和。代表場景：SC-04 海港漁村。
- 水彩感（原站 9 件）：用 SVG 濾鏡做出暈染邊緣、紙紋與透明疊色。代表場景：SC-12 塞納河畔秋日。
- 線稿（原站 3 件）：統一粗細的墨線勾勒輪廓，大面積留白的紙色，只用少量點綴色；夜晚改成深底亮線。代表場景：SC-01 台灣老街。
- 極簡幾何（原站 3 件）：只用圓、矩形、膠囊與三角形組成，不描邊，有限色票，以重複節奏取代細節。代表場景：SC-08 廟口夜市。
- 3D 說明圖（原站 1 件）：斜投影的立體圖解：每個物件分受光面與背光面，明暗依太陽方位即時計算，加上剖面、標註與座標軸。代表場景：SC-37 埃及吉薩金字塔群。

## 剪紙層疊

### 風格指令

- 剪紙層疊（SC-42 使用這一版）：

```text
剪紙層疊：由遠到近多層紙板剪影，每層加柔和投影，滑鼠移動時各層產生視差。
```

- 紙雕立體光影（原站歸在剪紙層疊分類下，SC-29 使用這一版）：

```text
紙雕立體光影：整個畫面是由遠到近一層層彩色紙板疊成的立體紙雕，每層紙板都有投影，投影方向跟著太陽位置移動；窗戶用刀片割成鏤空的洞，夜裡由紙板後方的燈箱透出暖光；搭配丹麥紅白編織紙心等紙藝裝飾，全畫面疊一層紙纖維紋理，滑鼠移動時各層紙板產生遠近視差。
```

### 代表場景 SC-42｜馬達加斯加猴麵包樹大道的落日

- 地點：馬達加斯加・穆龍達瓦
- 使用的風格指令：剪紙層疊
- 本 repo 線上版：https://bai-collab.github.io/llm_teach/references/svg-scene-atlas/scenes/SC-42-madagascar-baobab-papercut.html
- 原站：https://svg-scene-atlas.pages.dev/（站內搜尋 SC-42）
- 本地檔案：scenes/SC-42-madagascar-baobab-papercut.html

![SC-42 白天](thumbs/sc-42-day.jpg)

![SC-42 夜晚](thumbs/sc-42-night.jpg)

#### 完整指令範例

以下是原站按「複製 Prompt」會得到的完整文字（由 SC-42 的場景資料依原站組裝邏輯重建）：

```text
請你擔任 SVG 動畫插畫師，幫我做一組可互動的寬幅場景動畫。請用繁體中文寫註解。

【場景】馬達加斯加・穆龍達瓦｜馬達加斯加猴麵包樹大道的落日
穆龍達瓦的猴麵包樹大道：紅土路兩旁排著高大筆直的猴麵包樹，瘤牛車慢慢走過，白色冕狐猴側身跳著過馬路，傍晚太陽剛好落進大道盡頭。

【畫面重點】
- 剪紙層疊：由遠到近五層紙板（地平線乾燥林、田野與村子、大道、睡蓮水塘、前景大樹），每層有投影、紙纖維紋理，滑鼠移動產生視差
- 主角：一條筆直通向遠方的紅土路，兩旁排著樹幹又直又圓、頂端一圈短枝的 Grandidier 猴麵包樹，一點透視，路上的人車依遠近縮放
- 路上：兩頭瘤牛拉的大木輪牛車、趕瘤牛群的牧童與牛背鷺、頭頂竹籃的婦女、扛鋤頭的農夫、滾鐵圈的小孩、後座載木炭袋的腳踏車、車頂堆滿行李的計程小巴（taxi-brousse）
- 路邊：賣木雕猴麵包樹的小孩、架腳架拍夕陽的遊客、薩卡拉瓦人茅草屋與舂米的婦女、田裡吃草的瘤牛；右邊睡蓮水塘倒映著樹影，旁邊是稻田
- 動物：攀在樹幹上的維氏冕狐猴、前景大樹頂上的紅額褐美狐猴、灌木上的奧氏變色龍、水塘裡的牛背鷺、蘆葦上的馬島翠鳥、黃昏的馬島狐蝠、乾季夜裡的天蛾
- 加上行人、交通工具和生活感的小物件，細節要豐富

【風格】剪紙層疊：由遠到近多層紙板剪影，每層加柔和投影，滑鼠移動時各層產生視差。

【環境動態】
- 日夜循環：太陽從左邊升起，傍晚剛好落進大道盡頭，晚霞把猴麵包樹染成剪影；夜裡茅草屋點油燈、牛車掛燈、計程小巴開大燈，滿天星斗與銀河
- 路上四條路線雙向通行，同路線保持距離不穿過、臉永遠朝前進方向；牛車與小巴揚起紅土、村子冒炊煙、婦女舂米、雲朵飄移、水面波光、前景草叢隨風擺
- 晴、多雲、雷陣雨（水面雨點漣漪、閃電）、乾季（猴麵包樹落光葉子、紅土飛揚，夜裡枝頭開出大白花、天蛾來吸蜜）四種天氣

【互動】
- 按「大道夕陽」：太陽慢慢落進大道盡頭，天空轉成橘紫晚霞，收工的牛車趕回家，牛背鷺成群飛過夕陽，遊客按快門、小孩揮手，狐蝠出巢；配約 20 秒原創 D 大調 6/8 慢歌（竹管琴 valiha 平行三度旋律、小吉他 kabosy 掃弦、搖響器）
- 按「冕狐猴跳舞」：三隻維氏冕狐猴從樹上下來，雙手張開側身跳著橫越紅土路，路上的人車在停止線前停下讓牠們過，最後爬上對面的猴麵包樹；配約 20 秒原創 A 大調 salegy 舞曲（手風琴、小吉他、拍手、大鼓），兩場表演不能同時進行
- 點猴麵包樹搖晃落葉並說一句小知識、點冕狐猴跳到別的高度、點前景大樹讓褐美狐猴跳、點變色龍吐舌頭抓蟲並變色、點牛背鷺飛一圈、點翠鳥潛水抓魚、點水塘起漣漪（夜裡蛙鳴）
- 點牛車瘤牛叫、點牧童吹口哨、點腳踏車按鈴、點小巴按喇叭、點婦女與農夫用馬達加斯加語問好、點小孩跳起來、點賣木雕的小孩舉起木雕、點遊客拍照、點舂米婦女加快舂米、點吃草的瘤牛抬頭叫；白天點天空飛過牛背鷺、夜晚出現流星、點雲下小雨、點太陽月亮切換日夜
- 按「起風」田裡捲起小旋風；滑鼠劃過水塘起漣漪、靠近草叢草會倒；音樂與音效分軌、可一鍵關閉，所有聲音點了才響

【技術規格】
- 單一自包含 HTML 檔（SVG ＋原生 JavaScript，不依賴外部函式庫）
- 寬版構圖 viewBox 1600×600，RWD 自動縮放
- 所有顏色集中在檔案開頭的 CSS 變數，白天與夜晚各一組，方便換色
- 日夜循環：可自動播放，也可手動切換
- 支援 prefers-reduced-motion
- 程式碼加上中文註解，標出「場景、角色、動畫、互動」各區塊
- 只畫原創內容，不使用任何既有角色、品牌或商標

（參考作品：SVG 動畫圖鑑 SC-42）
```

#### 技術重點

- 每層紙板用 feDropShadow 做投影，近景與小物件用不同濾鏡：

```html
<filter id="sh" x="-3%" y="-10%" width="106%" height="130%"><feDropShadow dx="0" dy="4" stdDeviation="4" flood-color="#2a1208" flood-opacity=".34"/></filter>
<filter id="shA" x="-30%" y="-30%" width="160%" height="170%"><feDropShadow dx="1.2" dy="2.5" stdDeviation="1.8" flood-color="#2a1208" flood-opacity=".38"/></filter>
```

- 紙纖維紋理用 feTurbulence 產生雜訊，再用 feColorMatrix 染成米白色，蓋在全畫面上：

```html
<filter id="paperF" x="0" y="0" width="100%" height="100%">
  <feTurbulence type="fractalNoise" baseFrequency=".9" numOctaves="2" seed="11" result="n"/>
  <feColorMatrix in="n" type="matrix" values="0 0 0 0 1  0 0 0 0 .96  0 0 0 0 .88  0 0 0 -1.6 1.05"/>
</filter>
```

- 視差：每層登記一個 depth，滑鼠位置乘上 depth 後平移該層，遠層動得少、近層動得多：

```html
function layer(id, depth, shadow = true) { /* 建立 g，內含 paper（有投影）與 live（動態物件） */ }
LAYERS.forEach(L => L.g.setAttribute('transform',
  `translate(${f1(-par.x * L.depth * 24)} ${f1(-par.y * L.depth * 6)})`));
```

- 色票全部放在 :root，三組前綴對應白天（--d-）、傍晚（--k-）、夜晚（--n-），例如天空：

```html
--d-sky-top:#5aa9dc;  --k-sky-top:#5a4f9e;  --n-sky-top:#08122c;
--d-sky-mid:#a6d6ec;  --k-sky-mid:#ef7f62;  --n-sky-mid:#122448;
--d-sky-low:#f4ebbe;  --k-sky-low:#ffb64e;  --n-sky-low:#1f3158;
```

### 代表場景 SC-29｜哥本哈根的聖誕燈籠夜

- 地點：丹麥・哥本哈根
- 使用的風格指令：紙雕立體光影
- 本 repo 線上版：https://bai-collab.github.io/llm_teach/references/svg-scene-atlas/scenes/SC-29-copenhagen-nyhavn-papercraft.html
- 原站：https://svg-scene-atlas.pages.dev/（站內搜尋 SC-29）
- 本地檔案：scenes/SC-29-copenhagen-nyhavn-papercraft.html

![SC-29 白天](thumbs/sc-29-day.jpg)

![SC-29 夜晚](thumbs/sc-29-night.jpg)

#### 完整指令範例

以下是原站按「複製 Prompt」會得到的完整文字（由 SC-29 的場景資料依原站組裝邏輯重建）：

```text
請你擔任 SVG 動畫插畫師，幫我做一組可互動的寬幅場景動畫。請用繁體中文寫註解。

【場景】丹麥・哥本哈根｜哥本哈根的聖誕燈籠夜
紙板疊成的哥本哈根新港聖誕節：彩色運河屋、掛滿燈串的老木船，和一長列點著燈籠划過運河的獨木舟。

【畫面重點】
- 新港北岸一整排黃、紅、橘、淡藍、奶油、深藍色的十七世紀運河屋，有山牆、階梯山牆、弧形山牆與老虎窗，窗裡掛著紙星燈，一樓餐廳有扇貝邊遮雨棚
- 運河內端的紀念錨（紀念二戰中殉職的丹麥水手）、遠方銅綠尖塔的城市剪影
- 掛滿松枝花環與小燈泡的聖誕市集木屋：熱紅酒（gløgg）、蘋果球（æbleskiver）、羊毛手套、蠟燭、聖誕吊飾、木工手作
- 停泊的老木帆船：桅杆、收起的帆、船尾丹麥國旗，桅頂到船首拉滿聖誕燈串；玻璃頂運河遊船
- 南岸前景：熱紅酒大攤（戴聖誕小精靈紅帽的攤主、大鍋、杯子）、蘋果球大攤（半圓凹洞鐵鍋）、路燈間的燈串、長椅上乾杯的情侶、單車架
- 戴毛線帽和圍巾的行人、推嬰兒車的家長、牽狗的人、小孩、騎單車與載著小孩的載貨單車；畫面上方垂掛松枝花環與紅白編織紙心（julehjerter）
- 加上行人、交通工具和生活感的小物件，細節要豐富

【風格】紙雕立體光影：整個畫面是由遠到近一層層彩色紙板疊成的立體紙雕，每層紙板都有投影，投影方向跟著太陽位置移動；窗戶用刀片割成鏤空的洞，夜裡由紙板後方的燈箱透出暖光；搭配丹麥紅白編織紙心等紙藝裝飾，全畫面疊一層紙纖維紋理，滑鼠移動時各層紙板產生遠近視差。

【環境動態】
- 多層紙板各有投影，投影方向跟著冬日低矮的太陽移動；全畫面疊紙纖維紋理，滑鼠移動有遠近視差
- 十二月的短白晝：約 8:40 日出、15:40 日落，太陽只在南方低空走一小段弧線；入夜後窗洞透出暖光、紙星燈亮起、水面出現燈光倒影、市集燈泡閃爍
- 運河是一條條有波浪邊的紙條緩緩漂動，國旗飄揚、紙心隨風擺動、攤位冒出蒸氣、行人與單車沿單向步道往來並互相保持距離
- 雪、晴、陰、霧、雨五種天氣：雪天屋頂與碼頭積雪、雨天行人撐傘、霧天有紙帶狀的霧

【互動】
- 按「聖露西亞燈籠獨木舟」：時間走到傍晚，桅杆燈全熄後由下往上依序點亮，北岸窗戶由左到右點亮，十六艘掛燈籠的獨木舟由左划向右，配上約 20 秒的原創冬夜小曲（Web Audio 合成鐘琴、弦樂與雪橇鈴），岸上行人停下來揮手（取材自新港每年 12 月 13 日的聖露西亞獨木舟遊行）
- 音樂與音效分兩條軌、同軌不重疊，可一鍵關閉；不會自動發出喇叭或汽笛聲
- 滑鼠移動時各層紙板產生視差，劃過運河留下漣漪
- 按鈕：桅杆聖誕燈開關、運河遊船、熱紅酒、蘋果球、編織紙心旋轉、天氣切換、日夜切換與時間滑桿
- 點運河屋開關燈、點老木船敲船鐘並讓燈串閃爍、點遊船乘客揮手、點熱紅酒攤舀酒、點蘋果球攤翻面、點市集木屋看賣什麼、點紀念錨、點行人說 God jul!、點單車響車鈴、點路燈開關、點紙心轉一圈、點雲飄快一點、點天空白天飛過海鷗、夜晚劃過流星、點太陽或月亮切換日夜

【技術規格】
- 單一自包含 HTML 檔（SVG ＋原生 JavaScript，不依賴外部函式庫）
- 寬版構圖 viewBox 1600×600，RWD 自動縮放
- 所有顏色集中在檔案開頭的 CSS 變數，白天與夜晚各一組，方便換色
- 日夜循環：可自動播放，也可手動切換
- 支援 prefers-reduced-motion
- 程式碼加上中文註解，標出「場景、角色、動畫、互動」各區塊
- 只畫原創內容，不使用任何既有角色、品牌或商標

（參考作品：SVG 動畫圖鑑 SC-29）
```

#### 技術重點

- 投影分大中小三種濾鏡，每個 feDropShadow 帶 data-k 係數；太陽移動時用 JS 依係數改寫 dx、dy，讓所有紙板的影子方向跟著太陽走：

```html
<filter id="pshL" ...>
  <feDropShadow class="psd" data-k="1.4" dx="4" dy="5" stdDeviation="3.2" style="flood-color:var(--shadow)" flood-opacity=".42"/>
</filter>
/* JS */
document.querySelectorAll('#scene .psd').forEach(d => {
  const k = +d.dataset.k; d.setAttribute('dx', f1(dx * k)); d.setAttribute('dy', f1(dy * k));
});
```

- 丹麥編織紙心（julehjerte）：紅白兩片紙條交織成棋盤格，先在 defs 內定義成可重複使用的 g，再用 use 掛到各處：

```html
<clipPath id="heartSq"><rect x="0" y="0" width="20" height="20"/></clipPath>
<g id="heartShape">
  <g transform="rotate(45) translate(-10 -10)">
    <path d="M0 0 L0 20 A10 10 0 0 1 0 0Z" style="fill:var(--heart-red)"/>
```

- 紙纖維用 pattern 包一張 300x300 的紙紋圖，鋪在全畫面最上層：

```html
<pattern id="paperPat" width="300" height="300" patternUnits="userSpaceOnUse">
  <image id="paperImg" width="300" height="300" href=""/>
</pattern>
```

- 天空漸層的三個色標都引用 CSS 變數（紙白另有 --paper-white:#fbf8f1），日夜切換只要改變數：

```html
<linearGradient id="skyGrad" x1="0" y1="0" x2="0" y2="1">
  <stop offset="0" style="stop-color:var(--sky-top)"/>
  <stop offset=".6" style="stop-color:var(--sky-mid)"/>
  <stop offset="1" style="stop-color:var(--sky-low)"/>
</linearGradient>
```

## 扁平插畫

### 風格指令

```text
扁平插畫：無描邊的平塗色塊，簡化幾何造型，用兩到三階明暗表現體積，色彩明亮飽和。
```

### 代表場景 SC-04｜海港漁村

- 地點：海港漁村
- 使用的風格指令：扁平插畫
- 本 repo 線上版：https://bai-collab.github.io/llm_teach/references/svg-scene-atlas/scenes/SC-04-harbor-village.html
- 原站：https://svg-scene-atlas.pages.dev/（站內搜尋 SC-04）
- 本地檔案：scenes/SC-04-harbor-village.html

![SC-04 白天](thumbs/sc-04-day.jpg)

![SC-04 夜晚](thumbs/sc-04-night.jpg)

#### 完整指令範例

以下是原站按「複製 Prompt」會得到的完整文字（由 SC-04 的場景資料依原站組裝邏輯重建）：

```text
請你擔任 SVG 動畫插畫師，幫我做一組可互動的寬幅場景動畫。請用繁體中文寫註解。

【場景】海港漁村｜海港漁村
小漁港的一天，漁船出港、燈塔、魚攤和偷魚的貓。

【畫面重點】
- 山坡上的漁村小屋與晾衣
- 港內漁船、防波堤與燈塔
- 魚攤、釣客、聊天的阿伯
- 海鷗、貓、路燈與行人
- 加上行人、交通工具和生活感的小物件，細節要豐富

【風格】扁平插畫：無描邊的平塗色塊，簡化幾何造型，用兩到三階明暗表現體積，色彩明亮飽和。

【環境動態】
- 海浪起伏、船隻搖晃
- 雲、旗子、晾衣、炊煙隨風飄
- 燈塔光束夜晚旋轉
- 自動循環時偶爾出現煙火、鯨魚等特效

【互動】
- 按「特效」依序施放煙火大會、鯨魚躍出、流星雨、彩虹飛魚
- 按「漁船出港」讓紅色漁船駛出港口
- 點海鷗嚇飛，過一會兒飛回來
- 點燈塔開關光束
- 點釣客收竿釣魚
- 點貓去魚攤偷魚
- 點窗戶開關燈、點海面泛起漣漪

【技術規格】
- 單一自包含 HTML 檔（SVG ＋原生 JavaScript，不依賴外部函式庫）
- 寬版構圖 viewBox 1600×600，RWD 自動縮放
- 所有顏色集中在檔案開頭的 CSS 變數，白天與夜晚各一組，方便換色
- 日夜循環：可自動播放，也可手動切換
- 支援 prefers-reduced-motion
- 程式碼加上中文註解，標出「場景、角色、動畫、互動」各區塊
- 只畫原創內容，不使用任何既有角色、品牌或商標

（參考作品：SVG 動畫圖鑑 SC-04）
```

#### 技術重點

- 色票命名規則：每個顏色一組 -day／-night，天空、遠山、海、聚落各自成組，換日夜只換後綴：

```html
--sky-top-day:#79c3e6;    --sky-top-night:#0c1838;
--sea-top-day:#62bdd5;    --sea-top-night:#173262;
--sea-bot-day:#2c84ad;    --sea-bot-night:#0a1a3a;
```

- 同一種物體用「亮面＋陰影面」兩個變數表現體積，例如雲與其陰影：

```html
--cloud-day:#ffffff;      --cloud-night:#34497a;
--cloud-sh-day:#e1eff4;   --cloud-sh-night:#26385f;
```

- 漸層只用在天空、海面與燈塔光束，物件本身維持單色平塗：

```html
<linearGradient id="skyGrad" x1="0" y1="0" x2="0" y2="1">
  <stop offset="0" style="stop-color:var(--sky-top)"/>
  <stop offset="1" style="stop-color:var(--sky-bot)"/>
</linearGradient>
```

## 水彩感

### 風格指令

```text
水彩感：用 SVG 濾鏡（feTurbulence、feDisplacementMap）做出暈染邊緣、紙紋與透明疊色。
```

### 代表場景 SC-12｜塞納河畔秋日

- 地點：法國・巴黎
- 使用的風格指令：水彩感
- 本 repo 線上版：https://bai-collab.github.io/llm_teach/references/svg-scene-atlas/scenes/SC-12-paris-seine-watercolor.html
- 原站：https://svg-scene-atlas.pages.dev/（站內搜尋 SC-12）
- 本地檔案：scenes/SC-12-paris-seine-watercolor.html

![SC-12 白天](thumbs/sc-12-day.jpg)

![SC-12 夜晚](thumbs/sc-12-night.jpg)

#### 完整指令範例

以下是原站按「複製 Prompt」會得到的完整文字（由 SC-12 的場景資料依原站組裝邏輯重建）：

```text
請你擔任 SVG 動畫插畫師，幫我做一組可互動的寬幅場景動畫。請用繁體中文寫註解。

【場景】法國・巴黎｜塞納河畔秋日
秋天的河岸，鐵塔、凱旋門、街頭畫家與遊船。

【畫面重點】
- 鐵塔（平台遊客、上下的電梯）與凱旋門
- 河岸梧桐、書報攤與咖啡座
- 街頭畫家與畫架
- 遊船、可麗餅車、塞納河畔的繫留氣球、牽紅氣球的小孩
- 加上行人、交通工具和生活感的小物件，細節要豐富

【風格】水彩感：用 SVG 濾鏡（feTurbulence、feDisplacementMap）做出暈染邊緣、紙紋與透明疊色。

【環境動態】
- 水彩暈染的天空與河面
- 落葉、旗子、煙、雲隨風飄
- 夜裡鐵塔探照燈旋轉

【互動】
- 點天空滴下一滴水彩慢慢暈開
- 點鐵塔閃燈光秀
- 點凱旋門垂掛大國旗
- 點街頭畫家多畫一筆，畫完會簽名
- 點遊船、鴿子、可麗餅車各有反應
- 點河面泛起漣漪

【技術規格】
- 單一自包含 HTML 檔（SVG ＋原生 JavaScript，不依賴外部函式庫）
- 寬版構圖 viewBox 1600×600，RWD 自動縮放
- 所有顏色集中在檔案開頭的 CSS 變數，白天與夜晚各一組，方便換色
- 日夜循環：可自動播放，也可手動切換
- 支援 prefers-reduced-motion
- 程式碼加上中文註解，標出「場景、角色、動畫、互動」各區塊
- 只畫原創內容，不使用任何既有角色、品牌或商標

（參考作品：SVG 動畫圖鑑 SC-12）
```

#### 技術重點

- 暈染邊緣：先用低頻 feTurbulence 配 feDisplacementMap 讓輪廓不規則，再用 feMorphology erode 取出邊緣一圈，染深成水彩的積水邊：

```html
<filter id="wc" ...>
  <feTurbulence type="fractalNoise" baseFrequency=".035" numOctaves="2" seed="7" result="warp"/>
  <feDisplacementMap in="SourceGraphic" in2="warp" scale="7" xChannelSelector="R" yChannelSelector="G" result="wob"/>
  <feMorphology in="wob" operator="erode" radius="1.4" result="er"/>
  <feComposite in="wob" in2="er" operator="out" result="edge"/>
```

- 顆粒感：高頻雜訊轉成透明度遮罩，讓色塊像紙紋吃色（接在上一段 wc 濾鏡之後）：

```html
<feTurbulence type="fractalNoise" baseFrequency=".7" numOctaves="2" seed="3" result="gr"/>
<feColorMatrix in="gr" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  -.55 0 0 0 1.2" result="grA"/>
<feComposite in="wob" in2="grA" operator="in" result="grain"/>
```

- 遠景另做一個 wcFar 濾鏡：頻率更低（.025）、位移更大（scale 9）並加輕微模糊，讓遠處比近處更朦朧：

```html
<filter id="wcFar" ...>
  <feTurbulence type="fractalNoise" baseFrequency=".025" numOctaves="2" seed="21" result="warp"/>
  <feDisplacementMap in="SourceGraphic" in2="warp" scale="9" .../>
  <feGaussianBlur in="wob" stdDeviation=".7" result="bl"/>
```

- 紙張留白用變數，日夜各一個：

```html
--paper-day:#f6f0e3;     --paper-night:#2b2e43;    /* 紙張留白／毛邊 */
```

## 線稿

### 風格指令

```text
線稿 line art：統一粗細的墨線勾勒輪廓，大面積留白的紙色，只用少量點綴色；夜晚改成深底亮線。
```

### 代表場景 SC-01｜台灣老街

- 地點：台灣・紅磚老街
- 使用的風格指令：線稿
- 本 repo 線上版：https://bai-collab.github.io/llm_teach/references/svg-scene-atlas/scenes/SC-01-taiwan-old-street.html
- 原站：https://svg-scene-atlas.pages.dev/（站內搜尋 SC-01）
- 本地檔案：scenes/SC-01-taiwan-old-street.html

![SC-01 白天](thumbs/sc-01-day.jpg)

![SC-01 夜晚](thumbs/sc-01-night.jpg)

#### 完整指令範例

以下是原站按「複製 Prompt」會得到的完整文字（由 SC-01 的場景資料依原站組裝邏輯重建）：

```text
請你擔任 SVG 動畫插畫師，幫我做一組可互動的寬幅場景動畫。請用繁體中文寫註解。

【場景】台灣・紅磚老街｜台灣老街
紅磚拱廊老街的日常，豆花攤、機車和電線上的麻雀。

【畫面重點】
- 紅磚亭仔腳拱廊與立面山牆
- 掛滿紅燈籠的店面、豆花攤
- 電線桿與停在電線上的麻雀
- 騎機車的人、散步的行人、貓咪
- 加上行人、交通工具和生活感的小物件，細節要豐富

【風格】線稿 line art：統一粗細的墨線勾勒輪廓，大面積留白的紙色，只用少量點綴色；夜晚改成深底亮線。

【環境動態】
- 燈籠隨風輕晃
- 雲朵飄移
- 日夜循環時店面燈光亮起

【互動】
- 點紅燈籠點亮或熄滅
- 點二樓窗戶拉開或拉上窗簾
- 點電線上的麻雀飛走
- 點機車按喇叭加速
- 點貓咪、豆花攤各有小反應
- 滑鼠移動時遠景微微視差

【技術規格】
- 單一自包含 HTML 檔（SVG ＋原生 JavaScript，不依賴外部函式庫）
- 寬版構圖 viewBox 1600×600，RWD 自動縮放
- 所有顏色集中在檔案開頭的 CSS 變數，白天與夜晚各一組，方便換色
- 日夜循環：可自動播放，也可手動切換
- 支援 prefers-reduced-motion
- 程式碼加上中文註解，標出「場景、角色、動畫、互動」各區塊
- 只畫原創內容，不使用任何既有角色、品牌或商標

（參考作品：SVG 動畫圖鑑 SC-01）
```

#### 技術重點

- 線稿共用 class：粗線 .ink（2px）畫輪廓、細線 .thin（1.2px）畫細節，端點與轉角一律圓角，筆觸才統一：

```html
#scene .ink{stroke:var(--ink);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
#scene .thin{stroke:var(--ink);fill:none;stroke-width:1.2;stroke-linecap:round;stroke-linejoin:round}
#scene .paper{fill:var(--paper)}
```

- 夜晚「深底亮線」：紙色與墨色在日夜互換，同一組 class 不用改：

```html
--day-paper:#fbf6ea;  --night-paper:#1c2342;
--day-ink:#2a2320;    --night-ink:#d6daee;
```

- 點綴色只有少數幾個，各有固定用途：

```html
--lantern:#d1452f;   /* 紅燈籠 */
--glow:#ffcf6b;      /* 窗光、燈光 */
--accent:#2f8f8b;    /* 機車、氣球 */
--neon:#ff5a7a;      /* 冰果室霓虹 */
```

- 磚牆、窗簾、理髮廳旋轉燈柱用 pattern 以線條重複，不靠色塊：

```html
<pattern id="brick" width="16" height="8" patternUnits="userSpaceOnUse">...</pattern>
<pattern id="curtain" width="5" height="5" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">...</pattern>
```

## 極簡幾何

### 風格指令

```text
極簡幾何：只用圓、矩形、膠囊與三角形組成，不描邊，有限色票，以重複節奏取代細節。
```

### 代表場景 SC-08｜廟口夜市

- 地點：台灣・夜市
- 使用的風格指令：極簡幾何
- 本 repo 線上版：https://bai-collab.github.io/llm_teach/references/svg-scene-atlas/scenes/SC-08-night-market-geometric.html
- 原站：https://svg-scene-atlas.pages.dev/（站內搜尋 SC-08）
- 本地檔案：scenes/SC-08-night-market-geometric.html

![SC-08 白天](thumbs/sc-08-day.jpg)

![SC-08 夜晚](thumbs/sc-08-night.jpg)

#### 完整指令範例

以下是原站按「複製 Prompt」會得到的完整文字（由 SC-08 的場景資料依原站組裝邏輯重建）：

```text
請你擔任 SVG 動畫插畫師，幫我做一組可互動的寬幅場景動畫。請用繁體中文寫註解。

【場景】台灣・夜市｜廟口夜市
廟口前的台灣夜市，射氣球、撈金魚、香腸和雞排，廟埕香煙不斷。

【畫面重點】
- 福安宮與廟埕天公爐
- 一整排夜市攤位與燈泡串
- 射氣球、撈金魚、烤香腸、雞排、手搖飲
- 棉花糖推車、垃圾車
- 人潮、機車、貓
- 加上行人、交通工具和生活感的小物件，細節要豐富

【風格】極簡幾何：只用圓、矩形、膠囊與三角形組成，不描邊，有限色票，以重複節奏取代細節。

【環境動態】
- 煙、雲、燈籠、燈泡串隨風飄
- 攤位燈光閃爍
- 可切換一般與週末爆滿的人潮

【互動】
- 點氣球一顆顆射破
- 點撈金魚盆起漣漪
- 點攤位：香腸冒火、雞排起鍋、奶茶搖一杯
- 點燈泡串切換派對閃爍
- 點垃圾車播放收垃圾旋律
- 點天空夜晚放煙火

【技術規格】
- 單一自包含 HTML 檔（SVG ＋原生 JavaScript，不依賴外部函式庫）
- 寬版構圖 viewBox 1600×600，RWD 自動縮放
- 所有顏色集中在檔案開頭的 CSS 變數，白天與夜晚各一組，方便換色
- 日夜循環：可自動播放，也可手動切換
- 支援 prefers-reduced-motion
- 程式碼加上中文註解，標出「場景、角色、動畫、互動」各區塊
- 只畫原創內容，不使用任何既有角色、品牌或商標

（參考作品：SVG 動畫圖鑑 SC-08）
```

#### 技術重點

- 有限色票：天空、遠景、廟宇各自一組 -day／-night 變數，頁面本身固定深色主題（color-scheme:dark）：

```html
--roof-day:#2f7d6d;      --roof-night:#113632;   /* 綠釉瓦 */
--temple-day:#c8443a;    --temple-night:#4a1c2e;
--trim-day:#f0b541;      --trim-night:#6e5428;
```

- 屋瓦與鐵捲門用最小的 pattern（寬 8～10px）重複色條取代細節：

```html
<pattern id="tilePat" width="10" height="10" patternUnits="userSpaceOnUse">
  <rect width="10" height="10" class="f-roof"/>
  <rect width="4" height="10" class="f-roof-lt"/>
</pattern>
```

- 光暈用 radialGradient 配 CSS 變數，夜市攤位的燈光都靠它：

```html
<radialGradient id="glowGrad">
  <stop offset="0" stop-color="var(--glow)" stop-opacity=".55"/>
```

## 3D 說明圖

### 風格指令

```text
3D 說明圖（教科書立體圖解）：斜投影的立體構圖——正面照實際形狀畫、深度方向往左上 30 度並打五折；每個物件分成受光面與背光面平塗，明暗依太陽方位即時計算，地上投出影子；細墨線輪廓、石塊層線、地面淡淡的立體格線；可以把主體剖開，斷面用工程圖的 45 度斜線，內部通道與房間用深色填滿；引線加編號圓圈的標註、圖例框、尺寸線與箭頭、立體座標軸（北、西、上）與比例尺；看不到的部分用虛線透視線畫。
```

### 代表場景 SC-37｜埃及吉薩金字塔群

- 地點：埃及・吉薩高原
- 使用的風格指令：3D 說明圖
- 本 repo 線上版：https://bai-collab.github.io/llm_teach/references/svg-scene-atlas/scenes/SC-37-giza-pyramids-3d-diagram.html
- 原站：https://svg-scene-atlas.pages.dev/（站內搜尋 SC-37）
- 本地檔案：scenes/SC-37-giza-pyramids-3d-diagram.html

![SC-37 白天](thumbs/sc-37-day.jpg)

![SC-37 夜晚](thumbs/sc-37-night.jpg)

#### 完整指令範例

以下是原站按「複製 Prompt」會得到的完整文字（由 SC-37 的場景資料依原站組裝邏輯重建）：

```text
請你擔任 SVG 動畫插畫師，幫我做一組可互動的寬幅場景動畫。請用繁體中文寫註解。

【場景】埃及・吉薩高原｜埃及吉薩金字塔群
從東邊看吉薩三座金字塔和人面獅身像的立體說明圖：點大金字塔就剖開看墓室，晚上有燈光雷射聲光秀。

【畫面重點】
- 3D 說明圖：斜投影立體構圖，受光面與背光面依太陽方位即時變化、地上有影子，石塊層線、地面立體格線，編號引線、圖例、立體座標軸（北、西、上）與比例尺
- 主角：由左到右孟卡拉（下段紅色花崗岩外殼）、卡夫拉（頂端留著白色外殼石）、古夫大金字塔，旁邊各有三座王后金字塔
- 大金字塔剖面：原始入口、盜洞（今遊客入口）、下降通道、地下室、上升通道、王后室、大走廊、國王室與石棺、五層減壓室、通風井、2017 年發現的大空洞、2023 年證實的北面走廊，剖面用工程圖斜線，地底岩盤也切開
- 人面獅身像（面朝東方、頭巾條紋、斷鼻、兩爪間的石碑）與花崗岩河谷神廟、通往卡夫拉的參道
- 駱駝商隊與駱駝夫、騎馬的人、舉旗導遊團、擺出捏塔尖姿勢拍照的遊客、紀念品小販、躲陰涼的狗、黑鳶、全景觀景台、聲光秀觀眾席、電動接駁車與高爾夫球車、遠方開羅市區與宣禮塔
- 加上行人、交通工具和生活感的小物件，細節要豐富

【風格】3D 說明圖（教科書立體圖解）：斜投影的立體構圖——正面照實際形狀畫、深度方向往左上 30 度並打五折；每個物件分成受光面與背光面平塗，明暗依太陽方位即時計算，地上投出影子；細墨線輪廓、石塊層線、地面淡淡的立體格線；可以把主體剖開，斷面用工程圖的 45 度斜線，內部通道與房間用深色填滿；引線加編號圓圈的標註、圖例框、尺寸線與箭頭、立體座標軸（北、西、上）與比例尺；看不到的部分用虛線透視線畫。

【環境動態】
- 日夜循環：約 6:15 日出、17:00 夕陽落在沙漠地平線，太陽方位改變時塔面明暗與影子跟著轉；夜裡金字塔與人面獅身像被暖色投射燈照亮、開羅市區亮燈
- 駱駝商隊往左走向觀景台、騎馬的人往右，同方向保持距離；接駁車車頭朝前、跟車保持車距；晚上駱駝與馬收工
- 雲朵飄移、黑鳶盤旋、星星閃爍
- 晴、多雲、沙塵暴（飛沙與風聲）、霧霾四種天氣

【互動】
- 按「聲光秀」：觀眾就座，投射燈依序把三座金字塔打成紫、青、藍色，雷射從觀眾席扇形掃出，金色光帶沿大金字塔一層層往上爬，墓室通道的線條投影在塔面上，最後全部轉金、雷射匯聚塔頂；配約 20 秒原創 D 希賈茲音階配樂（奈伊笛、烏德琴、卡農琴、達布卡鼓）
- 按「建造過程」：虛線畫出完成後的輪廓，石塊一層層疊高、工人沿斜坡（推測方法之一）拖木橇運石塊，年份從第 1 年數到第 20 年，最後從塔頂往下包上白色外殼；配約 20 秒原創 C 納哈萬德音階配樂（框鼓、鑿子聲、拉巴巴琴）
- 點大金字塔剖開／合上，剖開時有探險小人從盜洞爬到國王室，點每個房間或通道看說明並有回音；點卡夫拉、孟卡拉、人面獅身像出現尺寸線與說明，點王后金字塔、河谷神廟看說明
- 點駱駝跪坐、點騎馬的人馬抬腳嘶鳴、點接駁車報站、點高爾夫球車按鈴、點導遊講解、點小販叫賣、點拍照遊客閃光、點狗醒來搖尾巴、點觀眾席鼓掌、點黑鳶飛遠、點觀景台合照、點沙地揚沙；白天點天空飛過鳥群、夜晚出現流星
- 滑鼠滑過任何物件就拉出引線說明框；可開關標註；音樂與音效分軌、可一鍵關閉，所有聲音點了才響，兩個表演不能同時進行

【技術規格】
- 單一自包含 HTML 檔（SVG ＋原生 JavaScript，不依賴外部函式庫）
- 寬版構圖 viewBox 1600×600，RWD 自動縮放
- 所有顏色集中在檔案開頭的 CSS 變數，白天與夜晚各一組，方便換色
- 日夜循環：可自動播放，也可手動切換
- 支援 prefers-reduced-motion
- 程式碼加上中文註解，標出「場景、角色、動畫、互動」各區塊
- 只畫原創內容，不使用任何既有角色、品牌或商標

（參考作品：SVG 動畫圖鑑 SC-37）
```

#### 技術重點

- 斜投影：深度方向 w 往左上偏移，水平量 0.433、垂直量 0.25（約 30 度並打五折），一個函式把 (橫, 深, 高) 轉成畫面座標：

```html
const DX = .433, DY = .25;
const PP = (o, n, w, z) => [o.cx + (n - w * DX) * o.s, o.gy - (w * DY + z) * o.s];
```

- 明暗即時計算：依面的法向量與太陽方向求受光量，拉開對比後在「受光色」與「背光色」之間混色：

```html
function shadeOf(face) {
  let d;
  if (face === 'e') d = .786 * SUN.e + .619 * SUN.u;
  else if (face === 's') d = -.786 * SUN.n + .619 * SUN.u;
  ...
  const b = Math.pow(clamp((d - .25) / .75, 0, 1), 2);
  return clamp(.15 + .85 * (b * SUN.k + (1 - SUN.k) * .45), 0, 1);
}
```

- 剖面斜線與岩盤紋用 pattern 加 patternTransform 旋轉 45 度，斷面才有工程圖的味道：

```html
<pattern id="hatch" width="7" height="7" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
  <rect width="7" height="7" style="fill:var(--cut)"/>
  <line x1="0" y1="0" x2="0" y2="7" style="stroke:var(--hatch)" stroke-width="1.1"/>
</pattern>
```

- 色票把石灰岩分成受光面與背光面兩色，日（--d-）傍晚（--k-）夜（--n-）各一組：

```html
--d-lime-lit:#f1d9a4; --k-lime-lit:#f6b87a; --n-lime-lit:#5a5468;   /* 石灰岩受光面 */
--d-lime-sh:#9c7646;  --k-lime-sh:#8e5e4e;  --n-lime-sh:#2c2a3e;    /* 石灰岩背光面 */
```

## 怎麼用在教學動畫

先挑風格，再把該風格的「風格指令」貼進你的提示詞，場景、環境動態、互動依主題自行替換；技術規格那段（單一 HTML、viewBox 1600×600、CSS 變數分日夜、支援 prefers-reduced-motion）可以原樣沿用。本 repo 的 animations/admin-ai-papercut 就採用剪紙層疊風格。若要看同風格的完整實作，直接開 scenes/ 底下對應的 HTML 檔，讀 <defs> 與 :root 即可。
