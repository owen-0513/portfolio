<template>
<header><div class="wrap row"><a class="brand" href="#top"><b>OT</b> Owen Tseng</a><nav><a href="#work">作品</a><a href="#experience">經歷</a><a href="#cases">案例</a><a href="#ai-lab">AI</a><a href="#skills">技術</a><a href="#contact">聯絡</a><a href="https://github.com/owen-0513" target="_blank" rel="noopener">GitHub ↗</a></nav></div></header>
<main class="wrap" id="top">
<section class="intro"><div class="identity"><img class="portrait" src="/owen.png" width="150" height="150" alt="曾證蒼 Owen Tseng"><div><small>AI APPLICATION &amp; INTEGRATION ENGINEER</small><h1>Owen Tseng<span>.</span></h1><p class="cn">曾證蒼</p></div></div><div><h2>AI 應用與系統整合工程師</h2><p>我用 Python 和 Java 開發過 AI 問答與客服系統，也參與企業系統遷移和部署。從半導體測試到後端開發，我現在關注如何把語音辨識與語言模型整合進企業流程。</p><div class="links"><a class="action" href="#work">精選作品 ↓</a><a href="#ai-lab">AI 技術案例</a><a href="#contact">洽談職缺 ↗</a></div></div></section>
<section id="work"><div class="row filter"><h2>精選作品</h2><div class="filters"><button v-for="c in groups" :key="c" :aria-pressed="group===c" @click="group=c">{{ c }}</button></div></div>
<p class="project-intro">{{group}} · {{visible.length}} 件作品 · <a href="#ai-lab">查看本機架構與剪輯示範 ↓</a></p>
<div class="grid"><article v-for="p in visible" :key="p.name">
<div v-if="p.demo" class="sample" :style="{background:p.tone}">
  <div class="sample-label">{{p.label}} <span>流程示意</span></div>
  <div class="sample-output" aria-live="polite">{{p.demo[selected[p.label] || 0][1]}}</div>
  <div class="sample-tabs"><button v-for="(step,i) in p.demo" :key="step[0]" :aria-pressed="(selected[p.label] || 0)===i" @click="selected[p.label]=i">{{step[0]}}</button></div>
</div>
<a v-else class="stage" :style="{background:p.color}" :href="p.url" target="_blank" rel="noopener" :aria-label="'開啟 '+p.name"><div class="window"><div class="chrome"><i>● ● ●</i>{{ p.url.split('/')[2] }}<b>↗</b></div>
<div v-if="p.frame" class="viewport" v-fit><iframe :src="p.url" :title="p.name+' 網站預覽'" loading="lazy" tabindex="-1" sandbox="allow-scripts allow-same-origin" referrerpolicy="no-referrer" :style="{width:p.frame+'px',height:p.frame*0.54+'px','--width':p.frame}"></iframe></div>
<div v-else class="diagram"><small>{{p.kicker}}</small><div v-for="(step,i) in p.steps" :key="step"><span>0{{i+1}}</span>{{step}}</div></div></div></a>
<div class="body"><small>{{ p.category }} / {{p.stack}}</small><h3>{{p.name}}</h3><p>{{p.desc}}</p><details><summary>功能與技術細節</summary><p>{{p.technical}}</p></details><p v-if="p.note" class="note">{{p.note}}</p><div v-if="p.url" class="links"><a class="action" :href="p.url" target="_blank" rel="noopener">{{p.cta}} ↗</a><a v-for="link in p.code" :key="link[0]" :href="'https://github.com/owen-0513/'+link[1]" target="_blank" rel="noopener">{{link[0]}} ↗</a></div></div></article></div>
<div v-if="group==='全部'||group==='實用工具'" class="utilities"><h3>日常自動化工具</h3><div class="utility-list">
<div><b>Excel 多檔比對</b><p>以 pandas 合併多份附表，與主表比對後匯出 Excel 報告。</p></div>
<div><b>Word 批次標記</b><p>用 JSZip 讀取 DOCX，修改文件 XML，一次標記多個關鍵字。</p></div>
<div><b>Discord 排程提醒</b><p>依時區、星期與時段判斷是否需要發送提醒。</p></div>
<div><b>片頭自動略過</b><p>利用瀏覽器擴充功能偵測 Netflix 播放器的略過按鈕。</p></div>
<div><b>語音開啟網頁</b><p>將語音辨識結果轉成開啟指定網站的指令。</p></div>
</div></div>
</section>
<section class="lab" id="ai-lab">
  <small>2026 — PRESENT / PERSONAL PROJECTS</small>
  <h2>AI 應用實作</h2>
  <p>我用 AI 輔助開發個人專案，探索語音和語言模型如何接進桌面工具。下方以虛構指令和字幕說明設計，互動範例只在瀏覽器內運作。</p>
  <div class="lab-pair">
    <div class="lab-panel">
      <small>01 / LOCAL ASSISTANT</small><h3>墨工｜讓使用者決定是否執行</h3>
      <p>同一句「開啟瀏覽器」，使用者可能想知道操作步驟，也可能希望助理代為執行。介面將兩種需求分開。</p>
      <div class="route" aria-label="墨工概念架構圖">
        <div class="fork"><b>文字輸入</b><b>語音轉文字</b></div>
        <span>↓</span><b>桌面介面 · 選擇模式</b><span>↓</span><b>本機語言模型</b><span>↓</span>
        <div class="fork"><b>只問答<br><em>顯示操作建議</em></b><b>執行任務<br><em>呼叫本機工具</em></b></div>
      </div>
      <p class="caption">概念架構圖 · 僅限本機使用，未提供線上試用。</p>
    </div>
    <div class="lab-panel">
      <small>02 / CLIPFORGE</small><h3>剪接後，字幕怎麼對齊？</h3>
      <p>刪掉片段後，原始字幕的時間碼就會錯位。ClipForge 用 faster-whisper 轉錄原片，依文字規則挑選片段，再用 FFmpeg 剪接。第二次轉錄以剪好的影片為準，重新產生 SRT 字幕。</p>
      <div class="cut-head"><b>片段篩選示意</b><button :aria-pressed="trimmed" @click="trimmed=!trimmed">{{trimmed?'還原逐字稿':'套用篩選規則'}}</button></div>
      <ol class="cuts" aria-live="polite"><li v-for="(line,i) in transcript" :key="i" :class="{omit:trimmed && (line[2]!=='保留')}"><time>{{line[0]}}</time><span>{{line[1]}}</span><b>{{trimmed?line[2]:'原片'}}</b></li></ol>
      <p class="caption">{{trimmed?'保留 2 段，略過短句及相鄰重複句。':'按下篩選，看看哪些原片段會留下。'}}</p>
    </div>
  </div>
</section>
<section class="career" id="experience">
<div><small>EXPERIENCE</small><h2>企業工作經歷</h2><p>我從 SSD、NAND Flash 與 eMMC 測試起步，透過訊號分析追蹤缺陷。轉入軟體開發後，工作範圍從 Java API 延伸到企業系統遷移與 AI 服務整合。</p></div>
<div class="timeline">
<article v-for="job in jobs" :key="job[0]"><small>{{job[0]}}</small><h3>{{job[1]}}</h3><b>{{job[2]}}</b><p>{{job[3]}}</p></article>
</div></section>
<section class="cases" id="cases"><small>ENGINEERING CASES</small><h2>企業技術案例</h2>
<div class="casegrid"><div><small>01 / JAVA MODERNIZATION</small><h3>從 JBoss 遷移到 Spring Boot</h3><p>舊系統透過應用伺服器管理資料來源和元件。遷移時，我協助梳理 EJB、JNDI 與 XML 的相依關係，把元件設定改寫為 Spring 註解，並以 Spring Data JPA 和 YAML 管理持久層與資料來源。</p><p>升級過程中，我也處理了 javax 套件與 JDK 版本相容性問題，參與 Azure DevOps Pipeline 與 SonarQube 的整合。</p></div>
<div><small>02 / TEAM DEVELOPMENT</small><h3>讓 PLM 開發團隊共用版本庫</h3><p>在產品生命週期管理系統專案中，我用 Java 開發後端模組，以 JSP 和 Vue.js 維護操作介面，並參與程式碼審查與單元測試。</p><p>為了讓團隊能追蹤程式異動，我架設 GitLab，協助同事透過 Git 與 SourceTree 管理版本。</p></div></div></section>
<section class="automation" id="automation"><small>AI &amp; AUTOMATION</small><h2>早期實作｜語音與流程自動化</h2><div class="casegrid"><div><h3>本地語音助理</h3><p>這是我過去用 Java 與 Python 開發的個人專案。使用者能以語音查詢資訊或啟動腳本。我用 Whisper 將語音轉為文字，以 n8n 觸發任務，再用 Edge TTS 播報回應。</p><p>我也曾整合 Claude Desktop 與 MCP，探索如何讓模型呼叫外部工具。</p><p class="archive">過往實作紀錄 · 目前無線上展示</p></div><div class="flow"><small>語音任務範例</small><ol><li>說出要執行的任務 <b>Whisper</b></li><li>觸發對應的工作流程 <b>n8n</b></li><li>查詢資訊或執行腳本 <b>Java / Python</b></li><li>將結果轉成語音 <b>Edge TTS</b></li></ol></div></div></section><section id="skills"><small>TECHNICAL SKILLS</small><h2>技術專長</h2><div class="skills"><div><b>企業開發經驗</b><p>AI 問答與客服系統、PLM<br>Java · Spring Boot · Python · Vue.js<br>SQL Server · MySQL</p></div><div><b>AI 個人專案</b><p>本機語言模型 · OpenAI API<br>faster-whisper · FFmpeg<br>Stable Diffusion · Flask</p></div><div><b>工具探索與原型</b><p>Claude Desktop · MCP<br>n8n · Edge TTS</p></div></div><p><b>版本管理與部署</b> · GitLab · Azure DevOps · SonarQube · 阿里雲 · Netlify</p><a class="badge" href="https://www.credly.com/badges/3a4556e6-97b3-4eff-89bd-bd4aec967c4d/public_url" target="_blank" rel="noopener">Google Cloud 技能徽章 ｜ Prompt Design in Vertex AI ↗</a></section>
<footer class="row" id="contact"><div><small>CONTACT</small><h2>聯絡我</h2><p>歡迎洽談 Java 後端、全端開發與 AI 應用整合職缺。</p><a style="font-size:16px" href="https://github.com/owen-0513" target="_blank" rel="noopener">GitHub ↗</a></div><a href="mailto:as05130502@gmail.com">as05130502@gmail.com ↗</a></footer></main>
</template>
<script>
const projects=[
{
  "name": "墨工｜本機 AI 助理",
  "note": "僅限本機使用，未提供線上試用。",
  "stack": "Python · Local LLM",
  "desc": "把語音和文字指令放進同一個桌面介面，讓使用者決定只聽建議，或交給助理執行任務。",
  "technical": "語音模式由使用者啟動與停止收音。辨識後的文字交給本機模型處理，問答模式則可先確認做法。",
  "label": "LOCAL AGENT",
  "tone": "#113c45",
  "demo": [
    [
      "語音輸入",
      "請幫我開啟瀏覽器"
    ],
    [
      "辨識意圖",
      "動作 → 開啟網頁"
    ],
    [
      "執行任務",
      "呼叫瀏覽器，開啟指定頁面"
    ]
  ],
  "category": "AI 應用"
},
{
  "name": "ClipForge｜影片自動剪輯",
  "stack": "Python · faster-whisper · FFmpeg",
  "desc": "從長影片取出人聲，依逐字稿時間碼剪出片段，同時產生字幕檔。",
  "technical": "先將音訊轉成 16 kHz 單聲道，再排除空白、重複與過短的字幕段落。FFmpeg 負責剪接與字幕壓製。",
  "label": "CLIPFORGE",
  "tone": "#352755",
  "demo": [
    [
      "語音轉文字",
      "00:12 – 00:16　今天來試試自動剪輯。"
    ],
    [
      "篩選片段",
      "保留 4 秒語句，略過相鄰的重複句。"
    ],
    [
      "輸出",
      "highlight.mp4 ＋ captions.srt"
    ]
  ],
  "category": "AI 應用"
},
{
  "name": "AI 影集製作系統",
  "stack": "Python · TTS · SRT",
  "desc": "把劇情、畫面、旁白與字幕拆成可重複執行的步驟，批次製作分集短片。",
  "technical": "將故事拆成場景，分別產生圖像和語音，再依時間軸組合字幕與畫面。輸出包含影片和獨立字幕。",
  "label": "SERIES FACTORY",
  "tone": "#183560",
  "demo": [
    [
      "分鏡",
      "鏡頭 01　清晨，列車進站。"
    ],
    [
      "配音與字幕",
      "00:00 – 00:03　第一班車來了。"
    ],
    [
      "合成",
      "第 01 集　MP4 ＋ SRT"
    ]
  ],
  "category": "AI 應用"
},
{
  "name": "暮光畫室｜本機圖像生成",
  "stack": "Python · Stable Diffusion",
  "desc": "在瀏覽器輸入畫面描述、尺寸與種子值，透過本機模型生成圖片並下載 PNG。",
  "technical": "網頁將提示詞和構圖參數送到 Python 服務，後端驗證輸入並呼叫本機繪圖模組，回傳圖像供預覽。",
  "label": "IMAGE STUDIO",
  "tone": "#49345b",
  "demo": [
    [
      "提示詞",
      "A watercolor lighthouse at sunset"
    ],
    [
      "畫面設定",
      "直式 512 × 768　種子值 21"
    ],
    [
      "輸出",
      "預覽結果並下載 PNG"
    ]
  ],
  "category": "AI 應用"
},
{
  "name": "麻糬與糖糖｜雙貓動畫",
  "stack": "Python · Rendering",
  "desc": "以兩隻貓為主角，把場景繪製、角色動作和聲音混合拆成獨立模組。",
  "technical": "分開管理角色、故事和場景，讓同一組角色能重複出現在不同短片。逐格繪製後再合成影音。",
  "label": "ANIMATION STUDIO",
  "url": "https://www.youtube.com/@%E9%BA%BB%E7%B3%AC%E8%88%87%E7%B3%96%E7%B3%96",
  "cta": "前往 YouTube 頻道",
  "tone": "#663c39",
  "demo": [
    [
      "故事",
      "麻糬發現窗邊有一顆星星。"
    ],
    [
      "場景",
      "夜空背景、窗台、雙貓角色"
    ],
    [
      "合成",
      "逐格渲染畫面並混合音軌"
    ]
  ],
  "category": "影音創作"
},
{
  "name": "即時繁中翻譯器",
  "stack": "JavaScript · Chrome MV3",
  "desc": "在原本的閱讀頁面直接查詢選取文字，也能切換全頁雙語閱讀。",
  "technical": "Chrome 內容腳本監聽選字操作，向翻譯服務取得繁中結果，再以浮動提示或段落對照呈現。",
  "label": "BILINGUAL READER",
  "tone": "#21483e",
  "demo": [
    [
      "選取文字",
      "The train arrives at noon."
    ],
    [
      "翻譯提示",
      "列車將於中午抵達。"
    ],
    [
      "雙語閱讀",
      "The train arrives at noon. ／ 列車將於中午抵達。"
    ]
  ],
  "category": "實用工具"
},
{category:'AI 應用',stack:'Vue.js · Flask · OpenAI API',name:'DocGen｜AI 問答與文件匯出',url:'https://docgensite.netlify.app/',color:'#dbd7f6',kicker:'DOCGEN / 問答流程',steps:['Vue 表單接收問題','Flask 串接 OpenAI API','python-docx 匯出 Word 文件'],desc:'讓使用者在同一頁提問、閱讀回答，並把問答內容整理成可編輯的 Word 文件。',technical:'前端透過 Axios 呼叫 /askQuestion。後端分開處理回答生成與既有回答的文件匯出，下載時可沿用原回答。',note:'目前提供介面展示，AI 回答與下載受 API 額度限制。',cta:'查看介面',code:[['前端','DocGen/tree/main/frontend'],['後端','DocGen/blob/main/backend/AiTest.py']]},
{category:'AI 應用',stack:'Vue.js · Python · scikit-learn',name:'BitcoinAnalysis｜行情分析',url:'https://owentsengportfolio.netlify.app/bitcoin',color:'#cedffc',frame:900,desc:'在比特幣和以太幣之間切換，查看市場資料、模型估計值與資料時間。',technical:'Python 整理歷史價格與技術指標，分別訓練兩個隨機森林迴歸模型。Vue 將行情與模型請求分開處理，提供逾時重試與快取提示。',note:'模型實驗展示，資料可能來自歷史快取。',cta:'開啟分析頁',code:[['前端','BitcoinAnalysis/tree/main/frontend'],['後端','BitcoinAnalysis/tree/main/backend']]},
{category:'商業接案',stack:'Freelance Project',name:'宏家科技｜雙語企業官網',url:'https://aiseetech.netlify.app/',color:'#c9e0ec',frame:1140,desc:'為電子零組件供應商宏家科技開發中英文官網，讓採購人員能依產品類別查找零件資訊，並直接聯繫業務團隊。',technical:'將公司介紹、採購服務、產品線與聯絡資訊整合在單頁網站。訪客可用導覽列跳至指定區段，點選 EN 切換英文版，查看零件供應與 BOM 表優化服務。',note:'Aisee Technology · 客戶委託開發',cta:'瀏覽企業官網'},
{category:'全端開發',stack:'Java · Spring Boot · JPA',name:'BlogDemo｜內容管理系統',url:'https://github.com/owen-0513/BlogDemo/tree/main/src/main/java/com/owenblog',color:'#cfe5df',kicker:'SPRING BOOT / 後端分層',steps:['Controller 處理前台與後台請求','Service 管理文章、標籤與留言','Repository 存取資料庫'],desc:'作者能在後台管理文章、分類與標籤，讀者可依主題瀏覽文章並留言。',technical:'前台與管理端採用不同的控制器。文章、留言、使用者和分類各有獨立服務，資料存取由 Spring Data JPA 負責。',note:'提供程式碼導覽，無公開管理帳號。',cta:'查看架構',code:[['控制器','BlogDemo/tree/main/src/main/java/com/owenblog/web/admin'],['服務層','BlogDemo/tree/main/src/main/java/com/owenblog/service']]},
{category:'互動前端',stack:'Vue.js · Vite · Electron',name:'K 線回放與模擬交易',url:'https://klinepracticesimulation.netlify.app/',color:'#cbd7e7',kicker:'K-LINE / 互動流程',steps:['選擇幣種與時間週期','設定起點，逐根回放 K 線','繪製趨勢線，模擬部位與停損'],desc:'讓使用者在看不到後續行情的情況下逐步回放歷史走勢，練習圖表判讀。',technical:'支援播放、暫停、單步前進與重設，並提供趨勢線、矩形與斐波那契回撤等圖表標註工具。',note:'行情取自 Binance，若連線受限，圖表可能無法載入。',cta:'開啟工具',code:[['互動程式碼','K-line-practice-simulation/blob/main/fronend/src/App.vue']]},
{category:'網頁遊戲',stack:'Web · 本機存檔',name:'暖日喵巷｜合合小屋',url:'https://catsgame.owengameplay.workers.dev/',color:'#f4d8b6',frame:1100,desc:'合成家具、佈置小屋，陪貓咪長大。從工坊左上角的兩個粉紅坐墊開始，合成第一張小圓凳。',technical:'以 AI 輔助開發。點選與拖曳都能完成合成，支援家具重新擺位、委託交付、最近 30 步復原與存檔備份。',note:'進度保存在目前的瀏覽器。',cta:'立即遊玩'},
{category:'網頁遊戲',stack:'Web · 水上計時賽',name:'潮線競速｜BREAKWATER',url:'https://breakwater.owengameplay.workers.dev/',color:'#a4dcec',kicker:'BREAKWATER / 三條航線',steps:['蔚藍港灣','赤岩燈塔','翡翠飛瀑'],desc:'選一條海岸航線，駕艇穿越旗門、飛越跳台，和上一次留下的殘影競速。',technical:'可切換艇色並以 360° 視角賞艇。各航線顯示距離、旗門數、金牌目標和個人最佳紀錄。',note:'自動加速，A / D 轉向，S 煞車，空白鍵衝刺。',cta:'立即遊玩'},
{category:'網頁遊戲',stack:'Web · 3D 武俠',name:'月影江湖｜桃花渡',url:'https://3dgame.owengameplay.workers.dev/',color:'#ecd0da',kicker:'月影江湖 / 桃花渡',steps:['載入桃花渡場景','拖曳滑鼠旋轉視角','按 Enter 進入江湖'],desc:'從桃花渡啟程。在桃林與燈籠環繞的 3D 場景中，從不同角度查看服裝與武器。',technical:'遊戲開場整合 3D 場景、鏡頭旋轉與鍵盤操作。開啟遊戲後可從進度條查看場景載入狀態。',note:'建議使用電腦開啟，首次載入 3D 場景需稍候。',cta:'立即遊玩'},
{category:'網頁遊戲',stack:'Web · 訪客模式',name:'暮松堡｜英雄召喚戰記',url:'https://td.owengameplay.workers.dev/',color:'#c6ddd6',frame:960,desc:'選擇訪客試玩，建立角色後展開塔防冒險。每個本機帳號提供四個角色欄位。',technical:'以 AI 輔助開發。角色選擇介面整合本機進度與備份功能，玩家可以匯出及匯入存檔。',note:'免註冊即可試玩，進度只保存在本機。',cta:'立即遊玩'}
];
export default {name:'OwenPortfolio',directives:{fit:{mounted(el){el.observer=new ResizeObserver(()=>{const f=el.querySelector("iframe");if(f) f.style.transform="scale("+el.clientWidth/parseFloat(f.style.width)+")"});el.observer.observe(el)},unmounted(el){el.observer.disconnect()}}},data(){return {jobs:[["2025.03 — 2025.12","緯創軟體","軟體工程師","參與 JBoss 系統遷移、Spring Boot 版本升級與 CI/CD 流程整合。"],["2024.12 — 2025.03","台灣自游邦信息科技","全端工程師","維護 Spring Boot、JSP 與 Vue.js 應用，以 Python 和 Java 開發 AI 問答及客服系統，並參與阿里雲部署。"],["2023.07 — 2024.11","敦陽科技","高級軟體工程師","開發 PLM 系統前後端功能，架設 GitLab 並推動團隊導入版本控制。"],["2023.01 — 2023.06","索爾斯科技","Java 後端軟體工程師","開發 Java 後端功能與 API，處理系統錯誤及資料庫相關問題。"],["2022.04 — 2022.11","蟲洞科技","軟體工程師","參與系統建置與維護，使用 Java、Tomcat 和 SQL Server。"]],trimmed:false,selected:{},group:'AI 應用',groups:['AI 應用','全部','影音創作','實用工具','商業接案','全端開發','互動前端','網頁遊戲']}},computed:{transcript(){
const phrases=['今天來試試自動剪輯','好','好','先將影片轉成文字']
return phrases.map((s,i)=>['00:0'+[0,3,4,5][i],s,s===phrases[i-1]?'重複':s.length<4?'過短':'保留'])
},visible(){return projects.filter(p=>this.group==='全部'||p.category===this.group).sort((a,b)=>{
const priority=['墨工','DocGen','ClipForge','暮光畫室','AI 影集','麻糬與糖糖']
const rank=p=>{const pos=priority.findIndex(prefix=>p.name.startsWith(prefix));return pos<0?priority.length:pos}
return rank(a)-rank(b)
})}}}
</script>
<style>
*{box-sizing:border-box}body{margin:0;background:#f8f9f6;color:#142138;font:16px/1.7 Arial,'Microsoft JhengHei',sans-serif;--blue:#194ccb;--rule:#d7dfe7}a,button{color:inherit;text-decoration:none;cursor:pointer}a:hover,summary:hover{color:var(--blue);text-decoration:underline}button{font:inherit}a:focus-visible,button:focus-visible,summary:focus-visible{outline:3px solid #de8623;outline-offset:3px}.wrap{width:min(1170px,91%);margin:auto}.row,nav,.filters,.links,.brand,.chrome{display:flex;align-items:center;gap:20px}.row,.chrome{justify-content:space-between}.row,.filters,.links{flex-wrap:wrap}header{border-bottom:1px solid var(--rule)}header .row{min-height:72px;font-weight:600;font-size:14px}.brand{font-size:18px;gap:10px;letter-spacing:-.5px}.brand b{display:grid;place-items:center;color:white;background:var(--blue);width:36px;height:36px;border-radius:50%;font:bold 16px monospace}
.intro{display:grid;grid-template-columns:1.22fr 1fr;align-items:center;padding:48px 0 54px;gap:6%}small{font:600 12px/1.6 Consolas,monospace;color:var(--blue);letter-spacing:.7px}h1,h2,h3,p{margin:0}h1{font-size:clamp(50px,6.8vw,88px);line-height:1.15;letter-spacing:-.065em}h1 span,footer a{color:var(--blue)}h2{font-size:29px;line-height:1.45;letter-spacing:-.04em}p{color:#4b5b71;margin-top:10px}h3{font-size:24px;margin-top:8px;line-height:1.45}.filter{margin-bottom:20px}.filters{gap:8px}.filters button{background:transparent;border:1px solid #cbd4df;padding:7px 15px;border-radius:24px;font-size:14px}.filters button:hover{border-color:var(--blue)}.filters [aria-pressed=true]{color:white;background:#162740;border-color:#162740}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:25px}article{display:flex;flex-direction:column;overflow:hidden;border:1px solid var(--rule);border-radius:16px;background:#fff}.stage{display:block;padding:6% 6% 0;overflow:hidden}.window{background:white;border-radius:10px 10px 0 0;overflow:hidden;box-shadow:0 8px 25px #102b4b22;transition:transform .2s}.stage:hover .window{transform:translateY(-5px)}.chrome{gap:5px;font:12px Consolas,monospace;color:#445875;border-bottom:1px solid #e1e6ee;padding:10px 14px}.chrome i{color:#aebbd0;font-size:9px;font-style:normal}.viewport,.diagram{aspect-ratio:1.85;overflow:hidden;position:relative}.viewport iframe{pointer-events:none;position:absolute;border:0;top:0;left:0;transform-origin:top left;transform:scale(.55)}.diagram{display:grid;align-content:center;gap:8%;background:#14253f;padding:0 8%;color:white;font-size:clamp(13px,1.25vw,17px)}.diagram small,.diagram span{color:#8adbd2}.diagram span{margin-right:16px;font:14px monospace}.body{padding:26px;display:flex;flex-direction:column;flex:1}details{margin:14px 0}summary{font-weight:bold;cursor:pointer;font-size:14px;color:var(--blue)}.note{font-size:13px;margin-top:auto}.links{margin-top:17px;gap:17px;font-size:14px;font-weight:600}.action{background:var(--blue);color:white;padding:10px 16px;border-radius:7px}.action:hover{background:#113c98;color:white;text-decoration:none}#skills,footer{border-top:1px solid var(--rule);padding:42px 0}#skills{margin-top:60px}.skills{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:22px}footer a{font-size:clamp(18px,2.6vw,32px)}
@media(max-width:850px){.grid,.skills,.intro{grid-template-columns:1fr}.intro{gap:16px;padding:30px 0}.grid{gap:20px}.diagram{font-size:16px}.body{padding:20px}h2{font-size:24px}}@media(max-width:600px){header .row{gap:10px;min-height:60px}.brand{font-size:0;gap:0}nav{gap:12px;font-size:13px}.filters{gap:6px}.filters button{font-size:13px;padding:6px 10px}.chrome{font-size:10px}.diagram{font-size:12px;gap:4%}.diagram small{font-size:10px}h3{font-size:21px}.links{gap:12px}.body small{letter-spacing:0;font-size:11px}.filter{gap:12px}.intro p{font-size:15px}}@media(prefers-reduced-motion:reduce){.window{transition:none}}

#top,.career,.cases,.automation,#skills,#work,footer{scroll-margin-top:24px}.career,.cases,.automation{padding:52px 0;border-top:1px solid var(--rule)}.career{margin-top:56px;display:grid;grid-template-columns:32% 1fr;gap:9%}.timeline{border-left:1px solid #bccde1;padding-left:30px}.timeline article{background:none;border:none;border-radius:0;display:block;position:relative;overflow:visible}.timeline article+article{margin-top:28px}.timeline article:before{content:'';position:absolute;border-radius:50%;background:#194ccb;width:10px;height:10px;left:-35.5px;top:9px;box-shadow:0 0 0 4px #f8f9f6}.timeline h3{display:inline-block;margin:4px 14px 0 0;font-size:21px}.timeline small{display:block}.timeline b{font-size:14px;color:#475974}.timeline p{margin:5px 0 0}.casegrid{display:grid;grid-template-columns:1fr 1fr;gap:6%;margin-top:24px}.cases .casegrid>div{border-top:2px solid #18365f;padding:20px 0 0}.archive{font-size:14px}.flow{background:#152744;color:white;border-radius:14px;padding:25px}.flow small,.flow b{color:#a3d6ff}.flow ol{margin:10px 0 0;padding-left:22px}.flow li{padding:10px 0;border-top:1px solid #ffffff29}.flow b{float:right;font:14px/1.9 monospace}#skills{margin:0}.badge{margin-top:26px;padding:20px;background:#e8eefc;border-radius:12px;display:block;color:#1745aa;font-weight:bold}.intro .links{margin-top:18px}.intro .links a:not(.action){color:var(--blue)}.intro .cn{font-size:18px;letter-spacing:3px;font-weight:600;margin:6px 0 0}.intro h1{font-size:clamp(44px,6.4vw,82px)}
@media(max-width:850px){.career,.casegrid{grid-template-columns:1fr;gap:24px}.career,.cases,.automation{padding:32px 0}.flow{padding:17px}.flow li{font-size:14px}.flow b{font-size:12px}.timeline h3{display:block}header nav{gap:11px;font-size:13px}.brand{font-size:0;gap:0}header .row{gap:8px}.intro .links{gap:12px}.intro .cn{font-size:16px}.casegrid h3{font-size:21px}}@media(max-width:480px){nav a:last-child{display:none}.flow b{float:none;display:block}}.intro .identity{display:flex;align-items:center;gap:clamp(14px,1.7vw,24px)}.portrait{flex:none;width:clamp(100px,11.7vw,150px);height:auto;aspect-ratio:1;border-radius:50%;border:5px solid white;box-shadow:0 0 0 1px #cad7ed;object-fit:cover}.identity h1{font-size:clamp(38px,5vw,64px);white-space:nowrap}.identity small{display:block;line-height:1.45;margin-bottom:5px}@media(max-width:850px){.portrait{width:clamp(76px,22vw,132px)}.identity h1{font-size:clamp(26px,8.6vw,60px)}.identity small{font-size:clamp(10px,2.5vw,12px)}.identity .portrait{border-width:3px}}
.sample{color:white;display:grid;align-content:space-between;gap:20px;padding:6%;min-height:245px}
.sample-label,.sample-tabs{display:flex;justify-content:space-between;gap:6px;align-items:center;flex-wrap:wrap}
.sample-label{font:600 12px monospace;letter-spacing:1px;color:#d6e7fa}
.sample-output{font-size:clamp(16px,1.5vw,21px);line-height:1.6;min-height:3.2em;border-left:3px solid #92e6d4;padding-left:14px;overflow-wrap:anywhere}
.sample-tabs button{flex:auto;background:transparent;color:#fff;border:1px solid #ffffff66;border-radius:8px;font-size:13px;padding:9px 5px;cursor:pointer}
.sample-tabs button[aria-pressed=true],.sample-tabs button:hover{background:white;color:#14253f}
.utilities{margin-top:38px}.utility-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,210px),1fr));gap:20px}.utility-list>div{border-top:2px solid #b7c9de;padding-top:16px}.utility-list p{font-size:15px;margin:6px 0}
.lab{margin:52px 0;padding-top:36px;border-top:1px solid var(--rule);scroll-margin-top:25px}.lab h2{margin:8px 0}.lab-pair,.fork{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:20px}.lab-pair{margin-top:24px}.lab-panel{padding:clamp(16px,2.4vw,30px);background:white;border:1px solid var(--rule);border-radius:20px}.lab-panel h3{margin:8px 0}.route{margin-top:20px;background:#113c45;padding:18px;border-radius:14px;display:grid;text-align:center;color:#9ce4d7}.route b{padding:8px;color:white;background:#ffffff12;border:1px solid #ffffff36;border-radius:8px;font-size:15px}.fork{gap:10px}.route em{font:normal 13px/1.6 sans-serif;color:#ade6db}.lab .caption{font-size:14px;margin-top:14px}.cut-head,.cuts li{display:flex;align-items:center;gap:10px;justify-content:space-between;flex-wrap:wrap}.cut-head{margin:20px 0 10px}.cut-head button{background:#352755;border:0;border-radius:9px;padding:10px 14px;color:white;cursor:pointer}.cuts{list-style:none;padding:0;margin:0}.cuts li{padding:12px 0;border-bottom:1px solid var(--rule);font-size:15px}.cuts time{font:13px monospace}.cuts span{flex:1}.cuts b{font-size:13px;color:#206257}.cuts .omit span{text-decoration:line-through;color:#696477}.cuts .omit b{color:#924222}.project-intro{margin:0 0 22px}.lab a,.project-intro a{color:#1745aa;font-weight:700}@media(max-width:850px){.lab-pair{grid-template-columns:1fr}.lab{margin:30px 0}.route{padding:12px}}
</style>
