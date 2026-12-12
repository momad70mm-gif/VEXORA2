<!doctype html>
<html lang="ar" dir="rtl" style="--bg: #070b14; --panel: #101a2b; --panel2: #0c1422; --blue: #1688ff; --cyan: #39c6ff; --text: #f4f8ff; --muted: #9aabc3; --line: #22334c;"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d19">
<title>VEXORA | منتجات رقمية</title>
<style>
:root{--bg:#070b14;--panel:#101a2b;--panel2:#0c1422;--blue:#1688ff;--cyan:#39c6ff;--text:#f4f8ff;--muted:#9aabc3;--line:#22334c}
*{box-sizing:border-box}
html{scroll-behavior:smooth;overflow-x:hidden}
body{margin:0;overflow-x:hidden;background:radial-gradient(circle at 80% -10%,color-mix(in srgb,var(--blue) 28%,transparent) 0,transparent 38%),var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Tahoma,Arial,sans-serif}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
.wrap{width:min(1160px,92%);margin:auto}

header{position:sticky;top:0;z-index:20;background:color-mix(in srgb,var(--bg) 92%,transparent);border-bottom:1px solid var(--line);backdrop-filter:blur(12px)}
.nav{min-height:72px;display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;padding:8px 0}
.logo{font-size:clamp(20px,3vw,25px);font-weight:900;letter-spacing:2px;cursor:pointer;flex-shrink:0}
.logo span{color:var(--cyan)}
nav{display:flex;align-items:center;gap:4px;flex-wrap:wrap}
nav a{color:var(--muted);text-decoration:none;padding:6px 10px;border-radius:8px;font-size:14px;font-weight:600;transition:.2s}
nav a:hover{color:var(--text);background:color-mix(in srgb,var(--panel) 80%,transparent)}
.header-actions{display:flex;align-items:center;gap:8px;flex-shrink:0}

.btn{border:0;border-radius:12px;padding:11px 17px;color:#fff;background:linear-gradient(120deg,var(--blue),color-mix(in srgb,var(--blue) 60%,#000));font-weight:750;box-shadow:0 8px 24px color-mix(in srgb,var(--blue) 28%,transparent);transition:0.2s;display:inline-flex;align-items:center;justify-content:center;gap:6px}
.btn:hover{filter:brightness(1.12);transform:translateY(-1px)}
.btn.secondary{background:var(--panel);box-shadow:none;border:1px solid var(--line);color:var(--text)}
.btn.danger{background:#a83242;box-shadow:none;color:#fff}
.btn.success{background:#0d9488;box-shadow:none;color:#fff}

.hero{min-height:calc(100vh - 74px);display:flex;flex-direction:column;align-items:center;justify-content:center;padding:42px 0;text-align:center;position:relative}
.hero-glow{position:absolute;width:min(560px,92vw);height:320px;background:radial-gradient(circle,color-mix(in srgb,var(--blue) 22%,transparent) 0%,transparent 70%);pointer-events:none;z-index:-1}
.eyebrow{color:var(--cyan);font-weight:800;letter-spacing:2.5px;font-size:clamp(11px,1.5vw,13px);background:color-mix(in srgb,var(--panel) 85%,var(--blue) 15%);border:1px solid var(--line);padding:6px 16px;border-radius:99px;display:inline-block}
.hero h1{font-size:clamp(32px,6.5vw,64px);line-height:1.15;margin:18px 0 14px;font-weight:900}
.hero h1 span{background:linear-gradient(90deg,var(--cyan),var(--blue));-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.hero p{color:var(--muted);max-width:620px;margin:0 auto 28px;line-height:1.85;font-size:clamp(14.5px,2vw,17px)}
.hero-cta-row{display:flex;align-items:center;justify-content:center;gap:14px;flex-wrap:wrap;width:100%}
.btn-hero{padding:15px 32px;font-size:clamp(15px,2vw,17px);border-radius:15px;box-shadow:0 10px 30px color-mix(in srgb,var(--blue) 35%,transparent)}
.stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;width:100%;max-width:860px;margin-top:34px}
.stat{background:linear-gradient(145deg,var(--panel),var(--panel2));border:1px solid var(--line);padding:12px 14px;border-radius:14px;color:var(--text);font-size:13.5px;font-weight:600;display:flex;align-items:center;justify-content:center;gap:7px;box-shadow:0 6px 20px #0004}
.stat.visitors{border-color:var(--cyan);background:linear-gradient(145deg,color-mix(in srgb,var(--panel) 75%,var(--blue) 25%),var(--panel2));color:var(--cyan);padding:14px 20px;border-radius:15px;font-size:15px;width:auto}

.store-content{display:none;animation:rise .45s ease both}
.store-content.active{display:block}
.section{padding:44px 0 60px}
.section-head{display:flex;align-items:flex-end;justify-content:space-between;gap:15px;margin-bottom:24px;flex-wrap:wrap}
.section h2{font-size:clamp(22px,3.5vw,30px);margin:0}
.section-head p{color:var(--muted);margin:7px 0 0;font-size:14px}

.toolbar{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:24px;align-items:center}
.toolbar input{flex:1;min-width:220px}
.category-select{max-width:220px;width:100%}
.field{width:100%;padding:12px 14px;background:var(--panel2);border:1px solid var(--line);border-radius:11px;color:var(--text);outline:none;transition:.2s}
.field:focus{border-color:var(--blue);box-shadow:0 0 0 3px color-mix(in srgb,var(--blue) 20%,transparent)}

.grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:22px;align-items:stretch}
.product{background:linear-gradient(160deg,var(--panel),var(--panel2));border:1px solid var(--line);border-radius:18px;overflow:hidden;transition:.28s ease;animation:rise .5s both;display:flex;flex-direction:column;height:100%}
.product:hover{transform:translateY(-5px);border-color:var(--cyan);box-shadow:0 18px 38px #0006}
.img-box{width:100%;aspect-ratio:16/10;background:var(--panel2);overflow:hidden;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:center;cursor:zoom-in;position:relative}
.img-zoom-hint{position:absolute;bottom:8px;left:8px;background:color-mix(in srgb,var(--bg) 85%,transparent);color:var(--text);font-size:11px;padding:4px 9px;border-radius:8px;border:1px solid var(--line);opacity:0;transition:.2s;pointer-events:none}
.img-box:hover .img-zoom-hint{opacity:1}
.product img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .35s ease}
.product:hover img{transform:scale(1.04)}
.product-body{padding:18px;display:flex;flex-direction:column;flex:1}
.tag{align-self:flex-start;color:var(--cyan);background:color-mix(in srgb,var(--panel) 75%,var(--blue) 25%);border:1px solid var(--line);padding:4px 10px;border-radius:20px;font-size:11.5px;font-weight:600}
.product h3{margin:11px 0 7px;font-size:18px;line-height:1.4;cursor:pointer}
.product h3:hover{color:var(--cyan)}
.desc{color:var(--muted);font-size:13.5px;line-height:1.75;flex:1;margin-bottom:14px}
.price-row{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;padding-top:12px;border-top:1px solid var(--line);margin-top:auto}
.price{font-size:19px;font-weight:900;color:var(--cyan)}
.card-actions{display:flex;gap:7px;flex-wrap:wrap}
.empty{grid-column:1/-1;text-align:center;padding:44px;border:1px dashed var(--line);border-radius:16px;color:var(--muted)}

.pd-modal{width:min(760px,100%);background:var(--panel2);border:1px solid var(--line);border-radius:22px;overflow:hidden;padding:0}
.pd-img-stage{background:radial-gradient(circle at center,var(--panel) 0%,var(--bg) 100%);padding:18px;display:flex;align-items:center;justify-content:center;border-bottom:1px solid var(--line);position:relative;min-height:260px;max-height:56vh;overflow:auto}
.pd-img-stage img{max-width:100%;max-height:50vh;object-fit:contain;border-radius:12px;box-shadow:0 12px 35px #0008;transition:transform .25s ease;cursor:zoom-in}
.pd-img-stage img.zoomed{transform:scale(1.65);cursor:zoom-out;transform-origin:center center}
.pd-close{position:absolute;top:14px;left:14px;width:38px;height:38px;border-radius:50%;background:var(--panel);border:1px solid var(--line);color:var(--text);font-size:22px;display:flex;align-items:center;justify-content:center;z-index:2}
.pd-close:hover{border-color:var(--cyan);color:var(--cyan)}
.pd-zoom-tip{position:absolute;bottom:10px;right:14px;background:color-mix(in srgb,var(--panel) 85%,transparent);border:1px solid var(--line);color:var(--muted);font-size:11.5px;padding:4px 10px;border-radius:99px;pointer-events:none}
.pd-info{padding:20px 22px 24px}
.pd-top{display:flex;align-items:flex-start;justify-content:space-between;gap:14px;flex-wrap:wrap;margin-bottom:14px}
.pd-title{font-size:clamp(19px,3vw,24px);font-weight:900;margin:8px 0 0;line-height:1.35}
.pd-price-box{background:var(--panel);border:1px solid var(--line);padding:10px 18px;border-radius:14px;font-size:clamp(18px,2.5vw,22px);font-weight:900;color:var(--cyan);white-space:nowrap}
.pd-details-box{background:var(--bg);border:1px solid var(--line);border-radius:14px;padding:15px 17px;margin-top:14px}
.pd-details-label{font-size:13px;font-weight:800;color:var(--cyan);margin-bottom:8px;display:flex;align-items:center;gap:6px}
.pd-details-text{color:var(--text);font-size:14.5px;line-height:1.9;white-space:pre-line;margin:0}

footer{border-top:1px solid var(--line);padding:24px 0;color:var(--muted);font-size:13px}
.foot{display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap}
.overlay{position:fixed;inset:0;background:#000b;z-index:40;display:none;align-items:center;justify-content:center;padding:14px}
.modal{width:min(780px,100%);max-height:90vh;overflow:auto;background:var(--panel2);border:1px solid var(--line);border-radius:18px;padding:20px;box-shadow:0 25px 80px #0009;color:var(--text)}
.modal h2{margin:0 0 15px}
.formgrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.full{grid-column:1/-1}
.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:15px}
.preview{width:100%;max-height:180px;object-fit:contain;border-radius:10px;background:var(--bg);margin-top:10px;display:none}
.admin-list{display:grid;gap:8px;margin-top:14px;max-height:260px;overflow:auto}
.admin-item{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;background:var(--panel);border:1px solid var(--line);padding:10px;border-radius:10px}
.small{font-size:12px;color:var(--muted);line-height:1.7}
.close{float:left;background:transparent;border:0;color:var(--text);font-size:24px}
.toast{position:fixed;bottom:20px;right:20px;max-width:calc(100vw - 40px);background:var(--panel);border:1px solid var(--cyan);color:var(--text);padding:12px 18px;border-radius:12px;z-index:60;box-shadow:0 10px 30px #0008;display:none;font-size:14px}
.export-box{background:var(--bg);border:1px solid var(--line);border-radius:12px;padding:14px;margin-top:15px}
.review-card{background:linear-gradient(160deg,var(--panel),var(--panel2));border:1px solid var(--line);border-radius:15px;padding:16px;display:flex;flex-direction:column;justify-content:space-between;height:100%}
.review-head{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:8px}
.stars{color:#fbbf24;letter-spacing:2px;font-size:14px;flex-shrink:0}
.admin-tabs{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0 18px;border-bottom:1px solid var(--line);padding-bottom:10px}
.admin-tab.active{background:linear-gradient(120deg,var(--blue),color-mix(in srgb,var(--blue) 60%,#000));color:#fff;border-color:transparent}
.toggle-row{display:flex;align-items:center;justify-content:space-between;gap:12px;background:var(--panel);border:1px solid var(--line);padding:10px 14px;border-radius:11px}
.color-field{display:flex;align-items:center;justify-content:space-between;gap:10px;background:var(--panel);border:1px solid var(--line);padding:9px 12px;border-radius:11px}
.color-field input[type="color"]{width:42px;height:32px;border:0;background:transparent;cursor:pointer;padding:0}
.field-label{display:block;font-size:12px;color:var(--muted);margin-bottom:5px}

@keyframes rise{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}

@media(max-width:960px){
  .grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
  .stats{grid-template-columns:repeat(2,minmax(0,1fr))}
}

@media(max-width:640px){
  nav{display:none}
  .nav{min-height:64px}
  .btn{padding:10px 14px;font-size:13.5px}
  .hero{min-height:auto;padding:34px 0 28px}
  .hero p{margin-bottom:22px}
  .hero-cta-row{flex-direction:column;gap:10px}
  .btn-hero{width:100%;max-width:340px;padding:14px 20px}
  .stat.visitors{width:100%;max-width:340px;justify-content:center}
  .stats{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin-top:24px}
  .stat{padding:10px;font-size:12.5px}
  .section{padding:30px 0 44px}
  .toolbar{flex-direction:column;align-items:stretch}
  .toolbar input,.category-select{max-width:none;width:100%}
  .grid{grid-template-columns:1fr;gap:14px}
  .product-body{padding:15px}
  .formgrid{grid-template-columns:1fr}
  .full{grid-column:auto}
  .section-head{align-items:flex-start;flex-direction:column}
  .foot{flex-direction:column;text-align:center}
}
</style>
</head>
<body>
<header>
  <div class="wrap nav">
    <div class="logo" id="logoHome">VEX<span>ORA</span></div>
    <nav>
      <a href="#home" id="navHome">الرئيسية</a>
      <a href="#products" class="store-link" id="navProducts">المنتجات</a>
      <a href="#reviews" class="store-link" id="navReviews">التعليقات</a>
      <a href="#contact" class="store-link" id="navContact">التواصل</a>
    </nav>
    <div class="header-actions">
      <button class="btn secondary" id="langToggle" title="Switch Language">EN</button>
      <button class="btn secondary" id="adminOpen">⚙ الإدارة</button>
    </div>
  </div>
</header>

<main>
  <section class="hero wrap" id="home">
    <div class="hero-glow"></div>
    <div class="eyebrow" id="heroEyebrow">VEXORA DIGITAL STORE</div>
    <h1 id="heroTitle">منتجات رقمية <span>VEXORA</span></h1>
    <p id="heroDesc">وجهتك الأولى للحصول على أفضل المنتجات الرقمية، البطاقات، والاشتراكات بأعلى جودة وأسرع تسليم فوري.</p>
    <div class="hero-cta-row">
      <button class="btn btn-hero" id="browseProductsBtn">🛍️ تصفح المنتجات</button>
      <div class="stat visitors" id="visitorsBox" title="عدد الزوار الحقيقيين للمتجر"><span id="visitorsLabel">👁️ الزائرين:</span> <strong id="visitorCount">١</strong></div>
    </div>
    <div class="stats" id="featuresBar">
      <div class="stat" id="feat1">⚡ تسليم فوري ومضمون</div>
      <div class="stat" id="feat2">🛡️ موثوقية وأمان تام</div>
      <div class="stat" id="feat3">💎 أسعار تنافسية</div>
      <div class="stat" id="feat4">💬 دعم فني مباشر</div>
    </div>
  </section>

  <div id="storeContent" class="store-content">
    <section class="section wrap" id="products">
      <div class="section-head">
        <div>
          <h2 id="productsHeading">المنتجات المتاحة</h2>
          <p id="productsSub">اختر المنتج لعرض تفاصيله والتواصل للاستفسار.</p>
        </div>
      </div>
      <div class="toolbar">
        <input id="search" class="field" placeholder="ابحث عن منتج...">
        <select id="category" class="field category-select">
          <option value="" id="catAll">كل التصنيفات</option>
          <option value="ألعاب" id="catGames">ألعاب</option>
          <option value="حسابات ألعاب" id="catAccounts">حسابات ألعاب</option>
          <option value="بطاقات وشحن" id="catCards">بطاقات وشحن</option>
          <option value="أخرى" id="catOther">أخرى</option>
        </select>
      </div>
      <div class="grid" id="productsGrid">
    <article class="product">
      <div class="img-box" onclick="openProductDetail(1)" title="🔍 عرض التفاصيل">
        <img src="data:image/svg+xml;charset=UTF-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22640%22%20height%3D%22400%22%3E%3Crect%20width%3D%22100%25%22%20height%3D%22100%25%22%20fill%3D%22%23101f33%22%2F%3E%3Ctext%20x%3D%2250%25%22%20y%3D%2250%25%22%20fill%3D%22%2362baff%22%20font-size%3D%2238%22%20text-anchor%3D%22middle%22%20dominant-baseline%3D%22middle%22%20font-family%3D%22Arial%22%3EVEXORA%3C%2Ftext%3E%3C%2Fsvg%3E" alt="بطاقة ستور بلايستيشن 20$">
        <span class="img-zoom-hint">🔍 عرض التفاصيل</span>
      </div>
      <div class="product-body">
        <span class="tag">بطاقات وشحن</span>
        <h3 onclick="openProductDetail(1)">بطاقة ستور بلايستيشن 20$</h3>
        <div class="desc">تسليم فوري للكود الرقمي - الحساب الأمريكي.</div>
        <div class="price-row">
          <span class="price">٧٥ ر.س</span>
          <div class="card-actions">
            <button class="btn secondary" style="padding:9px 12px;font-size:13px" onclick="openProductDetail(1)">التفاصيل</button>
            <button class="btn" style="padding:9px 14px;font-size:13.5px" onclick="contactProduct(1)">استفسر</button>
          </div>
        </div>
      </div>
    </article>

    <article class="product">
      <div class="img-box" onclick="openProductDetail(2)" title="🔍 عرض التفاصيل">
        <img src="data:image/svg+xml;charset=UTF-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22640%22%20height%3D%22400%22%3E%3Crect%20width%3D%22100%25%22%20height%3D%22100%25%22%20fill%3D%22%23101f33%22%2F%3E%3Ctext%20x%3D%2250%25%22%20y%3D%2250%25%22%20fill%3D%22%2362baff%22%20font-size%3D%2238%22%20text-anchor%3D%22middle%22%20dominant-baseline%3D%22middle%22%20font-family%3D%22Arial%22%3EVEXORA%3C%2Ftext%3E%3C%2Fsvg%3E" alt="اشتراك بلس إكسترا - سنة">
        <span class="img-zoom-hint">🔍 عرض التفاصيل</span>
      </div>
      <div class="product-body">
        <span class="tag">حسابات ألعاب</span>
        <h3 onclick="openProductDetail(2)">اشتراك بلس إكسترا - سنة</h3>
        <div class="desc">وصول لمكتبة ضخمة من الألعاب الحصرية واللعب أونلاين.</div>
        <div class="price-row">
          <span class="price">٢٢٠ ر.س</span>
          <div class="card-actions">
            <button class="btn secondary" style="padding:9px 12px;font-size:13px" onclick="openProductDetail(2)">التفاصيل</button>
            <button class="btn" style="padding:9px 14px;font-size:13.5px" onclick="contactProduct(2)">استفسر</button>
          </div>
        </div>
      </div>
    </article>
  
    <article class="product">
      <div class="img-box" onclick="openProductDetail(3)" title="🔍 عرض التفاصيل">
        <img src="data:image/svg+xml;charset=UTF-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22640%22%20height%3D%22400%22%3E%3Crect%20width%3D%22100%25%22%20height%3D%22100%25%22%20fill%3D%22%23101f33%22%2F%3E%3Ctext%20x%3D%2250%25%22%20y%3D%2250%25%22%20fill%3D%22%2362baff%22%20font-size%3D%2238%22%20text-anchor%3D%22middle%22%20dominant-baseline%3D%22middle%22%20font-family%3D%22Arial%22%3EVEXORA%3C%2Ftext%3E%3C%2Fsvg%3E" alt="بطاقة شحن ستيم 50$">
        <span class="img-zoom-hint">🔍 عرض التفاصيل</span>
      </div>
      <div class="product-body">
        <span class="tag">بطاقات وشحن</span>
        <h3 onclick="openProductDetail(3)">بطاقة شحن ستيم 50$</h3>
        <div class="desc">كود شحن فوري لحساب ستيم العالمي بدون رسوم إضافية.</div>
        <div class="price-row">
          <span class="price">١٨٨ ر.س</span>
          <div class="card-actions">
            <button class="btn secondary" style="padding:9px 12px;font-size:13px" onclick="openProductDetail(3)">التفاصيل</button>
            <button class="btn" style="padding:9px 14px;font-size:13.5px" onclick="contactProduct(3)">استفسر</button>
          </div>
        </div>
      </div>
    </article>
  
    <article class="product">
      <div class="img-box" onclick="openProductDetail(4)" title="🔍 عرض التفاصيل">
        <img src="data:image/svg+xml;charset=UTF-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22640%22%20height%3D%22400%22%3E%3Crect%20width%3D%22100%25%22%20height%3D%22100%25%22%20fill%3D%22%23101f33%22%2F%3E%3Ctext%20x%3D%2250%25%22%20y%3D%2250%25%22%20fill%3D%22%2362baff%22%20font-size%3D%2238%22%20text-anchor%3D%22middle%22%20dominant-baseline%3D%22middle%22%20font-family%3D%22Arial%22%3EVEXORA%3C%2Ftext%3E%3C%2Fsvg%3E" alt="حساب لعبة إلكترونية مميز">
        <span class="img-zoom-hint">🔍 عرض التفاصيل</span>
      </div>
      <div class="product-body">
        <span class="tag">حسابات ألعاب</span>
        <h3 onclick="openProductDetail(4)">حساب لعبة إلكترونية مميز</h3>
 
