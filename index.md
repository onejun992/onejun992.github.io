<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
  :root{
    --sidebar-w: 265px;
    --gap: 38px;
    --text: #111;
    --muted: #666;
    --line: #e9e9e9;
  }
  
  /* ===== Research Focus tags ===== */
.ap-tags{
  display:flex;
  flex-wrap:wrap;
  gap:6px;
}

.ap-tag{
  font-size:.85em;
  padding:3px 8px;
  border:1px solid #ddd;
  border-radius:999px;
  background:#fafafa;
  line-height:1.2;
}

.ap-tag-main{
  border-color:#111;
  font-weight:600;
}

  /* ===== Academic Pages-like layout ===== */
  .ap-wrap{
    max-width: 1080px;
    margin: 0 auto;
    padding: 28px 18px;
    display: grid;
    grid-template-columns: var(--sidebar-w) minmax(0, 1fr);
    column-gap: var(--gap);
    align-items: start;
  }

  /* Sidebar */
  .ap-sidebar{ position: sticky; top: 22px; }

  .ap-card{
    border-right: 1px solid var(--line);
    padding-right: 22px;
  }

  .ap-avatar{
  width: 210px;
  height: auto;              /* ✅ 关键：高度自适应，完整显示照片 */
  border-radius: 12px;       /* 轻微圆角，学术主页常用 */
  object-fit: contain;       /* ✅ 不裁切，完整显示 */
  background: #f4f4f4;       /* 如果照片比例不同，有个干净背景 */
  display: block;
  margin: 6px 0 14px 0;
}

  .ap-name{
    font-size: 1.28rem;
    font-weight: 800;
    color: var(--text);
    margin: 0 0 6px 0;
    line-height: 1.22;
  }

  .ap-sub{
    color: var(--muted);
    margin: 0 0 14px 0;
    line-height: 1.55;
    font-size: 0.95rem;
  }

  .ap-sub strong{ color: var(--text); font-weight: 750; }

  /* Contact list (icon + text) */
  .ap-contacts{
    list-style: none;
    padding: 0;
    margin: 14px 0 0 0;
  }

  .ap-contacts li{ margin: 10px 0; }

  .ap-contacts a{
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
    color: var(--text);
    line-height: 1.45;
    font-size: 0.95rem;
    word-break: break-word;
  }

  .ap-contacts a:hover{ text-decoration: underline; }

  .ap-contacts i{
    width: 18px;
    text-align: center;
    color: #444 !important;
    font-size: 0.98rem;
    flex: 0 0 18px;
  }
  
.ap-contacts a{
  color: var(--text) !important;
}

.ap-contacts a:visited{
  color: var(--text) !important;
}

.ap-contacts a:hover{
  text-decoration: none;
}
  
.ap-contacts a:hover i{
  color: #111 !important;
}

  .ap-contacts .muted{ color: var(--muted); font-size: 0.92rem; }

  /* Main content */
  .ap-main{ min-width: 0; }

  /* Divider (match your previous section-sep) */
  .section-sep{
    margin: 18px 0;
    height: 1px;
    background: var(--line);
  }

  /* ===== Responsive ===== */
  @media (max-width: 860px){
    .ap-wrap{
      grid-template-columns: 1fr;
      row-gap: 18px;
    }
    .ap-sidebar{ position: static; top: auto; }
    .ap-card{
      border-right: none;
      padding-right: 0;
      border-bottom: 1px solid var(--line);
      padding-bottom: 16px;
    }
    .ap-avatar{ width: 132px; height: 132px; }
  }
  
/* ===== Profile card: 3 key blocks ===== */
aside.ap-sidebar .ap-section{
  padding: 10px 0;
  border-top: 1px solid rgba(0,0,0,0.08);
}

aside.ap-sidebar .ap-section:first-child{
  border-top: 0;
  padding-top: 6px;
}

aside.ap-sidebar .ap-label{
  font-size: 0.78rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: #777;
  margin-bottom: 6px;
}

aside.ap-sidebar .ap-value{
  font-size: 1.02rem;
  line-height: 1.45;
  color: #222;
}

/* make Research Focus feel most important */
aside.ap-sidebar .ap-focus .ap-value{
  font-weight: 600;
}

aside.ap-sidebar .ap-focus .ap-value br + *{
  font-weight: 400;
  color: #444;
}
  
/* 最后一个 section 下面也加分割线 */
aside.ap-sidebar .ap-section:last-of-type{
  border-bottom: 1.5px solid var(--line);
  padding-bottom: 14px;
  margin-bottom: 14px;
}

/* ===== FINAL FINAL: force sidebar list + links ===== */

/* 1) 黑点：不管是 marker 还是 before，都干掉 */
aside.ap-sidebar ul,
aside.ap-sidebar ol{
  list-style: none !important;
  padding-left: 0 !important;
  margin-left: 0 !important;
}

aside.ap-sidebar li{
  list-style: none !important;
}

/* 主题常用的“伪黑点”来源 */
aside.ap-sidebar li::marker{ content: "" !important; }
aside.ap-sidebar li::before{ content: none !important; display: none !important; }
aside.ap-sidebar li::after{  content: none !important; }

/* 2) 彻底锁定左栏链接颜色 */
aside.ap-sidebar a,
aside.ap-sidebar a:link,
aside.ap-sidebar a:visited,
aside.ap-sidebar a:hover,
aside.ap-sidebar a:active{
  color: #111 !important;
  text-decoration: none !important;
}

aside.ap-sidebar a *{
  color: inherit !important;
}

/* SVG 图标 */
aside.ap-sidebar svg,
aside.ap-sidebar svg *{
  fill: #444 !important;
  stroke: #444 !important;
}

/* Font Awesome 图标 */
aside.ap-sidebar i{
  color: #444 !important;
}

/* 间距 */
aside.ap-sidebar{
  line-height: 1.55 !important;
}

aside.ap-sidebar .ap-profile-block{
  margin-bottom: 16px !important;
}
  
/* ===== Name block (final aligned version) ===== */
aside.ap-sidebar .ap-name-block{
  text-align: left;               /* 关键：左对齐 */
  margin: 10px 0 18px;
  padding-bottom: 14px;
  border-bottom: 2px solid rgba(0,0,0,0.15);
}

/* English name: academic scale */
aside.ap-sidebar .ap-name{
  margin: 4px 0 6px !important;
  font-size: 1.8rem;
  font-weight: 700;
  letter-spacing: 0.2px;
  line-height: 1.15;
  border-bottom: none !important; /* 关键：杀掉默认细线 */
}

/* Chinese / KR-JP names */
aside.ap-sidebar .ap-name-zh,
aside.ap-sidebar .ap-name-krjp{
  font-size: 1.02rem;
  font-weight: 400;
  color: #555;
  line-height: 1.25;
}

aside.ap-sidebar .ap-name-zh{ margin: 0 0 2px; }
aside.ap-sidebar .ap-name-krjp{ margin: 0; }

/* spacing before profile text */
aside.ap-sidebar .ap-profile-block{
  margin-top: 16px !important;
}

/* ===== Multilingual Research (CJK only, academic style) ===== */

.ap-main details.research-multilang {
  margin-top: 2rem;
}

/* 通用：仅作用于多语言折叠区 */
.ap-main details.research-multilang .lang-ko,
.ap-main details.research-multilang .lang-ja,
.ap-main details.research-multilang .lang-zh {
  font-size: 0.96rem;          /* 比英文略小 */
  line-height: 1.85;           /* 学术论文常用 */
  color: #333;
  margin-top: 1.4rem;
}

/* 韩文：行距略大，字距极小 */
.ap-main details.research-multilang .lang-ko {
  letter-spacing: 0.005em;
}

/* 日文：几乎不加字距 */
.ap-main details.research-multilang .lang-ja {
  letter-spacing: 0.01em;
}

/* 中文：绝对不要大字距 */
.ap-main details.research-multilang .lang-zh {
  letter-spacing: 0;
}

/* 段落间距（很关键） */
.ap-main details.research-multilang .lang-ko p,
.ap-main details.research-multilang .lang-ja p,
.ap-main details.research-multilang .lang-zh p {
  margin-bottom: 1.2rem;
}

/* ===== ONLY summary toggle style (keep body layout unchanged) ===== */

/* 1) summary 变成“学术按钮” */
main.ap-main details > summary{
  list-style: none !important;
  cursor: pointer !important;
  user-select: none !important;

  display: inline-flex !important;
  align-items: center !important;
  gap: 10px !important;

  padding: 10px 12px !important;
  margin: 10px 0 !important;

  border: 1px solid var(--line) !important;
  border-radius: 10px !important;

  background: #fafafa !important;
  color: #222 !important;

  font-size: 0.95rem !important;
  font-weight: 700 !important;
  letter-spacing: 0.02em !important;
}

/* 2) 干掉浏览器默认小三角 */
main.ap-main details > summary::-webkit-details-marker{ display:none !important; }
main.ap-main details > summary::marker{ content:"" !important; }

/* 3) 自己画一个更显眼的小箭头（左侧） */
main.ap-main details > summary::before{
  content: "▸" !important;
  font-size: 1.05rem !important;
  color: #111 !important;
  transform: translateY(-0.5px);
}
main.ap-main details[open] > summary::before{
  content: "▾" !important;
}

/* 4) hover / open 状态更“高级”一点 */
main.ap-main details > summary:hover{
  background: #f3f3f3 !important;
}

main.ap-main details[open] > summary{
  background: #fff !important;
  box-shadow: 0 1px 0 rgba(0,0,0,0.06) !important;
}

/* 5) summary 里的 strong 不要变成超粗黑块 */
main.ap-main details > summary strong{
  font-weight: 700 !important;
  color: inherit !important;
}
  
/* ===== Publications: KO main + EN/JA/ZH secondary ===== */

.pub-alt-title{
  margin-top: 0.45rem;
  margin-left: 0.15rem;
}

.pub-alt-title > div{
  font-size: 0.88rem;
  line-height: 1.65;
  color: #666;
}

.pub-alt-title .pub-en{ letter-spacing: 0.01em; }
.pub-alt-title .pub-ja{ letter-spacing: 0.02em; }
.pub-alt-title .pub-zh{ letter-spacing: 0.04em; }

/* ===== Research Focus tags (square, academic) ===== */

.ap-tags{
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.ap-tag{
  font-size: 0.85em;
  padding: 6px 10px;
  border: 1px solid #ddd;
  border-radius: 6px;   /* 方角 */
  background: #fff;
  line-height: 1.2;
  font-weight: 400;
  color: #111;
}

.ap-tag-main{
  border-color: #ddd;   /* 不再突出边框 */
  font-weight: 500;     /* 轻微强调即可 */
}

/* =========================
   Academic Updates Card
   ========================= */
.ap-updates-card{
  border: 1px solid var(--line);
  border-radius: 14px;
  background: #fff;
  padding: 14px 16px;
  margin: 6px 0 18px 0;
  box-shadow: 0 2px 10px rgba(0,0,0,0.04);
}

.ap-updates-meta{
  display:flex;
  align-items:center;
  gap:10px;
  margin-bottom: 8px;
  color:#222;
}

.ap-updates-meta .ap-badge{
  display:inline-flex;
  align-items:center;
  gap:8px;
  font-size: 0.82rem;
  font-weight: 750;
  padding: 4px 10px;
  border: 1px solid rgba(0,0,0,0.12);
  border-radius: 999px;
  background:#fafafa;
}

.ap-updates-main{
  font-size: 1.02rem;
  line-height: 1.65;
  color:#111;
  margin: 0;
}

.ap-updates-main strong{
  font-weight: 800;
}

.ap-updates-sub{
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px dashed rgba(0,0,0,0.10);
  color:#333;
  font-size: 0.95rem;
  line-height: 1.75;
}

.ap-updates-sub .u-line{
  margin: 0.25rem 0;
}

.ap-updates-sub .u-label{
  font-size: 0.78rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color:#777;
  margin-bottom: 6px;
}

/* ===== News multilingual: premium details ===== */
.ap-updates-sub{
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px dashed rgba(0,0,0,0.10);
}

.ap-updates-sub details{
  margin: 0;
}

.ap-updates-sub summary{
  list-style: none !important;
  cursor: pointer;
  user-select: none;

  display: inline-flex;
  align-items: center;
  gap: 10px;

  padding: 6px 10px;
  border: 1px solid rgba(0,0,0,0.10);
  border-radius: 999px;
  background: #fafafa;

  color: #222;
  font-size: 0.86rem;
  font-weight: 650;
}

.ap-updates-sub summary::-webkit-details-marker{ display:none; }
.ap-updates-sub summary::marker{ content:""; }

.ap-updates-sub summary::before{
  content: "▸";
  font-size: 0.95rem;
  color: #111;
}
.ap-updates-sub details[open] summary::before{
  content: "▾";
}

.ap-updates-sub .ml-grid{
  margin-top: 10px;
  display: grid;
  grid-template-columns: 76px 1fr;
  row-gap: 10px;
  column-gap: 12px;
}

.ap-updates-sub .ml-tag{
  font-size: 0.72rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #777;
  padding-top: 2px;
}

.ap-updates-sub .ml-text{
  color: #222;
  font-size: 0.95rem;
  line-height: 1.65;
}

.ap-updates-sub .ml-text strong{
  font-weight: 750;
}

/* ===== Academic Positioning / Degree Context ===== */
.ap-degree-note-card .ap-updates-main{
  line-height: 1.7;
}

.ap-degree-note-card .ap-degree-note-en{
  display:block;
  margin-top: 4px;
  font-size: 0.98rem;
  font-weight: 400;
  color:#222;
}

.ap-degree-note-card .ml-grid{
  grid-template-columns: 76px 1fr;
}

.ap-degree-note-card .ml-text{
  line-height: 1.78;
}

.ap-degree-note-card .ml-text strong{
  font-weight: 750;
}

.ap-name-krjp ruby {
  ruby-align: center;
  ruby-position: over;
}

.ap-name-krjp rt {
  font-size: 0.72em;
  line-height: 1;
  letter-spacing: 0.02em;
}

.ap-name-krjp {
  font-size: 1.02rem;
  font-weight: 500;
  color: #666;
  line-height: 1.45;
  margin-top: 0.18rem;
  letter-spacing: 0.01em;
}

.ap-name-krjp{
  display:block;
  white-space:nowrap;
  line-height:1.6;
}

.ap-name-krjp .ap-dot{
  display:inline-block;
  margin:0 0.55rem;
  opacity:.65;
}

.ap-name-krjp ruby{
  ruby-align:center;
}
  
</style>

<div class="ap-wrap">

  <!-- ===== LEFT SIDEBAR (Academic Pages style) ===== -->
  <aside class="ap-sidebar">
    <div class="ap-card">

      <img class="ap-avatar" src="{{ '/assets/img/profile.png' | relative_url }}" alt="Profile photo">

     <div class="ap-name-block">
<h1 class="ap-name">Peng Yuanjun</h1>
<div class="ap-name-krjp">
  彭塬钧 <span class="ap-dot">·</span> 팽원균 <span class="ap-dot">·</span>
  <ruby>彭塬鈞<rt>ほうげんきん</rt></ruby>
</div>
</div>
<div class="ap-links" style="max-width:100%;">

 <!-- CV & Publications -->
<div style="display:flex; gap:10px; flex-wrap:wrap;">

  <a href="/cv/" style="
    display:inline-block;
    font-size:0.88em;
    font-weight:600;
    padding:4px 10px;
    border:1px solid #ccc;
    border-radius:8px;
    background:#fff;
    color:#000;
    text-decoration:none;
    line-height:1.2;
    box-shadow:0 2px 6px rgba(0,0,0,0.05);
    white-space:nowrap;
  ">CV</a>

  <a href="/publications/" style="
    display:inline-block;
    font-size:0.88em;
    font-weight:600;
    padding:4px 10px;
    border:1px solid #ccc;
    border-radius:8px;
    background:#fff;
    color:#000;
    text-decoration:none;
    line-height:1.2;
    box-shadow:0 2px 6px rgba(0,0,0,0.05);
    white-space:nowrap;
  ">Publications</a>

</div>

<!-- Practice-based Research -->
<div style="margin-top:10px;">
  <a href="/practice/" style="
    display:inline-block;
    white-space:nowrap;
    font-size:0.9em;
    font-weight:600;
    padding:5px 12px;
    border:1.5px solid #111;
    border-radius:999px;
    background:#fff;
    color:#111;
    text-decoration:none;
    line-height:1.2;
    transition:all .25s ease;
  "
  onmouseover="this.style.background='#111';this.style.color='#fff';"
  onmouseout="this.style.background='#fff';this.style.color='#111';"
  >
    Practice-based Research →
  </a>
</div>

<!-- Profile block (make sure it's CLOSED) -->
<div class="ap-profile-block">
  <!-- 你的 Research Profile 正文放这里 -->
</div>

  <!-- 1) Research focus -->
  <div class="ap-section ap-focus">
    <div class="ap-label">Research Focus</div>
   <div class="ap-value ap-tags">
  <span class="ap-tag">Cultural Content</span>
  <span class="ap-tag">Two-Dimensional(Nijigen) Culture</span>
  <span class="ap-tag">ACG Culture</span>
  <span class="ap-tag">Cultural Hybridity</span>
</div>
  </div>

  <!-- 2) Academic Background -->
<div class="ap-section ap-academic-bg">
  <div class="ap-label">ACADEMIC BACKGROUND</div>
  <div class="ap-value">
   Cultural Content Studies
  </div>
</div>

  <!-- 3) Degree -->
  <div class="ap-section ap-degree">
    <div class="ap-label">Degree</div>
    <div class="ap-value">
      Doctor of Arts (D.A.)<br>
      <span style="font-size:0.92rem; color:#666; font-style:italic;">
        Ph.D.-equivalent research doctorate
      </span>
    </div>
  </div>

</div>

     <li>
  <a href="https://www.google.com/maps/search/?api=1&query=Seoul%2C%20South%20Korea"
     target="_blank" rel="noopener noreferrer">
    <i class="fa-solid fa-location-dot"></i>
    <span>Seoul, South Korea</span>
  </a>
</li>

<li>
  <span>
    <i class="fa-solid fa-building-columns"></i>
    Sangmyung University
  </span>
</li>

<li>
  <a href="mailto:onejun992@163.com">
    <i class="fa-solid fa-envelope"></i>
    <span>Email (CN)</span>
  </a>
</li>

<li>
  <a href="mailto:shadowpyj007@gmail.com">
    <i class="fa-solid fa-at"></i>
    <span>Email</span>
  </a>
</li>

<li>
  <a href="https://scholar.google.com/citations?user=OCK6mWAAAAAJ&hl=en"
     target="_blank" rel="noopener noreferrer">
    <i class="fa-solid fa-graduation-cap"></i>
    <span>Google Scholar</span>
  </a>
</li>

<li>
  <a href="https://orcid.org/0009-0003-4920-1890"
     target="_blank" rel="noopener noreferrer">
    <i class="fa-brands fa-orcid"></i>
    <span>ORCID</span>
  </a>
</li>

    </div>
  </aside>

<!-- ===== RIGHT MAIN CONTENT (Academic Positioning Statement / revised full version) ===== -->
<main class="ap-main" markdown="1">

<h2 style="font-weight:800; letter-spacing:-0.025em; margin-bottom:0.4rem;">
  Academic Positioning Statement
</h2>

<div style="margin: -0.15rem 0 1rem 0;">
  <span style="display:inline-block; padding:0.28rem 0.72rem; border:1px solid rgba(0,0,0,0.12); border-radius:999px; font-size:0.92rem; font-weight:600; opacity:0.9;">
    ※ Important academic clarification
  </span>
</div>

  <p class="ap-updates-main">
  <strong>Research-oriented doctoral positioning in Cultural Content Studies</strong><br>
  <span class="ap-degree-note-en">
    Although the degree was formally conferred as <strong>Doctor of Arts (D.A.)</strong>,
    my actual academic formation was a full-time, humanities-based, theory-driven research pathway in
    <strong>Cultural Content Studies</strong>.
    From earning a Bachelor of Arts in Cultural Content Studies with a major in Korea-Japan Cultural Content in 2016
    through doctoral degree completion in 2026, I have pursued a continuous ten-year academic trajectory in the field,
    distinct from practice-based, performance-oriented, or mid-career professional tracks.
    In this sense, the academic training, research requirements, and scholarly orientation of my doctorate were
    equivalent to those of a <strong>Ph.D.-level research doctorate</strong>.
  </span>
</p>

  <div class="ap-updates-sub">
  <details>
    <summary>Multilingual</summary>

    <div class="ml-grid">
      <div class="ml-tag">EN</div>
      <div class="ml-text">
        <strong>Academic Positioning Statement</strong><br>
        Since entering Sangmyung University in <strong>2016</strong>, I have continuously pursued the field of <strong>Cultural Content Studies</strong> through the completion of my doctoral degree in <strong>2026</strong>, forming a continuous <strong>ten-year academic trajectory</strong>.<br><br>

        Sangmyung University has, since around <strong>2016</strong>, increasingly developed into a Seoul-based university with a strong emphasis on <strong>comprehensive culture- and arts-related education</strong>, with notable programs in fields such as <strong>games, animation, music, dance, film and visual media, and cultural content</strong>. My own academic pathway was formed within this broader institutional environment, but remained consistently oriented toward the <strong>humanities-based and theory-driven study of Cultural Content</strong>.<br><br>

        At the undergraduate level, I earned a <strong>Bachelor of Arts in Cultural Content Studies</strong>, with a <strong>major in Korea-Japan Cultural Content</strong>. At the graduate level, I was affiliated with the <strong>Department of Global Culture Contents</strong>. Across my undergraduate, master’s, and doctoral training, my academic foundation consistently remained within <strong>Cultural Content Studies</strong>.<br><br>
       
The <strong>Department of Global Culture Contents</strong>, to which I belonged during my graduate studies, was established in 2020 as a new department within the General Graduate School of Sangmyung University. Its institutional lineage can be traced back to the former <strong>Department of Creative Contents under Sangmyung University’s Special Graduate School</strong> (Korean: <strong>특수대학원 창의콘텐츠학과</strong>). I was <strong>the first foreign national to enroll in the department and the first foreign national to earn a doctoral degree from it</strong>.<br><br>

Compared with established departments with ten or even several decades of institutional history, the department was relatively new. Its academic structure, education and research supervision systems, and degree-conferral framework were still undergoing gradual development and refinement, while also being influenced by existing institutional structures and their historical legacy.<br><br>

The former <strong>Special Graduate School</strong> primarily served <strong>working professionals and adult learners pursuing graduate education alongside their professional careers</strong>. Its institutional orientation differed from that of the General Graduate School, which was primarily oriented toward academic research and researcher training. In principle, the former Special Graduate School <strong>offered master's degree programs rather than doctoral programs</strong>.<br><br>

This institutional lineage, together with the developmental context of the newly established department, is essential to understanding the formal designation of my doctoral degree and its particular institutional background.<br><br>

        Because my graduate field inherited part of that earlier institutional framework, it retained certain <strong>structural limitations and residual features of the old system</strong>, while also enrolling a substantial number of students from <strong>arts- and practice-oriented backgrounds</strong>. As a result, the degree designation in my case reflects not the actual nature of my own academic training, but the <strong>historical constraints and transitional legacy of the older departmental and degree-granting system</strong>.<br><br>

It is particularly important to emphasize that I was not admitted through <strong>Special Admissions for Foreign Nationals (외국인특별전형)</strong> or <strong>Out-of-Quota Admissions (정원외)</strong>. Instead, in 2020, I applied through the <strong>General Admissions (일반전형)</strong> process of Sangmyung University’s General Graduate School under the <strong>Within-Quota Admissions (정원내)</strong> system, competing directly with Korean applicants. I successfully passed the selection process and began my master’s studies in the Department of Global Culture Contents in September 2020.<br><br>

My admission followed the same academic selection procedures as those applied to other <strong>research-oriented departments awarding Ph.D. degrees</strong> within the General Graduate School. Prior to formally applying, I underwent <strong>preliminary selection and acceptance by my prospective academic supervisor</strong>, followed by a series of formal admission procedures, including <strong>rigorous evaluation of my research proposal and supporting application documents, review of my research plan by my prospective supervisor, and a formal interview</strong>. I successfully completed these procedures and obtained admission. This was not an admission process based solely on documentary review, but the same formal academic selection process followed by other research-oriented departments.<br><br>

Subsequently, when applying to transfer to the <strong>integrated master’s–doctoral program</strong>, I underwent another formal academic selection and review process, including evaluation of my research plan by my academic supervisor, examination of the relevant application documents, and an interview. Having successfully passed the required assessments, I formally transferred to the integrated master’s–doctoral program in March 2022. Thus, both my initial admission to the master’s program and my subsequent progression to doctoral-level study were subject to formal academic qualification reviews and selection procedures. <strong>My eligibility for doctoral-level study was not granted solely on the basis of my existing enrollment in the master’s program.</strong><br><br>

        Within that institutional setting, however, my own pathway belonged clearly to the <strong>Cultural Content Studies</strong> direction, characterized by a <strong>humanities-based</strong>, <strong>theory-driven</strong>, and <strong>research-oriented</strong> formation. It should therefore be distinguished both from historically common <strong>professional, in-service, and older mid-career study patterns</strong> and from the more <strong>arts- or practice-led doctoral profiles</strong> that were associated with other directions in the broader field.<br><br>

        During my doctoral training, I completed rigorous scholarly work including academic writing and publication, conference presentations, and participation in research projects. Therefore, although the diploma formally designates the degree as <strong>Doctor of Arts (D.A.)</strong>, the actual training pathway, academic standards, and research outcomes should be understood as those of a <strong>Ph.D.-level research doctorate</strong> in the humanities. In this sense, the doctoral title conferred upon me should be regarded as <strong>academically equivalent in standing and function to a Ph.D.</strong>, rather than as a professional, arts-based, or practice-led doctorate.
      </div>

      <div class="ml-tag">KR</div>
      <div class="ml-text">
        <strong>학문적 정체성 및 설명</strong><br>
        본인은 <strong>2016년</strong> 상명대학교 학부 입학 이후 <strong>2026년</strong> 박사학위 취득에 이르기까지, <strong>10년간</strong> 문화콘텐츠학 분야를 지속적으로 연구해 왔다.<br><br>

        상명대학교는 <strong>2016년 이후</strong> 서울권에서 <strong>문화예술 중심의 종합대학</strong>으로서의 성격을 점차 강화해 왔으며, <strong>게임, 애니메이션, 음악, 무용, 영화·영상, 문화콘텐츠</strong> 등 문화예술 계열의 특성화된 전공 및 학과들을 폭넓게 운영해 왔다. 그러나 이러한 대학의 전반적 문화예술 지향성과는 별도로, 본인의 학문 경로는 일관되게 <strong>인문학 기반</strong>, <strong>이론 중심</strong>, <strong>연구 중심</strong>의 문화콘텐츠학에 놓여 있었다.<br><br>

        학부에서는 <strong>문화콘텐츠학사</strong> 학위를 취득하였고, <strong>한일문화콘텐츠학</strong>을 전공하였다. 대학원에서는 <strong>글로벌문화콘텐츠학과 (Department of Global Culture Contents)</strong>에 소속되어 수학하였다. 학부, 석사, 박사 전 과정을 관통하는 본인의 학문적 기반은 일관되게 <strong>문화콘텐츠학</strong>에 있었다.<br><br>
    
본인이 대학원 재학 당시 소속되었던 <strong>글로벌문화콘텐츠학과</strong>는 2020년 상명대학교 일반대학원에 신설된 학과로, 그 제도적 연혁은 상명대학교의 과거 <strong>특수대학원 창의콘텐츠학과</strong> 체계에까지 소급될 수 있다. 본인은 해당 학과에 <strong>최초로 입학한 외국 국적 학생이자, 최초로 박사학위를 취득한 외국 국적 학생</strong>이기도 하다.<br><br>

설립된 지 10년 또는 수십 년에 이르는 전통적인 학과들과 비교할 때, 해당 학과는 신설된 지 오래되지 않아 학문 및 교육과정 체계, 교육·연구 지도체계와 학위수여제도가 단계적으로 정비되고 발전하는 과정에 있으며, 기존 학과의 제도와 역사적 연혁의 영향 또한 받고 있다.<br><br>

<strong>글로벌문화콘텐츠학과</strong>의 전신인 <strong>창의콘텐츠학과</strong>는 과거 상명대학교 <strong>특수대학원</strong>에 설치되어 있었다. 당시 특수대학원은 주로 <strong>재직자 및 일반 성인 등 직업 활동과 학업을 병행하는 학생</strong>을 대상으로 운영되었으며, 일반대학원과는 교육 목적 및 운영 체계에서 구별되는 제도적 성격을 지니고 있었다. 또한 <strong>석사학위과정만 설치·운영하였으며, 박사학위과정은 개설하지 않았다.</strong><br><br>

이와 같이 과거 특수대학원에서 일반대학원의 신설 학과로 이어지는 제도적 연혁과 학과 설립 초기의 발전 배경은, 본인의 학위 명칭과 그 제도적 특수성을 이해하는 데 매우 중요한 의미를 지닌다.<br><br>

        본인이 속한 석·박사 단계의 학과는 이러한 과거 체계의 연장선상에 있었기 때문에, <strong>구 제도의 잔존적 한계와 구조적 문제</strong>를 일정 부분 그대로 안고 있었으며, 동시에 <strong>예술·실기 계열 학생들</strong>이 다수 유입된 배경도 함께 존재하였다. 그 결과, 본인의 학위 표기는 본인의 실제 연구 훈련의 성격이라기보다, <strong>기존 학과 제도와 학위 수여 체계의 역사적 제한성과 과도기적 잔재</strong>를 반영한 측면이 크다.<br><br>

특히 강조할 점은, 본인은 외국 국적 지원자를 대상으로 하는 <strong>외국인특별전형</strong> 및 <strong>정원외</strong> 모집을 통해 입학한 것이 아니라, 2020년 상명대학교 일반대학원의 <strong>일반전형</strong>을 통해 <strong>정원내</strong> 모집 방식으로 한국 국적 지원자들과 함께 경쟁 선발에 참여하였으며, 최종적으로 같은 해 9월 글로벌문화콘텐츠학과 석사과정에 정식으로 입학하였다는 사실이다.<br><br>

본인의 입학 전형 절차는 일반대학원 내 다른 <strong>Ph.D. 학위를 수여하는 연구중심 학과</strong>에서 시행하는 학술적 선발 절차와 동일하였다. 정식 지원에 앞서 <strong>지도교수의 사전 선발 및 수락</strong>을 거쳤으며, 이후 <strong>연구계획서 및 관련 지원 서류에 대한 엄격한 심사, 지도교수의 연구계획 검토, 정식 면접</strong> 등 일련의 정규 입학 심사 절차를 거쳐 최종적으로 입학 자격을 취득하였다. 이러한 과정은 단순히 서류심사만으로 완료되는 선발 방식이 아니라, 다른 연구중심 학과와 동일한 정규 학술 선발 절차에 해당한다.<br><br>

이후 본인은 <strong>석·박사통합과정</strong>으로의 전환을 신청하는 과정에서도 동일하게 정식 학술 선발 및 심사를 거쳤다. 여기에는 지도교수의 연구계획 검토, 관련 지원 서류 심사 및 면접 등의 절차가 포함되었으며, 해당 심사를 통과한 후 2022년 3월 정식으로 석·박사통합과정으로 전환하였다. 따라서 본인은 석사과정 입학과 박사과정 진학 모두에서 정식 학술 자격 심사 및 선발 절차를 거쳤으며, 단순히 기존 석사과정 재학 신분만으로 박사과정 단계의 입학 자격을 취득한 것이 아니다.<br><br>

        그러나 그러한 제도적 배경 속에서도 본인의 경로는 명확히 <strong>문화콘텐츠학</strong>을 중심으로 한 <strong>인문학 기반</strong>, <strong>이론 중심</strong>, <strong>연구 중심</strong>의 학술 경로에 속하였다. 따라서 이는 역사적으로 비교적 많이 존재하였던 <strong>재직자·실무자·비교적 연령대가 높은 학습자 중심의 수학 형태</strong>와도 구별되며, 보다 <strong>예술 중심</strong> 또는 <strong>실천 중심</strong>의 박사 경로와도 분명히 다르다.<br><br>

        본인은 박사과정 동안 학술논문 작성 및 발표, 학술대회 발표, 학술 프로젝트 참여 등 연구형 박사 수준의 엄격한 학문 훈련을 수행하였다. 따라서 학위명은 형식상 <strong>Doctor of Arts (D.A.)</strong>로 표기되어 있으나, 실제 양성과정과 학문적 요구 수준, 연구 성과의 측면에서 본 학위는 <strong>인문학 기반의 Ph.D. 상응 연구형 박사학위</strong>로 이해되어야 한다. 즉, 본인에게 수여된 D.A. 학위는 <strong>학문적 위상과 기능에 있어 Ph.D.와 동등한 효력을 갖는 박사학위</strong>로 보아야 하며, 전문실천형 또는 예술실천형 박사와 동일시되어서는 안 된다.
      </div>

      <div class="ml-tag">JA</div>
      <div class="ml-text">
        <strong>学術的立場および説明</strong><br>
        私は <strong>2016年</strong> に祥明大学学部へ入学して以来、<strong>2026年</strong> に博士学位を取得するまで、<strong>10年間</strong> にわたり文化コンテンツ学の領域を継続して研究してきた。<br><br>

        祥明大学は <strong>2016年以降</strong>、ソウル圏において <strong>文化芸術中心の総合大学</strong> としての性格を次第に強めており、<strong>ゲーム、アニメーション、音楽、舞踊、映画・映像、文化コンテンツ</strong> などの文化芸術系分野に特色を有してきた。しかし、そのような大学全体の傾向とは別に、私自身の学問的経路は一貫して <strong>人文学基盤</strong>・<strong>理論中心</strong>・<strong>研究中心</strong> の文化コンテンツ学に属していた。<br><br>

        学部では <strong>文化コンテンツ学学士</strong> の学位を取得し、<strong>韓日文化コンテンツ学</strong> を専攻した。大学院では <strong>グローバル文化コンテンツ学科 (Department of Global Culture Contents)</strong> に所属して研鑽を積んだ。学部・修士・博士の全過程を通じて、私の学問的基盤は一貫して <strong>文化コンテンツ学</strong> に置かれていた。<br><br>
   
私が大学院在籍時に所属していた<strong>グローバル文化コンテンツ学科</strong>は、2020年に祥明大学一般大学院に新設された学科であり、その制度的沿革は、祥明大学の旧<strong>特殊大学院・創意コンテンツ学科</strong>（韓国語原表記：<strong>특수대학원 창의콘텐츠학과</strong>）にまでさかのぼることができる。私は、同学科に<strong>外国籍学生として初めて入学し、かつ、外国籍学生として初めて博士の学位を取得した者</strong>でもある。<br><br>

設立から十年、あるいは数十年にわたる歴史を有する従来の学科と比較すると、同学科は設立から日が浅く、学科体系、教育・研究指導体制および学位授与制度が段階的に整備されていく過程にあり、既存の学科制度や歴史的沿革の影響も受けている。<br><br>

その前身にあたる<strong>特殊大学院</strong>は、主として<strong>在職者や社会人など、実務と並行して学ぶ大学院生</strong>を対象とする教育制度であり、一般大学院における全日制の学術研究者養成とは異なる制度的性格を有していた。また、原則として<strong>修士課程を中心に設置され、博士課程を設けない</strong>教育機関であった。<br><br>

私が所属した修士・博士段階の学科は、こうした旧制度の延長線上にあったため、<strong>旧学科制度の残存的制約と構造的問題</strong>を一定程度引き継いでおり、同時に<strong>芸術系・実技系の学生</strong>も多く受け入れていた。<br><br>

こうした旧特殊大学院から一般大学院の新設学科へと至る制度的沿革と、学科設立初期における発展の背景は、私の学位名称およびその制度上の特殊性を理解する上で、極めて重要である。このため、私に対する学位表記は、私自身の実際の研究訓練の性格そのものというより、<strong>旧制度と学位授与体系に由来する歴史的制約および過渡的残存</strong>を反映したものと理解されるべきである。<br><br>

特に強調すべき点は、私は外国籍の志願者を対象とする<strong>外国人特別選抜（외국인특별전형）</strong>および<strong>定員外募集（정원외）</strong>によって入学したのではなく、2020年に祥明大学一般大学院の<strong>一般選抜（일반전형）</strong>を通じて、<strong>定員内募集（정원내）</strong>の枠組みの下、韓国籍の志願者とともに競争選抜に参加し、同年9月にグローバル文化コンテンツ学科の修士課程に正式に入学したことである。<br><br>

私が受けた入学選抜手続きは、一般大学院における他の<strong>Ph.D.の学位を授与する研究型学科</strong>の学術選抜手続きと同一であった。正式な出願に先立ち、<strong>指導予定教員による事前選考と受入れ</strong>を経たうえで、<strong>研究計画書を含む出願書類の厳格な審査、指導予定教員による研究計画の審査、および正式な面接</strong>など、一連の正規の入学審査手続きを経て、最終的に入学資格を取得した。これは、書類審査のみで完結する選抜方式ではなく、他の研究型学科と同様の正式な学術選抜手続きであった。<br><br>

その後、<strong>修士・博士一貫課程</strong>への移行を申請した際にも、同様に正式な学術選抜および審査を受けた。具体的には、指導教員による研究計画の審査、関連する出願書類の審査および面接などの手続きを経て、所定の審査に合格した後、2022年3月に正式に修士・博士一貫課程へ移行した。したがって、私は修士課程への入学時と博士段階への進学時のいずれにおいても、正式な学術的資格審査および選抜を経ており、既存の修士課程における在籍資格のみによって博士段階への進学資格を取得したわけではない。<br><br>


        しかし、そのような制度的背景の中にあっても、私自身の経路は明確に <strong>文化コンテンツ学</strong> を中心とする <strong>人文学基盤</strong>・<strong>理論中心</strong>・<strong>研究中心</strong> の学術的養成過程に属していた。したがって、それは歴史的に比較的多く見られた <strong>在職者・実務家・比較的年齢層の高い学習者中心の履修形態</strong> とも区別され、また <strong>芸術実践中心</strong> あるいは <strong>専門実践中心</strong> の博士課程とも明確に異なる。<br><br>

        博士課程において私は、学術論文の執筆・発表、学会発表、学術プロジェクトへの参加など、研究型博士に相応する厳格な学術訓練を経て学位を取得した。したがって、学位名称は制度上形式的に <strong>Doctor of Arts (D.A.)</strong> と表記されているものの、実際の養成経路、学術的要求水準、および研究成果の観点から見れば、本学位は <strong>人文学基盤の Ph.D. 相当研究型博士学位</strong> と理解されるべきである。すなわち、私に授与された D.A. 学位は、<strong>学問的位階と機能において Ph.D. と同等の効力を有する博士学位</strong> と見なされるべきであり、専門職学位または芸術実践型博士学位として理解されるべきではない。
      </div>

      <div class="ml-tag">ZH</div>
      <div class="ml-text">
        <strong>学术定位与说明</strong><br>
        本人自 <strong>2016年</strong> 进入祥明大学本科起，至 <strong>2026年</strong> 博士学位取得为止，已在 <strong>文化内容学领域持续学习与研究整整10年</strong>。<br><br>

        祥明大学自 <strong>2016年以后</strong>，逐步发展为首尔圈内以 <strong>文化艺术</strong> 为鲜明特色的重要综合性高校之一，拥有 <strong>游戏、动漫、音乐、舞蹈、电影影像、文化内容</strong> 等文化艺术类优势专业与学科。然而，在这一整体文化艺术导向的学校背景之中，本人的学术路径始终明确属于以 <strong>文化内容学</strong> 为核心的 <strong>纯文科基础</strong>、<strong>理论主导</strong>、<strong>研究导向</strong> 路线。<br><br>

        本科阶段，本人取得 <strong>文化内容学学士</strong> 学位，专业为 <strong>韩日文化内容学</strong>；研究生阶段所属学科为 <strong>全球文化内容学科（Department of Global Culture Contents）</strong>。贯穿本科、硕士与博士全过程的学术基础，始终是 <strong>文化内容学（Cultural Content Studies）</strong>。<br><br>

       

本人研究生阶段所属学科具有明确的制度沿革与学科历史，其更早阶段可追溯至祥明大学原 <strong>特殊大学院创意内容学科</strong>（韩文原称：<strong>특수대학원 창의콘텐츠학과</strong>）。本人所属的 <strong>全球文化内容学科</strong> 为祥明大学一般大学院于2020年新设的学科（专业），本人亦为该学科 <strong>首位入学的外国籍学生，同时也是首位取得博士学位的外国籍学生</strong>。<br><br>

相较于已具有十年乃至数十年发展历史的传统学科，该学科设立时间较短，其学科体系、培养制度及学位授予机制仍处于逐步建设与完善的阶段，同时受到既有学科制度及历史沿革的影响。这一制度沿革与新设学科的发展背景，对于理解本人学位名称及其制度性特殊性尤为关键。<br><br>

原有的 <strong>特殊大学院</strong> 主要面向 <strong>在职学习者，即在职研究生，以及相对大龄学习者</strong> 群体，通常 <strong>并非全日制学制</strong>，且其制度上可授予的最高学位一般仅为 <strong>硕士学位</strong>。<br><br>


        正因如此，本人硕博阶段所属的学科在转入一般研究生院体系后，仍然保留了相当程度的 <strong>旧学科制度的残存限制与结构性问题</strong>，并同时吸纳了大量 <strong>艺术类、实践类背景学生</strong>。因此，本人所获学位在名称与授予形式上的特殊性，并不应被简单理解为本人培养路径本身的性质，而应理解为 <strong>旧制度、旧学科体系以及学位授予限制所遗留下来的历史性与过渡性结果</strong>。<br><br>
        
值得特别强调的是，本人并未通过面向外国籍申请者的<strong>外国人特别选拔（외국인특별전형）</strong>及<strong>定员外（정원외）</strong>招生渠道入学，而是于2020年通过祥明大学一般大学院的<strong>一般选拔（일반전형）</strong>，以<strong>定员内（정원내）</strong>招生方式，与韩国籍申请者共同参与竞争性选拔，最终于同年9月正式进入全球文化内容学科攻读硕士学位。<br><br>

本人的入学选拔程序与一般大学院其他授予<strong>Ph.D.学位的研究型学科</strong>所采用的学术选拔程序一致。在正式申请之前，本人首先经过<strong>指导教授的事先选拔与接收</strong>，随后接受包括<strong>研究计划书及相关申请材料的严格审查、指导教授对研究计划的审核，以及正式面试</strong>等一系列正规的入学审查程序，最终通过审查并取得入学资格。这一过程并非仅凭书面材料审查即可完成的选拔模式，而是与其他研究型学科相同的正式学术选拔程序。<br><br>

此后，本人在申请转入<strong>硕博连读课程</strong>时，同样经过正式的学术选拔与审查，包括指导教授对研究计划的审核、相关申请材料审查及面试等程序，并在通过相应考核后，于2022年3月正式转入硕博连读课程。因此，本人无论在硕士阶段入学还是博士阶段升学时，均接受了正式的学术资格审查与选拔，并非仅凭既有硕士学籍直接取得博士阶段的入学资格。<br><br>

        然而，即便处于这样的制度背景之下，本人自身的培养路径依然明确属于以 <strong>文化内容学</strong> 为核心的 <strong>纯文科基础</strong>、<strong>理论主导</strong>、<strong>研究导向</strong> 的学术培养路线。这一路径不仅区别于该领域历史上较为常见的 <strong>在职、实务型以及相对大龄修学模式</strong>，也与 <strong>艺术主导</strong> 或 <strong>实践主导</strong> 的博士路径有本质不同。<br><br>

        在博士培养过程中，本人完成了严格的学术论文撰写与发表、学术会议发表、学术项目参与等系统性研究训练。尽管由于学科整体设置与学位授予体制的历史性原因，学位证书形式上标注为 <strong>Doctor of Arts (D.A.)</strong>，但就实际培养路径、学术要求与研究成果而言，本人所获学位应被理解为 <strong>以人文学训练为基础、等同于 Ph.D. 层级的学术研究型博士学位</strong>。也就是说，本人所获 D.A. 学位在 <strong>学术层级、制度功能与博士资格效力</strong> 上，应视作与 <strong>Ph.D. 具有同等效力</strong> 的博士学位，而不应被视为专业实践型或艺术实践型博士学位。
      </div>
    </div>
  </details>
</div>


<hr />

## News

<div class="ap-updates-card">
  <div class="ap-updates-meta">
    <span class="ap-badge">Mar 2026</span>
  </div>

  <p class="ap-updates-main">
    <strong>Postdoctoral Researcher(Non-full-time，Affiliated)</strong><br>
    <strong>Institute of K-Culture Creative Contents Research & Development</strong><br>
    <strong>Sangmyung University, Seoul, South Korea</strong>
  </p>

  <div class="ap-updates-sub">
    <details>
      <summary>Multilingual</summary>

      <div class="ml-grid">
        <div class="ml-tag">KR</div>
        <div class="ml-text">
          상명대학교 <strong>K-Culture창의콘텐츠연구소</strong><br>
          <strong>박사후 연구원(비전임 · 연구 협력)</strong>
        </div>

        <div class="ml-tag">JA</div>
        <div class="ml-text">
          祥明大学（サンミョン大学） <strong>K-Culture創意コンテンツ研究所</strong><br>
          <strong>ポストドクトラル研究員(非常勤・研究協力)</strong>
        </div>

        <div class="ml-tag">ZH</div>
        <div class="ml-text">
          韩国祥明大学 <strong>K-文化创意内容研究所</strong><br>
          <strong>博士后研究员(非全职 · 合作研究)</strong>
        </div>
      </div>
    </details>
  </div>

</div>  <!-- ✅ 关键：补上 ap-updates-card 的关闭标签 -->


### Practice-based Research in ACG and Cosplay Culture

<div class="ap-updates-card">
  <div class="ap-updates-meta">
    <span class="ap-badge">Apr 2026–Present</span>
  </div>

  <p class="ap-updates-main">
    <strong>Ongoing Cosplay Practice and ACG Cultural Content Production</strong><br>
    Conducting sustained cosplay practice and ACG-related cultural content production in China, with Bilibili serving as the primary platform for publication and audience engagement. As Bilibili has also been a central object of my previous academic research, this practice further connects platform-based cultural production with ongoing practice-based research.
  </p>

</div>


<div class="ap-updates-card">
  <div class="ap-updates-meta">
    <span class="ap-badge">Apr 2026–Present</span>
  </div>

  <p class="ap-updates-main">
    <strong>Ongoing Cosplay Field Practice and Visual Production</strong><br>
    Continued a series of offline cosplay shoots, character-based visual productions, and participation in ACG-related cultural activities across China.<br><br>

    <strong>Jul 2026 — 6th Jinling Youth Culture Expo</strong><br>
    Participated in the 6th Jinling Youth Culture Expo in Nanjing, Jiangsu, China, as part of ongoing cosplay and field-based cultural practice.<br><br>

    <strong>Aug 2026 — 16th ICG Anime & Game Expo</strong><br>
    Participated in the 16th ICG Anime & Game Expo in Shanghai, China, continuing cosplay practice and on-site engagement with ACG and fan cultures.<br><br>

    <strong>Oct 2026 — 7th Jinling Youth Culture and Arts Expo</strong><br>
    Participation in the 7th Jinling Youth Culture and Arts Expo in Nanjing, Jiangsu, China.<br><br>

    <strong>Oct 2026 — ComicQuest 5.0</strong><br>
    Participation in ComicQuest 5.0, the 5th comprehensive exhibition for anime art creation and doujin cultural exchange, in Shanghai, China.

    <br><br>

<strong>Nov 2026 — Zenless Zone Zero 2026 FES</strong><br>
Participation in Zenless Zone Zero 2026 FES (Boo-tiful Dreams Carnival) in Hangzhou, Zhejiang, China, as part of ongoing engagement with ACG and fan cultures.

<br><br>

<em style="color: #888;">
  Ongoing cultural practice — further activities to be documented.
</em>
  </p>

</div>


### Selected Milestones in Practice-based Research

<div class="ap-updates-card">
  <div class="ap-updates-meta">
    <span class="ap-badge">Sep 2026</span>
  </div>

  <p class="ap-updates-main">
    <strong>Bilibili Channel Surpassed 10,000 Followers and Received Platform Support</strong><br>
    My Bilibili channel surpassed 10,000 followers in early September 2026 and received an official milestone certificate from Bilibili. During this period, the channel also began receiving increased platform-level creator support, including content promotion, activity-based rewards, creator incentives, and direct communication through official Bilibili creator channels. This growing platform engagement further strengthens Bilibili's role as both the primary venue for my cosplay and ACG-related cultural production and an important site of ongoing practice-based research.
  </p>

</div>

<hr />

## Research Profile

I received my Doctor of Arts (D.A.) in Cultural Content from the Department of Global Culture Contents at Sangmyung University, Korea.

My primary field of research is Cultural Content Studies, with cultural hybridity serving as a central theoretical framework for my research. My work focuses particularly on Two-Dimensional (Nijigen) Culture and ACG (Animation, Comics, and Games) Culture, with related interests in Japanese subculture and otaku culture.

Within the socio-cultural context of East Asia and the contemporary new media environment, my research examines the interactions between subcultural and mainstream cultural formations, as well as processes of cultural circulation, cultural export, and reverse cultural flows. Particular attention is given to processes of cultural transition and transformation, including globalization, glocalization, and hybridization.

From the perspective of cultural content re-creation and the reconstruction of meaning, I conduct in-depth analyses and interpretations of cultural commodities and media content, with particular attention to how cultural meanings are produced, transformed, and reconfigured across different social and media contexts.

---

<details>
  <summary><strong>연구 분야</strong></summary>

  <div class="lang-ko">
    <p>
      본인은 한국 상명대학교 글로벌문화콘텐츠학과 문화콘텐츠 전공에서 박사학위를 취득하였다.
      주요 연구분야는 문화콘텐츠학이며, 문화혼종 이론 및 그 관점을 연구의 핵심 이론적 프레임으로 설정한다.
      연구방향은 2차원 문화와 ACG(애니메이션·만화·게임) 문화를 핵심 연구 대상으로 하며, 일본 서브컬쳐와 오타쿠 문화 등 관련 문화영역에도 지속적으로 주목한다.
    </p>

    <p>
      동아시아 사회적 맥락과 현대 뉴미디어 시대의 환경 속에서,
      서브컬쳐와 주류문화 간의 융합 및 상호작용 관계에 주목하고,
      문화콘텐츠의 문화적 수출과 역수출 현상 및 문화적 순환 과정을 분석한다.
      또한 글로벌화, 글로컬라이제이션, 혼종화 등 문화의 이행과 전환, 변형 과정을 분석한다.
    </p>

    <p>
      문화혼종 이론 및 그 관점에 기반하여,
      문화콘텐츠 재창조와 의미 재구성의 관점에서
      문화상품 및 미디어 콘텐츠를 심층적으로 분석하고 해석하며,
      서로 다른 사회적·미디어적 맥락 속에서 문화적 의미가 어떻게 생산되고 변형되며 재구성되는지를 탐구한다.
    </p>
  </div>
</details>

---

<details>
  <summary><strong>研究分野</strong></summary>

  <div class="lang-ja">
    <p>
      本人は韓国・祥明大学グローバル文化コンテンツ学科文化コンテンツ学専攻にて博士号を取得した。
      主な研究分野は文化コンテンツ学であり、文化的な混種に関する理論およびその見解を研究の中核的な理論枠組として位置づける。
      研究方向は二次元文化およびACG（アニメーション・漫画・ゲーム）文化を中核的な研究対象とし、日本のサブカルチャー、御宅文化などの関連文化領域にも継続的に注目する。
    </p>

    <p>
      東アジアの社会的文脈および現代のニューメディア時代の背景のもとで、
      亜文化と主流文化のあいだの融合および相互作用の関係に注目し、
      文化内容の文化的輸出および文化的逆輸出の現象、ならびに文化的循環の過程を分析する。
      さらに、グローバル化、グローカリゼーション、混種化など、文化の移行と転化、変容の過程を分析する。
    </p>

    <p>
      文化的な混種に関する理論およびその見解に基づき、
      文化内容の再創造と意味重構の観点から、
      文化商品および媒体内容を深層的に分析・解釈するとともに、
      異なる社会的・メディア的文脈のなかで文化的意味がどのように生成され、変容し、再構成されるのかを考察する。
    </p>
  </div>
</details>

---

<details>
  <summary><strong>研究领域</strong></summary>

  <div class="lang-zh">
    <p>
      本人毕业于韩国祥明大学全球文化内容学科文化内容学专业，并取得博士学位。
      主要研究领域为文化内容学，并以文化混种理论及其观点作为研究的核心理论框架，
      研究方向以二次元文化与ACG（动画·漫画·游戏）文化为核心研究对象，同时持续关注日本亚文化、御宅文化等相关文化领域。
    </p>

    <p>
      在东亚社会语境与当代新媒体时代背景下，
      重点关注亚文化与主流文化之间的融合及互动关系，
      以及文化内容的文化输出与文化逆输出现象和文化流通过程，
      并分析全球化、全球本土化与混种化等文化迁移、转化与变形过程。
    </p>

    <p>
      基于文化混种理论，
      从文化内容再创造与意义重构的角度出发，
      对文化商品及媒体内容进行深入的分析与诠释，
      并探讨文化意义如何在不同社会与媒体语境中被生产、转化与重新建构。
    </p>
  </div>
</details>

---

## Research Background

My research background is rooted in long-term engagement with Japanese Two-Dimensional (Nijigen) Culture and ACG (Animation, Comics, and Games) Culture, as well as sustained academic interest in their circulation and transformation across East Asia. This long-term engagement gradually developed into a broader interest in how cultural contents originating within particular cultural contexts are received, reinterpreted, and re-created as they move across national, social, and media boundaries, especially within contemporary Chinese digital media environments.

Rather than understanding culture as a one-way flow from dominant cultural centers to peripheral regions, I approach cultural circulation as a dynamic and bidirectional process involving reception, adaptation, negotiation, conflict, and re-creation. Through these processes, cultural elements may acquire new meanings and forms within different local contexts. This perspective led me to adopt cultural hybridity as a central theoretical framework for examining the movement, transformation, and reconstruction of cultural contents.

Building on Homi K. Bhabha’s theory of cultural hybridity, I further argue that Two-Dimensional (Nijigen) Culture and ACG Culture can be reconstructed and reinterpreted in ways that enable them to function as cultural bridges linking subcultural formations with popular and traditional cultures. Within this extended theoretical framework, Two-Dimensional Culture, as well as other forms of “subculture” positioned in contrast to mainstream culture, may be incorporated into mainstream cultural formations and transformed through processes of hybridization. Through this process, previously distinct cultural elements can be recombined and endowed with new cultural attributes and meanings, gradually forming a new “third culture” that differs from, yet emerges out of, the cultural formations from which it originated.

A major focus of my research has been the Chinese video-sharing platform Bilibili, which provides a particularly significant site for observing these processes. Emerging from a cultural environment deeply influenced by Japanese ACG and subcultural practices, Bilibili has developed into a major Chinese digital platform where Japanese subcultural elements, local youth cultures, mainstream cultural expressions, and platform-based participatory practices continuously intersect and interact. My research therefore examines Bilibili not simply as a media platform, but as a cultural space in which imported cultural elements are localized, hybridized, re-created, and increasingly incorporated into broader cultural formations.

Building on this research trajectory, I also examine the changing position of Chinese cultural contents within contemporary global cultural circulation. In particular, the international expansion of Chinese digital games, animation, and other ACG-related cultural contents since 2020 has drawn my attention to increasingly complex and multidirectional cultural flows in East Asia. My broader research seeks to understand how cultural contents move between subcultural and mainstream contexts, how their meanings and identities are reconstructed through transnational circulation, and how globalization, platformization, and participatory media practices contribute to the continuing transformation of contemporary East Asian cultural environments.

---

## Publications

### Journal Articles

- **Peng, Yuanjun(팽원균)**, & Cho, Kyuheon(조규헌).  
  (2024).  
  문화혼종성 관점에서 본 중국 동영상 플랫폼 비리비리(bilibili)에 관한 고찰: 세배기(拜年紀)를 중심으로.  

  > *A Study of the Chinese Video Platform Bilibili from the Perspective of Cultural Hybridity: Focusing on “Pay New Year's call period” (Lunar New Year Gala)*  

  > *文化的な混種性の観点からみた中国動画プラットフォームBilibiliに関する考察――  
  > 「拜年紀（Bainianji）」を中心に――*  

  > *文化混种性观点下的中国视频平台哔哩哔哩（bilibili）考察——以“拜年纪”为中心*  

  *The Journal of Foreign Studies*, Foreign Studies Institute.  
  DOI: <a href="https://doi.org/10.15755/jfs.2024..70.613" target="_blank" rel="noopener noreferrer">https://doi.org/10.15755/jfs.2024..70.613</a>

---

### Conference Proceedings

- **Peng, Yuanjun(팽원균)**.  
  (2024).  
  문화혼종성 관점에서 본 중국 동영상 플랫폼 비리비리(bilibili)에 관한 고찰: 세배기(拜年紀)를 중심으로.  

  > *A Study of the Chinese Video Platform Bilibili from the Perspective of Cultural Hybridity: Focusing on “Pay New Year's call period” (Lunar New Year Gala)*  

  > *文化的な混種性の観点からみた中国動画プラットフォームBilibiliに関する考察――  
  > 「拜年紀（Bainianji）」を中心に――*  

  > *文化混种性观点下的中国视频平台哔哩哔哩（bilibili）考察——以“拜年纪”为中心*  

  *Proceedings of the Global Cultural Contents Conference*,  
  Global Cultural Contents Society, Vol. 2024, No. 8.  
  Available at: <a href="https://www.riss.kr/link?id=A109225174" target="_blank" rel="noopener noreferrer">https://www.riss.kr/link?id=A109225174</a>

- **Peng, Yuanjun(팽원균)**.  
  (2022).  
  중국 동영상 플랫폼 비리비리(bilibili)와 ACG/2차원 문화의 관계성 고찰.  

  > *A Study on the Relationship between the Chinese Video Platform Bilibili and  
  > ACG / SubCulture*  

  > *中国動画プラットフォームBilibiliとACG／二次元文化の関係性に関する考察*  

  > *中国视频平台哔哩哔哩（bilibili）与 ACG／二次元文化关系的考察*  

  *Proceedings of the Korean Cultural Contents Joint Academic Conference*.

  📄 <a href="/assets/pdf/2022_Korean_Cultural_Contents_Conference_Poster.pdf" target="_blank">Conference Poster (PDF)</a>  

  Academic poster presented at the conference.
- **Doctoral Dissertation**  
  (2026).  
  Sangmyung University, Graduate School, Seoul, South Korea.  
  Available at: <a href="https://smulib.dcollection.net/srch/srchDetail/200000955978" target="_blank" rel="noopener noreferrer">https://smulib.dcollection.net/srch/srchDetail/200000955978</a>

  중국 동영상 플랫폼 비리비리(bilibili) 세배기(拜年紀) 형성의 문화적 함의에 대한 연구  
  – 일본 서브컬쳐의 수용에서 중국 주류문화로의 이행까지 –

  > *A Study on the Cultural Implications of the Formation of the Bilibili's Lunar New Year Gala on Chinese Video Platform*  
  > *– From the acceptance of Japanese subculture to the transition into Chinese mainstream culture –*

  > *中国動画プラットフォームBilibiliにおける「拜年紀（Lunar New Year Gala）」形成の文化的含意に関する研究*  
  > *— 日本サブカルチャーの受容から中国主流文化への移行まで —*

  > *中国视频平台哔哩哔哩（bilibili）“拜年纪”形成的文化含意研究*  
  > *—— 从日本亚文化的受容到中国主流文化的移行 ——*
 
---

## Education

- **Doctor of Arts**  
  Graduate School (Humanities and Social Sciences), Sangmyung University, Seoul, South Korea  
  Department of Global Culture Contents  
  *Major: Cultural Contents*  
  *(Initially admitted to the master's program and transferred to the Integrated Master's and Doctoral Course in March 2022)*  
  (Mar 2022 – Feb 2026)

- **Master's Program in Global Culture Contents**  
  Graduate School (Humanities and Social Sciences), Sangmyung University, Seoul, South Korea  
  *(Transferred to the Integrated Master's and Doctoral Course in March 2022)*  
  (Sep 2020 – Feb 2022)

- **Bachelor of Cultural Content**  
  School of Humanities and Cultural Contents, Sangmyung University, Seoul, South Korea  
  Department of Korea-Japan Cultural Content  
  (Sep 2016 – Aug 2020)
  
---

## Language Proficiency

- **Chinese (Mandarin)**: Native speaker.

- **Korean**: Near-native professional proficiency.  
  TOPIK Level 6; over 12 years of academic study and daily life experience in Korea,  
  with extensive use in academic research, conference presentations, and institutional communication.

- **Japanese**: Advanced listening comprehension with over 20 years of continuous exposure  
  to Japanese ACG and popular culture.  
  Formal proficiency certification currently at JLPT N5; continuing systematic language training.
  
---

## Academic Service & Leadership

- **Teaching Assistant**,  
  Office of External Affairs – International Student Services Team,  
  Sangmyung University (Sep 2020 – Feb 2021)

- **Teaching Assistant**,  
  Graduate School Academic Affairs Division,  
  Sangmyung University (Mar 2021 – Feb 2023)

- **International Student Representative**,  
  Department of Korean–Japanese Cultural Contents,  
  Sangmyung University (Mar 2018 – Feb 2019)

- **Chinese International Student Representative**,  
  Department of Korean–Japanese Cultural Contents,  
  Sangmyung University (Mar 2019 – Aug 2020)

- **Team Leader & Chief Coordinator**,  
  International Student Representative Group,  
  Creative Convergence Success Conference,  
  Sangmyung University (March 2019 – June 2019).  
  Led and coordinated a representative team participating in the university-wide  
  creative contents exhibition competition on behalf of the department.

- **Director**,  
  Sangmyung University Chinese Students and Scholars Association (SMUCSSA),  
  affiliated with the Education Section, 
  of the Embassy of the People’s Republic of China in the Republic of Korea
  (Mar 2021 – Jun 2021)

- **President (6th Term)**,  
  Sangmyung University Chinese Students and Scholars Association (SMUCSSA),  
  affiliated with the Education Section, 
  of the Embassy of the People’s Republic of China in the Republic of Korea  
  (Jul 2021 – May 2022)  
  *(Official election announcement: <a href="https://mp.weixin.qq.com/s/Ym-ubGgLLlgHEIrR4BSEDQ" target="_blank" rel="noopener noreferrer">https://mp.weixin.qq.com/s/Ym-ubGgLLlgHEIrR4BSEDQ</a>)*

\*Following the transition into doctoral studies in March 2022 and increasing academic commitments, voluntarily stepped down from the presidential role. Subsequently facilitated a structured leadership transition by formally endorsing the Secretary-General—whom I had previously mentored—as the succeeding President, while continuing to support the association in a Vice Presidential and advisory capacity until mid-2025, fully concluding involvement upon the graduation of the 7th-term President.*<br>
*(Official election announcement(7th-term)：<a href="https://mp.weixin.qq.com/s/AtlP3RDXTQEWRYuK_CGzxg" target="_blank" rel="noopener noreferrer">https://mp.weixin.qq.com/s/AtlP3RDXTQEWRYuK_CGzxg</a>)*.  

**Summary:** Demonstrated progressive leadership development, academic service experience, organizational management, and cross-cultural coordination within university and official educational frameworks.

---

## Awards & Honors

- **Conference Presentation Award**,  
  Academic Festival, Department of Korean-Japanese Cultural Contents,  
  Sangmyung University (December 2019).

- **Conference Presentation Award**,  
  Korean Cultural Contents Joint Academic Conference  
  (June 2022).

- **Conference Presentation Award**,  
  Summer Conference of the Global Cultural Contents Society  
  (August 2024).

## Projects & Research Activities

- **Book Chapter Contributor**.  
  *코로나 체인지* (Corona Change).  
  Lettre Publishing, January 15, 2021.  
  ISBN: 9791197230219.  
 <a href="https://www.yes24.com/Product/Goods/96836878" target="_blank" rel="noopener noreferrer">https://www.yes24.com/Product/Goods/96836878</a>

- **Book Chapter Contributor**.  
  *문화, 콘텐츠에 빠지다* (Immersed in Culture and Contents).  
  Lettre Publishing, December 30, 2021.  
  ISBN: 9791197230233.  
  <a href="https://www.yes24.com/Product/Goods/105894052" target="_blank" rel="noopener noreferrer">https://www.yes24.com/Product/Goods/105894052</a>

- **Book Chapter Contributor**.  
  *한류와 문화콘텐츠: 한류를 보는 다양한 시선들*  
  (Hallyu and Cultural Contents: Diverse Perspectives on Hallyu).  
  Lettre Publishing, February 6, 2023.  
  ISBN: 9791197230264.  
  <a href="https://www.yes24.com/Product/Goods/117303953" target="_blank" rel="noopener noreferrer">https://www.yes24.com/Product/Goods/117303953</a>

- **Practice-based Research in Japanese Subculture and ACG Media**.  
  Conducted sustained cultural practice through both virtual performance and cosplay,  
  including long-term activity on Bilibili as a virtual streamer (V-Tuber) and the production of cosplay works based on Japanese ACG characters and media.  
  Related practices include virtual performances, Japanese anime song covers, character-based visual representation, and participation in cosplay culture and events.  
  These practices functioned as research-in-action, enabling in-depth, experiential analysis of  
  Japanese subcultural aesthetics, virtual and character-based identity construction, audience participation,  
  embodied representation, fan practices, and platform-mediated cultural interaction within contemporary East Asian subcultures.  
  *(Bilibili channel: <a href="https://space.bilibili.com/103596519" target="_blank" rel="noopener noreferrer">https://space.bilibili.com/103596519</a>)*

---

## Public Engagement & Media

- **Practice-based Research and Creative Activity in Japanese Subculture and ACG Media.**  
  Continuously engaged in practice-based research centered on Japanese subculture and ACG-related media practice. Through sustained creative activity on the Chinese video platform Bilibili and continued participation in cosplay practice, cultural production is approached not as a supplementary interest, but as a methodological site where cultural meaning, identity, embodiment, and affective experience are explored through virtual performance, anime-song covers, media production, character-based representation, and cosplay activity.  
  *(Bilibili: <a href="https://space.bilibili.com/103596519" target="_blank" rel="noopener noreferrer">https://space.bilibili.com/103596519</a>)*

- **Public Cultural Communication through Digital Media (Overseas Perspective).**  
  Operated a China-oriented overseas cultural communication account on Sina Weibo with official *Orange V* verification, with follower count peaking at approximately **129,000** during its active period (September 2014 – December 2022). The account primarily introduced everyday life in Korea to China-based audiences, including food culture, lifestyle practices, and local social trends. Following shifts in platform dynamics and the discontinuation of account operation, content dissemination gradually expanded to emerging platforms such as Rednote, while the account’s follower count later declined significantly.  
  *(Weibo profile: <a href="https://weibo.com/u/1202236810" target="_blank" rel="noopener noreferrer">https://weibo.com/u/1202236810</a>)*

- **Editorial Experience in Public Digital Media.**  
  Served as an editorial contributor for a WeChat public account specializing in Korean food culture (August 2017 – December 2017).

---

## Personal Values & Academic Disposition

Through more than twelve years of academic study and everyday life in Korea,  
I have cultivated strong perseverance, ethical self-discipline, and a respectful attitude  
toward others. I value kindness, patience, and integrity as fundamental principles  
guiding both my academic work and interpersonal relationships.  
Careful attention to detail, a cautious yet forward-looking mindset, and a strong sense  
of responsibility constitute the foundation of my academic disposition.

A defining feature of my academic life has been a long-standing commitment to discipline  
and reliability. From early education through doctoral training, I have consistently  
maintained rigorous personal standards regarding time management and task completion,  
approaching academic responsibilities with punctuality, preparedness, and respect  
for institutional schedules. I regard timely engagement and conscientious execution  
not as exceptional qualities, but as essential conditions for sustaining trust  
within academic and organizational environments.

An important formative experience occurred during my late adolescence.  
At the age of seventeen, I successfully achieved a substantial and sustained physical  
transformation, reducing my body weight from approximately 100 kilograms to 70 kilograms  
within a limited period, and maintaining regular physical training, healthy routines,  
and disciplined daily habits thereafter. This experience reinforced my understanding of  
long-term commitment, self-regulation, and consistency as foundational principles applicable  
not only to personal well-being, but also to academic research and professional life.

In addition, my experience of more than two years as a trainee within the Korean  
entertainment industry has shaped my sensitivity to cultural production systems,  
aesthetic standards, and the operational dynamics of the creative industries.  
This background has contributed to my sustained interest in popular culture, fashion,  
and entertainment as structured cultural fields rather than purely expressive domains.

Extended periods of independent living abroad have strengthened my capacity to confront  
challenges autonomously and to respond to uncertainty with composure and resilience.  
Combined with a reflective, inward-oriented, and meaning-driven personal disposition—  
often associated with the INFJ personality profile—I approach problems by seeking  
their underlying structures rather than surface phenomena. This orientation has fostered  
a habit of analytical depth, anticipatory thinking, and long-term planning.

Overall, I consider academic work to be grounded not only in intellectual ability,  
but also in character, consistency, and responsibility. These values shape my approach  
to research, collaboration, and engagement within both academic and cultural contexts.

  </main>
</div>
