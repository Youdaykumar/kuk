#KUK
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tofu Thai Peanut Satay</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --thai-red: #C0392B;
    --thai-green: #1D6B2E;
    --thai-gold: #C9920A;
    --cream: #FDF8F0;
    --dark: #1A1208;
    --mid: #4A3728;
    --border: #E8DCC8;
  }
  body {
    background: #F5EFE4;
    font-family: 'Inter', sans-serif;
    min-height: 100vh;
    padding: 2rem 1rem;
    color: var(--dark);
  }
  .wrap { max-width: 640px; margin: 0 auto; }

  /* ── QUICK VERSION ── */
  .divider-label {
    display: flex; align-items: center; gap: 12px;
    margin: 2rem 0 1.5rem;
  }
  .divider-label::before, .divider-label::after {
    content: ''; flex: 1; height: 0.5px; background: var(--border);
  }
  .divider-label span {
    font-size: 11px; letter-spacing: 2px; text-transform: uppercase;
    color: #8A7060; white-space: nowrap; font-weight: 500;
  }
  .quick-hero {
    background: #0E1A0E;
    border-radius: 20px;
    padding: 2rem 2rem 1.5rem;
    position: relative; overflow: hidden;
    margin-bottom: 1.5rem;
  }
  .quick-hero::before {
    content: ''; position: absolute;
    top: -40px; right: -40px;
    width: 160px; height: 160px; border-radius: 50%;
    background: rgba(29,107,46,0.25); pointer-events: none;
  }
  .quick-hero::after {
    content: ''; position: absolute;
    bottom: -30px; left: 10px;
    width: 100px; height: 100px; border-radius: 50%;
    background: rgba(192,57,43,0.18); pointer-events: none;
  }
  .quick-label {
    font-size: 11px; letter-spacing: 2.5px; text-transform: uppercase;
    color: #7EC890; font-weight: 500; margin-bottom: .5rem;
  }
  .quick-title {
    font-family: 'Playfair Display', serif;
    font-size: 26px; font-weight: 700; color: #FDF8F0;
    line-height: 1.2; margin-bottom: .6rem;
  }
  .quick-sub { font-size: 13px; color: #8AAA8A; line-height: 1.6; }
  .product-row {
    display: flex; gap: 12px; margin: 1.25rem 0 0; flex-wrap: wrap; align-items: flex-start;
  }
  .product-card {
    background: rgba(255,255,255,0.06);
    border: 0.5px solid rgba(255,255,255,0.12);
    border-radius: 12px; padding: .75rem;
    display: flex; gap: 10px; align-items: center;
    flex: 1; min-width: 220px;
  }
  .product-img {
    width: 54px; height: 72px; border-radius: 6px;
    object-fit: cover; flex-shrink: 0;
    background: rgba(255,255,255,0.08);
  }
  .product-brand { font-size: 11px; color: #7EC890; letter-spacing: 1px; text-transform: uppercase; font-weight: 500; }
  .product-name { font-size: 13px; color: #FDF8F0; margin: 2px 0 4px; font-weight: 500; line-height: 1.3; }
  .product-where { font-size: 11px; color: #6A8A6A; line-height: 1.4; }
  .qmeta {
    display: grid; grid-template-columns: repeat(3,1fr);
    gap: 10px; margin-bottom: 1.25rem;
  }
  .qmeta-card {
    background: var(--cream); border-radius: 12px;
    padding: .9rem; text-align: center;
    border: 0.5px solid var(--border);
  }
  .qmeta-num {
    font-family: 'Playfair Display', serif;
    font-size: 22px; font-weight: 700; color: var(--dark); line-height: 1;
  }
  .qmeta-num span { font-size: 13px; }
  .qmeta-lbl { font-size: 11px; color: #8A7060; margin-top: 3px; letter-spacing: .5px; text-transform: uppercase; }
  .q-marinate {
    background: var(--cream);
    border-radius: 14px; padding: 1rem 1.25rem;
    border: 0.5px solid var(--border);
    margin-bottom: 1rem;
  }
  .q-marinate-head {
    font-size: 11px; font-weight: 500; letter-spacing: 1px;
    text-transform: uppercase; color: var(--thai-gold);
    margin-bottom: .7rem;
  }
  .q-ing-item {
    display: flex; justify-content: space-between;
    padding: 5px 0; border-bottom: 0.5px solid var(--border);
    font-size: 14px;
  }
  .q-ing-item:last-child { border: none; }

  /* ── HERO ── */
  .hero {
    background: var(--dark);
    border-radius: 20px;
    padding: 2.5rem 2rem 2rem;
    position: relative; overflow: hidden;
    margin-bottom: 1.5rem;
  }
  .hero::before {
    content: ''; position: absolute;
    top: -50px; right: -50px;
    width: 200px; height: 200px; border-radius: 50%;
    background: rgba(192,57,43,0.18); pointer-events: none;
  }
  .hero::after {
    content: ''; position: absolute;
    bottom: -40px; left: 20px;
    width: 140px; height: 140px; border-radius: 50%;
    background: rgba(29,107,46,0.15); pointer-events: none;
  }
  .hero-label {
    font-size: 11px; letter-spacing: 2.5px; color: var(--thai-gold);
    text-transform: uppercase; margin-bottom: .6rem; font-weight: 500;
  }
  .hero-title {
    font-family: 'Playfair Display', serif;
    font-size: 32px; font-weight: 700; color: #FDF8F0;
    line-height: 1.2; margin-bottom: .8rem;
  }
  .hero-sub { font-size: 14px; color: #B0A090; line-height: 1.7; max-width: 420px; }
  .chilli-row { display: flex; gap: 8px; margin-top: 1.2rem; flex-wrap: wrap; }
  .pill { font-size: 11px; padding: 4px 12px; border-radius: 20px; font-weight: 500; }
  .pill.r { background: rgba(192,57,43,0.28); color: #F08070; }
  .pill.g { background: rgba(29,107,46,0.28); color: #7EC890; }
  .pill.y { background: rgba(201,146,10,0.22); color: #F5C842; }

  /* ── META ── */
  .meta { display: grid; grid-template-columns: repeat(3,1fr); gap: 12px; margin-bottom: 1.5rem; }
  .meta-card {
    background: var(--cream); border-radius: 14px;
    padding: 1.1rem; text-align: center; border: 0.5px solid var(--border);
  }
  .meta-num { font-family: 'Playfair Display', serif; font-size: 26px; font-weight: 700; color: var(--dark); line-height: 1; }
  .meta-num span { font-size: 15px; }
  .meta-lbl { font-size: 11px; color: #8A7060; margin-top: 4px; letter-spacing: .5px; text-transform: uppercase; }

  /* ── SECTIONS ── */
  .section { margin-bottom: 1.75rem; }
  .sec-head { display: flex; align-items: center; gap: 8px; margin-bottom: 1rem; }
  .sec-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
  .sec-dot.r { background: var(--thai-red); }
  .sec-dot.g { background: var(--thai-green); }
  .sec-dot.a { background: var(--thai-gold); }
  .sec-title { font-size: 11px; font-weight: 500; letter-spacing: 1.5px; text-transform: uppercase; color: var(--mid); }

  /* ── INGREDIENTS ── */
  .ing-group { background: var(--cream); border-radius: 14px; padding: 1rem 1.25rem; margin-bottom: .75rem; border: 0.5px solid var(--border); }
  .ing-group-title { font-size: 11px; font-weight: 500; letter-spacing: 1px; text-transform: uppercase; margin-bottom: .7rem; }
  .ing-group-title.r { color: var(--thai-red); }
  .ing-group-title.g { color: var(--thai-green); }
  .ing-group-title.a { color: var(--thai-gold); }
  .ing-item { display: flex; justify-content: space-between; padding: 6px 0; border-bottom: 0.5px solid var(--border); font-size: 14px; align-items: center; }
  .ing-item:last-child { border: none; }
  .ing-name { color: var(--dark); }
  .ing-amt { color: var(--mid); font-weight: 500; font-size: 13px; }

  /* ── STEPS ── */
  .step { display: flex; gap: 14px; margin-bottom: 1.1rem; align-items: flex-start; }
  .step-num {
    width: 30px; height: 30px; border-radius: 50%; flex-shrink: 0;
    display: flex; align-items: center; justify-content: center;
    font-size: 13px; font-weight: 700; font-family: 'Playfair Display', serif; margin-top: 2px;
  }
  .step-num.n1, .step-num.n4 { background: #FAEEDA; color: var(--thai-gold); border: 1.5px solid var(--thai-gold); }
  .step-num.n2, .step-num.n5 { background: #FAECE7; color: var(--thai-red); border: 1.5px solid var(--thai-red); }
  .step-num.n3, .step-num.n6 { background: #EAF3DE; color: var(--thai-green); border: 1.5px solid var(--thai-green); }
  .step-body { font-size: 14px; color: var(--dark); line-height: 1.8; padding-top: 4px; }
  .step-body strong { font-weight: 500; color: var(--mid); }

  /* ── GARNISH & TIP ── */
  .garnish-bar { background: var(--dark); border-radius: 14px; padding: 1.2rem 1.5rem; margin-bottom: 1rem; }
  .garnish-title { font-size: 11px; letter-spacing: 1.5px; text-transform: uppercase; color: #B0A090; margin-bottom: .75rem; }
  .tags { display: flex; gap: 8px; flex-wrap: wrap; }
  .tag { font-size: 12px; padding: 4px 12px; border-radius: 20px; font-weight: 500; }
  .tag.r { background: rgba(192,57,43,0.3); color: #F08070; }
  .tag.g { background: rgba(29,107,46,0.3); color: #7EC890; }
  .tag.y { background: rgba(201,146,10,0.3); color: #F5C842; }
  .tip {
    background: #EAF3DE; border-left: 3px solid var(--thai-green);
    border-radius: 0 10px 10px 0; padding: .9rem 1.1rem;
    font-size: 13px; color: var(--dark); line-height: 1.7;
  }
  .tip strong { color: var(--thai-green); }

  @media (max-width: 480px) {
    .hero-title { font-size: 24px; }
    .quick-title { font-size: 22px; }
    .meta, .qmeta { gap: 8px; }
    .meta-num { font-size: 20px; }
  }
</style>
</head>
<body>
<div class="wrap">

  <!-- ══ QUICK VERSION ══ -->
  <div class="quick-hero">
    <div class="quick-label">Quick version · Store-bought shortcut</div>
    <div class="quick-title">Air-Fryer Tofu with Dynasty Thai Peanut Satay</div>
    <div class="quick-sub">Same bold flavours, ready in under 25 minutes — built around a bottle of Dynasty Thai Peanut Satay sauce from your local Chinese grocery.</div>
    <div class="product-row">
      <div class="product-card">
        <img class="product-img"
          src="https://images.weserv.nl/?url=i5.walmartimages.com/asr/9fcf3fcb-3de5-4882-9
