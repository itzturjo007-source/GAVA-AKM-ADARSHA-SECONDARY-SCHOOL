<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#006a4e">
  <meta name="description" content="গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয় - স্থাপিত ১৯৭০, গাভা, সাতক্ষীরা সদর, সাতক্ষীরা। EIIN: 118831">
  <title>গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয় | সাতক্ষীরা সদর</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --primary: #006a4e; --primary-dark: #004b37; --primary-light: #e8f5ef;
      --secondary: #1e3a8a; --accent: #f59e0b; --text-dark: #1e293b;
      --text-muted: #64748b; --bg-light: #f8fafc; --white: #ffffff;
      --border: #e2e8f0; --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08); --radius: 14px;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 90px; }
    body { font-family: 'Hind Siliguri', sans-serif; color: var(--text-dark); background: var(--white); line-height: 1.65; font-size: 16px; }
    a { text-decoration: none; color: inherit; }
    .container { width: min(1160px, calc(100% - 32px)); margin: 0 auto; }
    .top-bar { background: var(--primary-dark); color: #e2f1ec; font-size: 0.88rem; padding: 7px 0; }
    .top-bar .container { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; }
    .top-badges span { background: rgba(255, 255, 255, 0.14); padding: 2px 10px; border-radius: 50px; margin-left: 8px; font-weight: 500; }
    header { position: sticky; top: 0; z-index: 1000; background: rgba(255, 255, 255, 0.97); backdrop-filter: blur(10px); border-bottom: 1px solid var(--border); box-shadow: 0 2px 10px rgba(0, 0, 0, 0.03); }
    .header-main { display: flex; align-items: center; justify-content: space-between; padding: 14px 0; gap: 15px; }
    .brand { display: flex; align-items: center; gap: 14px; }
    .logo-box { width: 56px; height: 56px; background: linear-gradient(135deg, var(--primary), var(--primary-dark)); border-radius: 14px; display: grid; place-items: center; color: var(--white); font-size: 1.7rem; flex-shrink: 0; }
    .brand-text h1 { font-size: clamp(1.15rem, 2.5vw, 1.55rem); color: var(--primary-dark); line-height: 1.25; font-weight: 700; }
    .brand-text p { font-size: 0.9rem; color: var(--text-muted); }
    .nav-menu { display: flex; align-items: center; gap: 22px; list-style: none; }
    .nav-menu a { font-weight: 600; color: var(--text-dark); font-size: 0.98rem; padding: 6px 2px; transition: color 0.2s; }
    .nav-menu a:hover { color: var(--primary); }
    .mobile-btn { display: none; background: var(--primary-light); border: 1px solid #cce3d8; color: var(--primary-dark); padding: 8px 14px; border-radius: 10px; font-weight: 600; cursor: pointer; }
    .ticker-wrap { background: #fffbeb; border-bottom: 1px solid #fde68a; padding: 8px 0; }
    .ticker-inner { display: flex; align-items: center; gap: 12px; }
    .ticker-label { background: #d97706; color: white; padding: 2px 12px; border-radius: 6px; font-size: 0.85rem; font-weight: 600; white-space: nowrap; }
    .ticker-text { font-size: 0.94rem; color: #92400e; font-weight: 500; overflow: hidden; white-space: nowrap; text-overflow: ellipsis; }
    .hero { background: linear-gradient(135deg, #f0fdf4 0%, #eff6ff 100%); padding: 55px 0; border-bottom: 1px solid var(--border); }
    .hero-grid { display: grid; grid-template-columns: 1.1fr 0.9fr; align-items: center; gap: 40px; }
    .hero-badge { display: inline-block; background: var(--primary-light); color: var(--primary-dark); padding: 5px 14px; border-radius: 50px; font-weight: 600; font-size: 0.9rem; margin-bottom: 14px; border: 1px solid #cce3d8; }
    .hero h2 { font-size: clamp(2rem, 4.2vw, 3.1rem); color: var(--primary-dark); line-height: 1.2; margin-bottom: 16px; }
    .hero h2 span { color: var(--secondary); }
    .hero p { font-size: 1.08rem; color: var(--text-muted); margin-bottom: 26px; max-width: 540px; }
    .hero-btns { display: flex; gap: 14px; flex-wrap: wrap; }
    .btn { display: inline-flex; align-items: center; gap: 8px; padding: 12px 24px; border-radius: 10px; font-weight: 600; font-size: 1rem; transition: all 0.2s; cursor: pointer; border: none; }
    .btn-primary { background: var(--primary); color: var(--white); box-shadow: 0 6px 18px rgba(0, 106, 78, 0.25); }
    .btn-primary:hover { background: var(--primary-dark); transform: translateY(-2px); }
    .btn-outline { background: var(--white); color: var(--primary-dark); border: 1px solid #cbd5e1; }
    .campus-card { background: linear-gradient(145deg, var(--primary), var(--secondary)); border-radius: 22px; padding: 32px; color: var(--white); box-shadow: var(--shadow); }
    .campus-card h3 { font-size: 1.45rem; margin-bottom: 8px; }
    .campus-card p { color: #dbeafe; font-size: 0.96rem; margin-bottom: 22px; }
    .campus-info-list { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .campus-stat { background: rgba(255, 255, 255, 0.14); padding: 14px; border-radius: 12px; }
    .campus-stat strong { display: block; font-size: 1.35rem; color: #fde68a; }
    .campus-stat span { font-size: 0.86rem; color: #f1f5f9; }
    .section { padding: 68px 0; }
    .bg-soft { background: var(--bg-light); }
    .sec-header { text-align: center; max-width: 650px; margin: 0 auto 42px; }
    .sec-tag { color: var(--primary); font-weight: 700; font-size: 0.92rem; }
    .sec-header h2 { font-size: clamp(1.7rem, 3vw, 2.25rem); color: var(--primary-dark); margin: 6px 0 10px; }
    .sec-header p { color: var(--text-muted); }
    .notice-grid { display: grid; grid-template-columns: 1.35fr 0.65fr; gap: 28px; align-items: start; }
    .card { background: var(--white); border: 1px solid var(--border); border-radius: var(--radius); padding: 26px; box-shadow: var(--shadow); }
    .card-title { font-size: 1.25rem; color: var(--primary-dark); margin-bottom: 18px; padding-bottom: 12px; border-bottom: 2px solid var(--primary-light); display: flex; justify-content: space-between; align-items: center; }
    .notice-item { display: flex; align-items: center; gap: 16px; padding: 14px 0; border-bottom: 1px solid var(--border); }
    .notice-item:last-child { border-bottom: none; }
    .date-badge { background: var(--primary-light); color: var(--primary-dark); min-width: 64px; padding: 8px 6px; border-radius: 10px; text-align: center; line-height: 1.2; }
    .date-badge strong { display: block; font-size: 1.25rem; }
    .date-badge span { font-size: 0.78rem; font-weight: 600; }
    .notice-details { flex: 1; }
    .notice-details h4 { font-size: 1.04rem; color: var(--text-dark); margin-bottom: 3px; }
    .notice-details p { font-size: 0.88rem; color: var(--text-muted); }
    .btn-read { background: var(--primary-light); color: var(--primary-dark); border: none; padding: 7px 14px; border-radius: 8px; font-weight: 600; font-size: 0.88rem; cursor: pointer; white-space: nowrap; }
    .btn-read:hover { background: var(--primary); color: var(--white); }
    .quick-list { list-style: none; display: flex; flex-direction: column; gap: 10px; }
    .quick-list a { display: flex; justify-content: space-between; align-items: center; padding: 12px 14px; background: var(--bg-light); border: 1px solid var(--border); border-radius: 10px; font-weight: 600; color: var(--secondary); }
    .quick-list a:hover { background: var(--primary-light); border-color: var(--primary); color: var(--primary-dark); }
    .head-grid { display: grid; grid-template-columns: 0.75fr 1.25fr; gap: 40px; align-items: center; }
    .head-img-box { background: linear-gradient(145deg, var(--primary-light), #dbeafe); border-radius: 20px; padding: 24px; text-align: center; border: 1px solid #cbd5e1; }
    .avatar-placeholder { width: 170px; height: 170px; margin: 0 auto 16px; border-radius: 50%; background: var(--white); display: grid; place-items: center; font-size: 4.5rem; box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08); border: 4px solid var(--primary); }
    .head-msg h3 { font-size: 1.75rem; color: var(--primary-dark); margin-bottom: 14px; }
    .head-msg p { color: #334155; font-size: 1.06rem; margin-bottom: 16px; text-align: justify; }
    .head-sign { border-left: 4px solid var(--accent); padding-left: 14px; margin-top: 20px; }
    .teachers-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 22px; }
    .teacher-card { background: var(--white); border: 1px solid var(--border); border-radius: var(--radius); padding: 24px 18px; text-align: center; transition: 0.25s; }
    .teacher-card:hover { transform: translateY(-5px); box-shadow: var(--shadow); }
    .t-avatar { width: 86px; height: 86px; margin: 0 auto 14px; border-radius: 50%; background: var(--primary-light); display: grid; place-items: center; font-size: 2.2rem; border: 2px solid #a7f3d0; }
    .teacher-card h4 { font-size: 1.12rem; color: var(--primary-dark); }
    .teacher-card .role { color: var(--secondary); font-weight: 600; font-size: 0.92rem; margin: 4px 0 8px; }
    .teacher-card .sub { display: inline-block; background: var(--bg-light); padding: 3px 12px; border-radius: 50px; font-size: 0.84rem; color: var(--text-muted); border: 1px solid var(--border); }
    .academic-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .acad-card { background: var(--white); border: 1px solid var(--border); border-radius: var(--radius); padding: 26px; }
    .acad-icon { width: 48px; height: 48px; border-radius: 12px; background: var(--primary-light); color: var(--primary); display: grid; place-items: center; font-size: 1.5rem; margin-bottom: 16px; }
    .acad-card h3 { font-size: 1.2rem; color: var(--primary-dark); margin-bottom: 10px; }
    .acad-card ul { padding-left: 18px; color: var(--text-muted); font-size: 0.95rem; }
    .acad-card li { margin-bottom: 6px; }
    .gallery-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 18px; }
    .gal-item { height: 190px; border-radius: 16px; padding: 20px; display: flex; flex-direction: column; justify-content: flex-end; color: var(--white); font-weight: 600; font-size: 1.1rem; box-shadow: var(--shadow); }
    .gal-1 { background: linear-gradient(135deg, #059669, #065f46); }
    .gal-2 { background: linear-gradient(135deg, #2563eb, #1e3a8a); }
    .gal-3 { background: linear-gradient(135deg, #d97706, #92400e); }
    .gal-4 { background: linear-gradient(135deg, #0d9488, #115e59); }
    .contact-grid { display: grid; grid-template-columns: 0.9fr 1.1fr; gap: 28px; }
    .c-row { display: flex; gap: 14px; margin-bottom: 18px; align-items: flex-start; }
    .c-icon { width: 42px; height: 42px; background: var(--primary-light); color: var(--primary); border-radius: 10px; display: grid; place-items: center; font-size: 1.2rem; flex-shrink: 0; }
    .map-box iframe { width: 100%; height: 100%; min-height: 320px; border: 0; border-radius: var(--radius); }
    footer { background: #022c22; color: #cbd5e1; padding: 36px 0 24px; margin-top: 40px; }
    .footer-grid { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 20px; padding-bottom: 20px; border-bottom: 1px solid rgba(255, 255, 255, 0.1); }
    .footer-bottom { text-align: center; padding-top: 18px; font-size: 0.88rem; color: #94a3b8; }
    dialog { border: none; border-radius: 16px; padding: 0; width: min(520px, calc(100% - 30px)); box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.35); margin: auto; }
    dialog::backdrop { background: rgba(15, 23, 42, 0.65); backdrop-filter: blur(3px); }
    .modal-header { background: var(--primary); color: var(--white); padding: 16px 22px; display: flex; justify-content: space-between; align-items: center; }
    .close-modal { background: rgba(255, 255, 255, 0.2); border: none; color: white; width: 32px; height: 32px; border-radius: 8px; font-size: 1.2rem; cursor: pointer; }
    .modal-content { padding: 24px; }
    @media (max-width: 920px) {
      .hero-grid, .notice-grid, .head-grid, .contact-grid, .academic-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 768px) {
      .mobile-btn { display: block; }
      .nav-menu { display: none; position: absolute; top: 100%; left: 0; right: 0; background: var(--white); flex-direction: column; align-items: flex-start; padding: 16px 24px; border-bottom: 1px solid var(--border); box-shadow: var(--shadow); gap: 12px; }
      .nav-menu.active { display: flex; }
      .top-badges { display: none; }
    }
  </style>
</head>
<body>
  <div class="top-bar">
    <div class="container">
      <div>📍 গাভা, সাতক্ষীরা সদর, সাতক্ষীরা (পোস্ট কোড: ৯৪০০)</div>
      <div class="top-badges"><span>EIIN: 118831</span><span>MPO: 6105091302</span><span>স্থাপিত: ১৯৭০</span></div>
    </div>
  </div>
  <header>
    <div class="container header-main">
      <a href="#home" class="brand">
        <div class="logo-box">🏫</div>
        <div class="brand-text">
          <h1>গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয়</h1>
          <p>জ্ঞান ও বিজ্ঞান · যশোর শিক্ষা বোর্ড</p>
        </div>
      </a>
      <button class="mobile-btn" id="menuBtn">☰ মেনু</button>
      <ul class="nav-menu" id="navMenu">
        <li><a href="#home">হোম</a></li>
        <li><a href="#notices">নোটিশ বোর্ড</a></li>
        <li><a href="#about">আমাদের সম্পর্কে</a></li>
        <li><a href="#teachers">শিক্ষকবৃন্দ</a></li>
        <li><a href="#academic">ভর্তি ও একাডেমিক</a></li>
        <li><a href="#contact">যোগাযোগ</a></li>
      </ul>
    </div>
  </header>
  <div class="ticker-wrap">
    <div class="container ticker-inner">
      <span class="ticker-label">জরুরি ঘোষণা</span>
      <div class="ticker-text">২০২৬ শিক্ষাবর্ষে ৬ষ্ঠ থেকে ৯ম শ্রেণিতে ভর্তি কার্যক্রম চলছে। বিস্তারিত তথ্যের জন্য বিদ্যালয় অফিসে যোগাযোগ করুন।</div>
    </div>
  </div>
  <section class="hero" id="home">
    <div class="container hero-grid">
      <div>
        <span class="hero-badge">ঐতিহ্যবাহী বিদ্যাপীঠ · স্থাপিত ১৯৭০</span>
        <h2>সুশিক্ষা ও নৈতিকতায় গড়ি <span>আগামীর বাংলাদেশ</span></h2>
        <p>সাতক্ষীরা সদর উপজেলার অন্যতম স্বনামধন্য শিক্ষাপ্রতিষ্ঠান গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয়। আধুনিক পাঠদান, বিজ্ঞানমনস্ক শিক্ষা ও সহশিক্ষা কার্যক্রমের মাধ্যমে শিক্ষার্থীদের মেধা বিকাশে আমরা প্রতিশ্রুতিবদ্ধ।</p>
        <div class="hero-btns">
          <a href="#academic" class="btn btn-primary">ভর্তি ও একাডেমিক তথ্য →</a>
          <a href="#notices" class="btn btn-outline">সর্বশেষ নোটিশ দেখুন</a>
        </div>
      </div>
      <div class="campus-card">
        <h3>এক নজরে বিদ্যালয় পরিচিতি</h3>
        <p>মাধ্যমিক ও উচ্চমাধ্যমিক শিক্ষা বোর্ড, যশোরের অধিভুক্ত একটি আদর্শ বিদ্যাপীঠ।</p>
        <div class="campus-info-list">
          <div class="campus-stat"><strong>১৯৭০</strong><span>প্রতিষ্ঠাকাল</span></div>
          <div class="campus-stat"><strong>১১৮৮৩১</strong><span>বিদ্যালয় EIIN নম্বর</span></div>
          <div class="campus-stat"><strong>৩১৫+</strong><span>অধ্যয়নরত শিক্ষার্থী</span></div>
          <div class="campus-stat"><strong>১৫ জন</strong><span>অভিজ্ঞ শিক্ষকমণ্ডলী</span></div>
        </div>
      </div>
    </div>
  </section>
  <section class="section" id="notices">
    <div class="container notice-grid">
      <div class="card">
        <div class="card-title"><span>📢 সাম্প্রতিক নোটিশ বোর্ড</span><span style="font-size: 0.85rem; color: var(--text-muted); font-weight: 500;">২০২৬ শিক্ষাবর্ষ</span></div>
        <div class="notice-item">
          <div class="date-badge"><strong>১৫</strong><span>জানুয়ারি</span></div>
          <div class="notice-details"><h4>বার্ষিক ক্রীড়া ও সাংস্কৃতিক প্রতিযোগিতা ২০২৬</h4><p>আগামী ২৫ জানুয়ারি বিদ্যালয় মাঠে বার্ষিক ক্রীড়া প্রতিযোগিতা অনুষ্ঠিত হবে।</p></div>
          <button class="btn-read" onclick="openNotice('বার্ষিক ক্রীড়া ও সাংস্কৃতিক প্রতিযোগিতা ২০২৬', '১৫ জানুয়ারি, ২০২৬', 'সকল শিক্ষার্থীদের জানানো যাচ্ছে যে, আগামী ২৫ জানুয়ারি ২০২৬ তারিখে বিদ্যালয় প্রাঙ্গণে বার্ষিক ক্রীড়া ও সাংস্কৃতিক প্রতিযোগিতা অনুষ্ঠিত হবে। আগ্রহী শিক্ষার্থীদের নিজ নিজ শ্রেণি শিক্ষকের নিকট নাম জমা দেওয়ার জন্য নির্দেশ দেওয়া হলো।')">বিস্তারিত</button>
        </div>
        <div class="notice-item">
          <div class="date-badge"><strong>০৫</strong><span>জানুয়ারি</span></div>
          <div class="notice-details"><h4>নতুন শিক্ষাবর্ষের ক্লাস রুটিন ও উপস্থিতি সংক্রান্ত</h4><p>প্রতিদিন সকাল ১০:০০ ঘটিকায় জাতীয় সংগীত ও সমাবেশের মাধ্যমে ক্লাস শুরু হবে।</p></div>
          <button class="btn-read" onclick="openNotice('নতুন শিক্ষাবর্ষের ক্লাস রুটিন ও উপস্থিতি সংক্রান্ত', '০৫ জানুয়ারি, ২০২৬', 'নতুন শিক্ষাবর্ষ ২০২৬ উপলক্ষে ৬ষ্ঠ থেকে ১০ম শ্রেণির সকল শিক্ষার্থীকে নির্ধারিত স্কুল ইউনিফর্ম পরিধান করে সকাল ৯:৪৫ মিনিটের মধ্যে বিদ্যালয়ে উপস্থিত থাকার জন্য নির্দেশ দেওয়া হলো।')">বিস্তারিত</button>
        </div>
        <div class="notice-item">
          <div class="date-badge"><strong>২৮</strong><span>ডিসেম্বর</span></div>
          <div class="notice-details"><h4>৬ষ্ঠ ও ৯ম শ্রেণিতে ভর্তি বিজ্ঞপ্তি ২০২৬</h4><p>অফিস চলাকালীন সময়ে ভর্তি ফরম সংগ্রহ ও জমা দেওয়া যাবে।</p></div>
          <button class="btn-read" onclick="openNotice('৬ষ্ঠ ও ৯ম শ্রেণিতে ভর্তি বিজ্ঞপ্তি ২০২৬', '২৮ ডিসেম্বর, ২০২৫', 'গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয়ে ২০২৬ শিক্ষাবর্ষে ৬ষ্ঠ থেকে ৯ম শ্রেণিতে ভর্তি চলছে। প্রয়োজনীয় কাগজপত্রসহ অফিস কক্ষে যোগাযোগ করতে অনুরোধ করা হলো।')">বিস্তারিত</button>
        </div>
      </div>
      <div class="card">
        <div class="card-title"><span>🔗 গুরুত্বপূর্ণ শিক্ষা লিংক</span></div>
        <ul class="quick-list">
          <li><a href="https://jessoreboard.gov.bd" target="_blank" rel="noopener">যশোর শিক্ষা বোর্ড <span>↗</span></a></li>
          <li><a href="http://educationboardresults.gov.bd" target="_blank" rel="noopener">এসএসসি পরীক্ষার ফলাফল <span>↗</span></a></li>
          <li><a href="https://dshe.gov.bd" target="_blank" rel="noopener">মাধ্যমিক ও উচ্চশিক্ষা অধিদপ্তর <span>↗</span></a></li>
          <li><a href="https://nctb.gov.bd" target="_blank" rel="noopener">জাতীয় শিক্ষাক্রম ও পাঠ্যপুস্তক বোর্ড <span>↗</span></a></li>
        </ul>
      </div>
    </div>
  </section>
  <section class="section bg-soft" id="about">
    <div class="container head-grid">
      <div class="head-img-box">
        <div class="avatar-placeholder">👨‍🏫</div>
        <h3 style="color: var(--primary-dark);">প্রধান শিক্ষক</h3>
        <p style="color: var(--text-muted); font-size: 0.92rem;">গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয়</p>
      </div>
      <div class="head-msg">
        <span class="sec-tag">আমাদের কথা</span>
        <h3>প্রধান শিক্ষকের বাণী</h3>
        <p>১৯৭০ সালে প্রতিষ্ঠিত গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয় প্রতিষ্ঠালগ্ন থেকেই সাতক্ষীরা সদর অঞ্চলের শিক্ষাবিস্তারে আলোকবর্তিকা হিসেবে কাজ করে যাচ্ছে। একবিংশ শতাব্দীর চ্যালেঞ্জ মোকাবিলায় শিক্ষার্থীদের আধুনিক তথ্যপ্রযুক্তি, বিজ্ঞানমনস্কতা ও মানবিক মূল্যবোধে গড়ে তোলাই আমাদের মূল লক্ষ্য।</p>
        <div class="head-sign">
          <strong style="color: var(--primary-dark); font-size: 1.1rem;">প্রধান শিক্ষক</strong>
          <div style="color: var(--text-muted); font-size: 0.9rem;">গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয়, সাতক্ষীরা সদর।</div>
        </div>
      </div>
    </div>
  </section>
  <section class="section" id="teachers">
    <div class="container">
      <div class="sec-header"><span class="sec-tag">শিক্ষকমণ্ডলী</span><h2>আমাদের শ্রদ্ধেয় শিক্ষকবৃন্দ</h2></div>
      <div class="teachers-grid">
        <div class="teacher-card"><div 6-9="t-avatar">👨‍💼</div><h4>প্রধান শিক্ষক</h4><div class="PRAMANSHU KUMAR BISWAS
                                                                          ">প্রধান শিক্ষক</div><span class="SCAINCE">প্রশাসন ও শিক্ষা</span></div>
        <div class="teacher-card"><div class="t-avatar">👨‍🏫</div><h4>সহকারী প্রধান শিক্ষক</h4><div class="role">সহকারী প্রধান শিক্ষক</div><span class="sub">একাডেমিক পরিচালনা</span></div>
        <div class="teacher-card"><div class="t-avatar">🔬</div><h4>সিনিয়র শিক্ষক (বিজ্ঞান)</h4><div class="role">সহকারী শিক্ষক</div><span class="sub">গণিত ও বিজ্ঞান</span></div>
        <div class="teacher-card"><div class="t-avatar">📚</div><h4>সিনিয়র শিক্ষক (মানবিক)</h4><div class="role">সহকারী শিক্ষক</div><span class="sub">বাংলা ও ইংরেজি</span></div>
      </div>
    </div>
  </section>
  <section class="section bg-soft" id="academic">
    <div class="container">
      <div class="sec-header"><span class="sec-tag">একাডেমিক কার্যক্রম</span><h2>ভর্তি তথ্য ও বিভাগসমূহ</h2></div>
      <div class="academic-grid">
        <div class="acad-card"><div class="acad-icon">📝</div><h3>ভর্তির প্রয়োজনীয় কাগজপত্র</h3><ul><li>অনলাইন জন্ম নিবন্ধন সনদের ফটোকপি</li><li>পূর্ববর্তী শ্রেণির বার্ষিক পরীক্ষার নম্বরপত্র বা ছাড়পত্র</li><li>শিক্ষার্থীর ২ কপি পাসপোর্ট সাইজের রঙিন ছবি</li><li>অভিভাবকের জাতীয় পরিচয়পত্রের (NID) ফটোকপি</li></ul></div>
        <div class="acad-card"><div class="acad-icon">🎓</div><h3>পাঠদান বিভাগসমূহ (৯ম-১০ম)</h3><ul><li><strong>বিজ্ঞান বিভাগ:</strong> পদার্থ, রসায়ন, জীববিজ্ঞান ও উচ্চতর গণিত</li><li><strong>মানবিক বিভাগ:</strong> ইতিহাস, ভূগোল, পৌরনীতি ও অর্থনীতি</li><li><strong>ব্যবসায় শিক্ষা:</strong> হিসাববিজ্ঞান, ফিন্যান্স ও ব্যবসায় উদ্যোগ</li></ul></div>
        <div class="acad-card"><div class="acad-icon">🏆</div><h3>সহশিক্ষা ও সুবিধাসমূহ</h3><ul><li>ডিজিটাল কম্পিউটার ল্যাব ও বিজ্ঞানাগার</li><li>সমৃদ্ধ পাঠাগার ও বিশাল খেলার মাঠ</li><li>স্কাউটিং, বিতর্ক প্রতিযোগিতা ও সাংস্কৃতিক ক্লাব</li></ul></div>
      </div>
    </div>
  </section>
  <section class="section">
    <div class="container">
      <div class="sec-header"><span class="sec-tag">গ্যালারি</span><h2>ক্যাম্পাস ও কার্যক্রমের ঝলক</h2></div>
      <div class="gallery-grid">
        <div class="gal-item gal-1">🏫 বিদ্যালয় ক্যাম্পাস ও একাডেমিক ভবন</div>
        <div class="gal-item gal-2">🏃‍♂️ বার্ষিক ক্রীড়া প্রতিযোগিতা</div>
        <div class="gal-item gal-3">🔬 বিজ্ঞান মেলা ও প্রদর্শনী</div>
        <div class="gal-item gal-4">🇧🇩 জাতীয় দিবস উদযাপন</div>
      </div>
    </div>
  </section>
  <section class="section bg-soft" id="contact">
    <div class="container">
      <div class="sec-header"><span class="sec-tag">যোগাযোগ</span><h2>আমাদের সাথে যোগাযোগ করুন</h2></div>
      <div class="contact-grid">
        <div class="card">
          <h3 style="color: var(--primary-dark); margin-bottom: 20px;">বিদ্যালয় অফিস ঠিকানা</h3>
          <div class="c-row"><div class="c-icon">📍</div><div><strong>ঠিকানা:</strong><p style="color: var(--text-muted);">গাভা, সাতক্ষীরা সদর, সাতক্ষীরা, বাংলাদেশ (পোস্ট কোড: ৯৪০০)</p></div></div>
          <div class="c-row"><div class="c-icon">📞</div><div><strong>মোবাইল নম্বর:</strong><p><a href="tel:+8801720530964" style="color: var(--primary); font-weight: 600;">+৮৮০ ১৭20530964</a></p></div></div>
          <div class="c-row"><div class="c-icon">✉️</div><div><strong>ইমেইল:</strong><p><a href="mailto:PRAMANSHU45@gmail.com" style="color: var(--secondary);">PRAMANSHU45@gmail.com</a></p></div></div>
          <div class="c-row"><div class="c-icon">⏰</div><div><strong>অফিস সময়সূচি:</strong><p style="color: var(--text-muted);">রবিবার থেকে বৃহস্পতিবার (সকাল 09:০০ – বিকাল 3:০০)</p></div></div>
        </div>
        <div class="map-box card" style="padding: 10px;">
          <iframe title="সাতক্ষীরা সদর মানচিত্র" loading="lazy" src="https://openstreetmap.org"></iframe>
        </div>
      </div>
    </div>
  </section>
  <footer>
    <div class="container">
      <div class="footer-grid">
        <div><h3 style="color: white; margin-bottom: 4px;">গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয়</h3><p style="font-size: 0.9rem;">EIIN: 118831 | MPO: 6105091302 | স্থাপিত: ১৯৭০</p></div>
        <div><p style="font-size: 0.9rem;">গাভা, সাতক্ষীরা সদর, সাতক্ষীরা, বাংলাদেশ</p></div>
      </div>
      <div class="footer-bottom">© ২০২৬ গাভা এ. কে. এম. আদর্শ মাধ্যমিক বিদ্যালয়। সর্বস্বত্ব সংরক্ষিত।</div>
    </div>
  </footer>
  <dialog id="noticeDialog">
    <div class="modal-header"><h3 id="mTitle" style="font-size: 1.1rem;">নোটিশ</h3><button class="close-modal" onclick="document.getElementById('noticeDialog').close()">×</button></div>
    <div class="modal-content"><p id="mDate" style="color: var(--primary); font-weight: 600; font-size: 0.9rem; margin-bottom: 10px;"></p><p id="mBody" style="color: var(--text-dark); line-height: 1.7;"></p></div>
  </dialog>
  <script>
    const menuBtn = document.getElementById('menuBtn');
    const navMenu = document.getElementById('navMenu');
    menuBtn.addEventListener('click', () => navMenu.classList.toggle('active'));
    const dialog = document.getElementById('noticeDialog');
    function openNotice(title, date, body) {
      document.getElementById('mTitle').textContent = title;
      document.getElementById('mDate').textContent = 'প্রকাশের তারিখ: ' + date;
      document.getElementById('mBody').textContent = body;
      dialog.showModal();
    }
    dialog.addEventListener('click', (e) => { if (e.target === dialog) dialog.close(); });
  </script>
</body>
</html>          <div class="c-row"><div class="c-icon">📞</div><div><strong>মোবাইল নম্বর:</strong><p><a href="tel:+8801720530964" style="color: var(--primary); font-weight: 600;">+৮৮০ ১৭২০-৫৩০৯৬৪ (01720530964)</a></p></div></div>

