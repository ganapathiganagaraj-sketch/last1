# last1
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>AI Product Recommendation System</title>

<!-- Chart.js CDN -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>

<style>
  /* ===================== RESET & BASE ===================== */
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #05060e;
    --surface: #0c0e1e;
    --surface2: #111428;
    --border: rgba(255,255,255,0.08);
    --border2: rgba(79,142,247,0.18);
    --accent: #5b9bff;
    --accent2: #b06fff;
    --accent3: #00f0cc;
    --text: #eceef8;
    --muted: #6e748f;
    --card-bg: #0e1022;
    --gold: #ffd166;
    --gradient: linear-gradient(135deg, #5b9bff 0%, #b06fff 55%, #00f0cc 100%);
    --gradient-soft: linear-gradient(135deg, rgba(91,155,255,0.15) 0%, rgba(176,111,255,0.12) 100%);
    --font-head: 'Syne', sans-serif;
    --font-body: 'DM Sans', sans-serif;
    --shadow-card: 0 8px 32px rgba(0,0,0,0.5), 0 1px 0 rgba(255,255,255,0.04) inset;
    --shadow-glow: 0 0 40px rgba(91,155,255,0.12);
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-body);
    font-size: 15px;
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* ===================== SCROLLBAR ===================== */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 3px; }

  /* ===================== LOGIN PAGE ===================== */
  #loginPage {
    min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
    background: var(--bg);
    position: fixed; top: 0; left: 0; right: 0; bottom: 0;
    z-index: 9000;
  }

  .login-orb {
    position: absolute; border-radius: 50%; filter: blur(90px); pointer-events: none;
  }
  .lorb1 { width: 600px; height: 600px; background: rgba(91,155,255,0.1); top: -150px; left: -120px; }
  .lorb2 { width: 450px; height: 450px; background: rgba(176,111,255,0.09); bottom: -50px; right: -80px; }
  .lorb3 { width: 350px; height: 350px; background: rgba(0,240,204,0.07); top: 25%; left: 38%; }

  .login-box {
    background: linear-gradient(145deg, #0e1022 0%, #0c0e1e 100%);
    border: 1px solid rgba(91,155,255,0.15);
    border-radius: 28px;
    padding: 48px 44px;
    width: 100%; max-width: 460px;
    position: relative;
    z-index: 1;
    box-shadow: 0 40px 100px rgba(0,0,0,0.7), 0 0 0 1px rgba(255,255,255,0.03) inset;
    animation: fadeUp 0.5s ease both;
  }

  .login-logo {
    font-family: var(--font-head);
    font-size: 1.4rem;
    font-weight: 800;
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-align: center;
    margin-bottom: 6px;
    letter-spacing: -0.5px;
  }

  .login-subtitle {
    text-align: center;
    color: var(--muted);
    font-size: 0.82rem;
    margin-bottom: 36px;
    letter-spacing: 0.2px;
  }

  .role-select {
    display: flex; gap: 12px; margin-bottom: 28px;
  }

  .role-btn {
    flex: 1;
    padding: 16px 10px;
    border-radius: 16px;
    border: 1.5px solid rgba(255,255,255,0.07);
    background: var(--surface2);
    color: var(--muted);
    cursor: pointer;
    font-family: var(--font-head);
    font-size: 0.92rem;
    font-weight: 700;
    transition: all 0.25s;
    text-align: center;
    display: flex; flex-direction: column; align-items: center; gap: 8px;
  }

  .role-btn .role-icon { font-size: 2rem; }

  .role-btn:hover {
    border-color: rgba(91,155,255,0.4);
    color: var(--accent);
    background: rgba(91,155,255,0.06);
    transform: translateY(-2px);
  }

  .role-btn.active {
    border-color: var(--accent);
    color: var(--text);
    background: rgba(91,155,255,0.1);
    box-shadow: 0 0 24px rgba(91,155,255,0.18), 0 0 0 1px rgba(91,155,255,0.1) inset;
  }

  .login-form { display: flex; flex-direction: column; gap: 16px; }

  .login-form label {
    display: block;
    font-size: 0.74rem;
    font-weight: 600;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.8px;
    margin-bottom: 6px;
  }

  .login-form input {
    width: 100%;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.09);
    border-radius: 11px;
    color: var(--text);
    padding: 12px 16px;
    font-family: var(--font-body);
    font-size: 0.9rem;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s, background 0.2s;
  }

  .login-form input:focus {
    border-color: rgba(91,155,255,0.5);
    background: rgba(91,155,255,0.05);
    box-shadow: 0 0 0 3px rgba(91,155,255,0.1);
  }

  .login-submit {
    width: 100%;
    background: var(--gradient);
    border: none; cursor: pointer;
    color: white;
    padding: 14px;
    border-radius: 12px;
    font-family: var(--font-head);
    font-size: 0.92rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    transition: opacity 0.2s, transform 0.15s, box-shadow 0.2s;
    margin-top: 4px;
  }

  .login-submit:hover { opacity: 0.9; transform: translateY(-2px); box-shadow: 0 8px 24px rgba(91,155,255,0.3); }

  .login-error {
    color: #ff5050;
    font-size: 0.8rem;
    text-align: center;
    min-height: 20px;
    margin-top: -6px;
  }

  /* ===================== MAIN APP ===================== */
  #mainApp { display: none; }

  /* ===================== NAV ===================== */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
    background: rgba(5,6,14,0.9);
    backdrop-filter: blur(24px);
    border-bottom: 1px solid rgba(91,155,255,0.1);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 40px;
    height: 64px;
    box-shadow: 0 1px 30px rgba(0,0,0,0.4);
  }

  .nav-logo {
    font-family: var(--font-head);
    font-size: 1.18rem;
    font-weight: 800;
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    letter-spacing: -0.5px;
    white-space: nowrap;
  }

  .nav-links {
    display: flex; gap: 2px; list-style: none;
    align-items: center;
  }

  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.82rem;
    font-weight: 500;
    padding: 7px 15px;
    border-radius: 9px;
    transition: all 0.2s;
    letter-spacing: 0.2px;
    cursor: pointer;
  }

  .nav-links a:hover {
    color: var(--text);
    background: rgba(91,155,255,0.1);
  }

  .nav-links a.active {
    color: var(--accent);
    background: rgba(91,155,255,0.12);
    box-shadow: 0 0 0 1px rgba(91,155,255,0.15);
  }

  .admin-only { display: none; }

  .nav-user-info {
    display: flex; align-items: center; gap: 10px;
    font-size: 0.8rem; color: var(--muted);
  }

  .nav-user-badge {
    background: rgba(91,155,255,0.12);
    border: 1px solid rgba(91,155,255,0.25);
    border-radius: 100px;
    padding: 4px 14px;
    font-size: 0.73rem;
    color: var(--accent);
    font-weight: 700;
    letter-spacing: 0.3px;
  }

  .logout-btn {
    background: rgba(255,80,80,0.08);
    border: 1px solid rgba(255,80,80,0.18);
    color: #ff6060;
    cursor: pointer;
    padding: 6px 14px;
    border-radius: 9px;
    font-size: 0.74rem;
    font-family: var(--font-body);
    font-weight: 600;
    transition: all 0.2s;
    letter-spacing: 0.2px;
  }

  .logout-btn:hover { background: rgba(255,80,80,0.18); transform: translateY(-1px); }

  /* ===================== PAGES ===================== */
  .page {
    display: none;
    padding-top: 64px;
    min-height: 100vh;
  }

  .page.active { display: block; }

  /* ===================== HERO ===================== */
  #homePage {
    display: none;
    padding-top: 64px;
    min-height: 100vh;
  }

  #homePage.active { display: flex; flex-direction: column; }

  .hero-section {
    min-height: calc(100vh - 64px);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    padding: 60px 40px 60px;
    position: relative;
    overflow: hidden;
  }

  .hero-bg-orb {
    position: absolute; border-radius: 50%; filter: blur(90px); pointer-events: none;
  }
  .orb1 { width: 600px; height: 600px; background: rgba(91,155,255,0.1); top: -150px; left: -120px; }
  .orb2 { width: 450px; height: 450px; background: rgba(176,111,255,0.09); bottom: 0; right: -60px; }
  .orb3 { width: 320px; height: 320px; background: rgba(0,240,204,0.07); top: 30%; left: 42%; }

  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(79,142,247,0.1);
    border: 1px solid rgba(79,142,247,0.25);
    border-radius: 100px;
    padding: 5px 14px 5px 8px;
    font-size: 0.75rem;
    color: var(--accent);
    margin-bottom: 28px;
    font-weight: 500;
    letter-spacing: 0.4px;
  }

  .badge-dot {
    width: 7px; height: 7px; border-radius: 50%;
    background: var(--accent);
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%,100%{ box-shadow: 0 0 0 0 rgba(79,142,247,0.4); }
    50%{ box-shadow: 0 0 0 6px rgba(79,142,247,0); }
  }

  .hero-title {
    font-family: var(--font-head);
    font-size: clamp(2.4rem, 5vw, 4rem);
    font-weight: 800;
    text-align: center;
    line-height: 1.1;
    letter-spacing: -1.5px;
    margin-bottom: 18px;
    max-width: 780px;
  }

  .hero-title span {
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-sub {
    color: var(--muted);
    text-align: center;
    max-width: 520px;
    font-size: 1rem;
    margin-bottom: 44px;
    font-weight: 300;
  }

  /* ===================== SEARCH ===================== */
  .search-container {
    width: 100%; max-width: 600px;
    position: relative;
    margin-bottom: 16px;
  }

  .search-bar {
    width: 100%;
    padding: 16px 60px 16px 22px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 14px;
    color: var(--text);
    font-family: var(--font-body);
    font-size: 0.95rem;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
  }

  .search-bar:focus {
    border-color: rgba(79,142,247,0.5);
    box-shadow: 0 0 0 3px rgba(79,142,247,0.1);
  }

  .search-bar::placeholder { color: var(--muted); }

  .search-btn {
    position: absolute; right: 10px; top: 50%; transform: translateY(-50%);
    background: var(--gradient);
    border: none; cursor: pointer;
    width: 38px; height: 38px; border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    color: white; font-size: 1rem;
    transition: opacity 0.2s, transform 0.2s;
  }

  .search-btn:hover { opacity: 0.85; transform: translateY(-50%) scale(1.05); }

  .search-tags {
    display: flex; flex-wrap: wrap; gap: 8px; justify-content: center;
    margin-bottom: 0;
  }

  .tag {
    padding: 5px 14px;
    border-radius: 100px;
    border: 1px solid var(--border);
    font-size: 0.78rem;
    color: var(--muted);
    cursor: pointer;
    transition: all 0.2s;
    background: var(--surface);
  }

  .tag:hover {
    border-color: var(--accent);
    color: var(--accent);
    background: rgba(79,142,247,0.08);
  }

  /* ===================== SECTIONS ===================== */
  .section-inner {
    padding: 80px 40px;
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-label {
    font-size: 0.72rem;
    font-weight: 600;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 10px;
    font-family: var(--font-head);
  }

  .section-title {
    font-family: var(--font-head);
    font-size: clamp(1.6rem, 3vw, 2.2rem);
    font-weight: 800;
    letter-spacing: -0.8px;
    margin-bottom: 10px;
  }

  .section-sub {
    color: var(--muted);
    max-width: 500px;
    margin-bottom: 40px;
    font-size: 0.93rem;
  }

  /* ===================== FILTERS ===================== */
  .filters-bar {
    display: flex; flex-wrap: wrap; gap: 14px;
    align-items: center;
    margin-bottom: 32px;
    padding: 20px 24px;
    background: linear-gradient(135deg, rgba(91,155,255,0.05) 0%, rgba(176,111,255,0.04) 100%);
    border: 1px solid rgba(91,155,255,0.12);
    border-radius: 16px;
  }

  .filter-group { display: flex; flex-direction: column; gap: 4px; min-width: 140px; }
  .filter-group label { font-size: 0.72rem; color: var(--muted); letter-spacing: 0.5px; text-transform: uppercase; font-weight: 600; }

  .filter-group select, .filter-group input[type="range"] {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 8px;
    color: var(--text);
    padding: 6px 10px;
    font-family: var(--font-body);
    font-size: 0.83rem;
    outline: none;
    cursor: pointer;
  }

  .filter-group select:focus { border-color: var(--accent); }

  .range-val {
    font-size: 0.75rem;
    color: var(--accent);
    font-weight: 600;
  }

  .filter-btn {
    background: var(--gradient);
    border: none; cursor: pointer;
    color: white;
    padding: 8px 20px;
    border-radius: 9px;
    font-family: var(--font-body);
    font-size: 0.83rem;
    font-weight: 600;
    align-self: flex-end;
    transition: opacity 0.2s;
    margin-top: 16px;
  }

  .filter-btn:hover { opacity: 0.85; }

  /* ===================== PRODUCT GRID ===================== */
  .products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 22px;
  }

  .product-card {
    background: linear-gradient(145deg, #0e1022 0%, #0c0f1f 100%);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 20px;
    overflow: hidden;
    transition: transform 0.28s cubic-bezier(0.34,1.56,0.64,1), box-shadow 0.28s, border-color 0.28s;
    cursor: pointer;
    position: relative;
    animation: fadeUp 0.45s ease both;
  }

  .product-card:hover {
    transform: translateY(-8px) scale(1.01);
    box-shadow: 0 24px 60px rgba(0,0,0,0.55), 0 0 40px rgba(91,155,255,0.1);
    border-color: rgba(91,155,255,0.35);
  }

  .card-img-wrap {
    background: var(--surface);
    height: 180px;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
    position: relative;
  }

  .card-img-wrap img {
    width: 100%; height: 100%;
    object-fit: cover;
    transition: transform 0.4s;
  }

  .product-card:hover .card-img-wrap img { transform: scale(1.05); }

  .card-cat-badge {
    position: absolute; top: 10px; left: 10px;
    background: rgba(7,8,15,0.7);
    backdrop-filter: blur(8px);
    border: 1px solid var(--border);
    padding: 3px 10px;
    border-radius: 100px;
    font-size: 0.68rem;
    color: var(--muted);
    font-weight: 600;
    letter-spacing: 0.5px;
    text-transform: uppercase;
  }

  .card-body { padding: 18px 18px 14px; }

  .card-name {
    font-family: var(--font-head);
    font-size: 0.95rem;
    font-weight: 700;
    margin-bottom: 4px;
    letter-spacing: -0.3px;
  }

  .card-desc {
    color: var(--muted);
    font-size: 0.78rem;
    margin-bottom: 12px;
    line-height: 1.5;
  }

  .card-rating {
    display: flex; align-items: center; gap: 6px;
    margin-bottom: 12px;
  }

  .stars { color: var(--gold); font-size: 0.78rem; letter-spacing: 1px; }
  .rating-num { font-size: 0.78rem; color: var(--muted); }

  .card-price-row {
    display: flex; align-items: center; justify-content: space-between;
    margin-bottom: 14px;
  }

  .card-price {
    font-family: var(--font-head);
    font-size: 1.15rem;
    font-weight: 800;
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .buy-links { display: flex; gap: 8px; }

  .buy-btn {
    text-decoration: none;
    font-size: 0.72rem;
    font-weight: 600;
    padding: 5px 12px;
    border-radius: 7px;
    transition: all 0.2s;
    letter-spacing: 0.3px;
  }

  .amazon-btn {
    background: rgba(255,153,0,0.12);
    border: 1px solid rgba(255,153,0,0.3);
    color: #ff9900;
  }

  .amazon-btn:hover { background: rgba(255,153,0,0.22); }

  .flipkart-btn {
    background: rgba(64,124,248,0.12);
    border: 1px solid rgba(64,124,248,0.3);
    color: #407cf8;
  }

  .flipkart-btn:hover { background: rgba(64,124,248,0.22); }

  /* ===================== PRICE COMPARISON ===================== */
  .price-table-wrap {
    overflow-x: auto;
    border-radius: 14px;
    border: 1px solid var(--border);
    margin-bottom: 40px;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    background: var(--card-bg);
    font-size: 0.88rem;
  }

  thead th {
    background: var(--surface2);
    padding: 14px 18px;
    text-align: left;
    font-family: var(--font-head);
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--muted);
    border-bottom: 1px solid var(--border);
  }

  tbody tr {
    border-bottom: 1px solid var(--border);
    transition: background 0.15s;
  }

  tbody tr:last-child { border-bottom: none; }
  tbody tr:hover { background: var(--surface2); }
  tbody td { padding: 13px 18px; color: var(--text); }

  .price-lowest { color: var(--accent3); font-weight: 700; font-size: 0.9rem; }
  .price-mid { color: var(--text); }
  .price-high { color: var(--muted); }

  .chart-container {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 28px;
    max-height: 400px;
  }

  /* ===================== MAP ===================== */
  .map-container {
    border-radius: 18px;
    overflow: hidden;
    border: 1px solid var(--border);
    height: 420px;
  }

  .map-container iframe {
    width: 100%;
    height: 100%;
    border: none;
    filter: invert(90%) hue-rotate(185deg) saturate(1.2);
  }

  /* ===================== ADMIN PANEL ===================== */
  .admin-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 32px;
  }

  @media (max-width: 768px) { .admin-grid { grid-template-columns: 1fr; } }

  .admin-form-card {
    background: linear-gradient(145deg, #0e1022 0%, #0c0e1e 100%);
    border: 1px solid rgba(176,111,255,0.18);
    border-radius: 20px;
    padding: 32px;
    box-shadow: 0 8px 40px rgba(0,0,0,0.4), 0 0 60px rgba(176,111,255,0.05);
  }

  .form-title {
    font-family: var(--font-head);
    font-size: 1.05rem;
    font-weight: 700;
    margin-bottom: 24px;
    letter-spacing: -0.3px;
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .form-group { margin-bottom: 16px; }

  .form-group label {
    display: block;
    font-size: 0.74rem;
    font-weight: 600;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.8px;
    margin-bottom: 6px;
  }

  .form-group input, .form-group select, .form-group textarea {
    width: 100%;
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 9px;
    color: var(--text);
    padding: 10px 14px;
    font-family: var(--font-body);
    font-size: 0.88rem;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
  }

  .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
    border-color: rgba(79,142,247,0.5);
    box-shadow: 0 0 0 3px rgba(79,142,247,0.1);
  }

  .form-group textarea { resize: vertical; min-height: 80px; }

  .submit-btn {
    width: 100%;
    background: var(--gradient);
    border: none; cursor: pointer;
    color: white;
    padding: 12px;
    border-radius: 10px;
    font-family: var(--font-head);
    font-size: 0.88rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    transition: opacity 0.2s, transform 0.15s;
    margin-top: 6px;
  }

  .submit-btn:hover { opacity: 0.88; transform: translateY(-1px); }

  .admin-preview {
    background: linear-gradient(145deg, #0e1022 0%, #0c0e1e 100%);
    border: 1px solid rgba(91,155,255,0.15);
    border-radius: 20px;
    padding: 32px;
    box-shadow: 0 8px 40px rgba(0,0,0,0.4);
  }

  .admin-preview-title {
    font-family: var(--font-head);
    font-size: 1.05rem;
    font-weight: 700;
    margin-bottom: 20px;
    color: var(--text);
  }

  .admin-product-list { display: flex; flex-direction: column; gap: 12px; }

  .admin-product-item {
    display: flex; align-items: center; gap: 14px;
    background: var(--surface2);
    border-radius: 12px;
    padding: 12px 14px;
    border: 1px solid var(--border);
    font-size: 0.85rem;
    transition: border-color 0.2s;
  }

  .admin-product-item:hover { border-color: rgba(79,142,247,0.3); }

  .admin-product-item img {
    width: 44px; height: 44px;
    object-fit: cover;
    border-radius: 8px;
    background: var(--surface);
  }

  .admin-item-info { flex: 1; }
  .admin-item-name { font-weight: 600; font-size: 0.86rem; }
  .admin-item-price { color: var(--accent); font-size: 0.78rem; font-weight: 600; }

  .admin-delete {
    background: rgba(255,80,80,0.1);
    border: 1px solid rgba(255,80,80,0.2);
    color: #ff5050;
    cursor: pointer;
    padding: 5px 10px;
    border-radius: 7px;
    font-size: 0.75rem;
    transition: all 0.2s;
  }

  .admin-delete:hover { background: rgba(255,80,80,0.2); }

  /* ===================== TOAST ===================== */
  .toast {
    position: fixed; bottom: 30px; right: 30px;
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 14px 20px;
    display: flex; align-items: center; gap: 12px;
    font-size: 0.85rem;
    z-index: 9999;
    transform: translateY(80px);
    opacity: 0;
    transition: all 0.3s cubic-bezier(0.175,0.885,0.32,1.275);
    min-width: 240px;
    box-shadow: 0 8px 30px rgba(0,0,0,0.4);
  }

  .toast.show { transform: translateY(0); opacity: 1; }
  .toast-icon { font-size: 1.1rem; }
  .toast-text { font-weight: 500; }

  /* ===================== FOOTER ===================== */
  footer {
    text-align: center;
    padding: 30px;
    color: var(--muted);
    font-size: 0.78rem;
    border-top: 1px solid var(--border);
    letter-spacing: 0.3px;
  }

  footer span {
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    font-weight: 600;
  }

  /* ===================== EMPTY STATE ===================== */
  .empty-state {
    grid-column: 1/-1;
    text-align: center;
    padding: 60px 20px;
    color: var(--muted);
  }

  .empty-icon { font-size: 3rem; margin-bottom: 12px; opacity: 0.5; }
  .empty-text { font-size: 0.9rem; }

  /* ===================== RESPONSIVE ===================== */
  @media (max-width: 768px) {
    nav { padding: 0 20px; }
    .nav-links { display: none; }
    .section-inner { padding: 60px 20px; }
    .hero-section { padding: 60px 20px; }
    .filters-bar { flex-direction: column; }
    .filter-group { min-width: 100%; }
    .login-box { margin: 20px; padding: 32px 24px; }
  }

  /* ===================== ANIMATIONS ===================== */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .fade-up { animation: fadeUp 0.55s ease both; }

  .product-card:nth-child(1) { animation-delay: 0.05s; }
  .product-card:nth-child(2) { animation-delay: 0.1s; }
  .product-card:nth-child(3) { animation-delay: 0.15s; }
  .product-card:nth-child(4) { animation-delay: 0.2s; }
  .product-card:nth-child(5) { animation-delay: 0.25s; }
  .product-card:nth-child(6) { animation-delay: 0.3s; }

  .section-divider {
    width: 100%; height: 1px;
    background: var(--border);
    max-width: 1200px;
    margin: 0 auto;
  }

  .rec-ribbon {
    position: absolute; top: 10px; right: 10px;
    background: linear-gradient(135deg, #b06fff, #5b9bff);
    color: white;
    font-size: 0.65rem;
    font-weight: 700;
    padding: 3px 10px;
    border-radius: 100px;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    box-shadow: 0 2px 10px rgba(176,111,255,0.4);
  }

  .welcome-banner {
    background: rgba(91,155,255,0.08);
    border: 1px solid rgba(91,155,255,0.2);
    border-radius: 100px;
    padding: 8px 22px;
    font-size: 0.8rem;
    color: var(--accent);
    margin-bottom: 24px;
    text-align: center;
    font-weight: 500;
    letter-spacing: 0.2px;
  }

  .admin-page-header {
    background: linear-gradient(135deg, rgba(176,111,255,0.1) 0%, rgba(91,155,255,0.08) 100%);
    border: 1px solid rgba(176,111,255,0.2);
    border-radius: 16px;
    padding: 20px 28px;
    margin-bottom: 36px;
    display: flex; align-items: center; gap: 16px;
  }

  .admin-page-header .admin-avatar {
    width: 48px; height: 48px;
    background: linear-gradient(135deg, #b06fff, #5b9bff);
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.4rem;
    flex-shrink: 0;
  }

  .admin-page-header h3 {
    font-family: var(--font-head);
    font-size: 1rem;
    font-weight: 700;
    margin-bottom: 2px;
  }

  .admin-page-header p {
    font-size: 0.78rem;
    color: var(--muted);
  }
</style>
</head>
<body>

<!-- ==================== LOGIN PAGE ==================== -->
<div id="loginPage">
  <div class="login-orb lorb1"></div>
  <div class="login-orb lorb2"></div>
  <div class="login-orb lorb3"></div>

  <div class="login-box">
    <div class="login-logo">⚡ AI Recommender</div>
    <div class="login-subtitle">Your smart product discovery platform</div>

    <div class="role-select">
      <button class="role-btn active" id="roleUser" onclick="selectRole('user')">
        <span class="role-icon">👤</span>
        User
      </button>
      <button class="role-btn" id="roleAdmin" onclick="selectRole('admin')">
        <span class="role-icon">🔐</span>
        Admin
      </button>
    </div>

    <div id="userForm" class="login-form">
      <div>
        <label>Mobile Number</label>
        <input type="tel" id="userPhone" placeholder="Enter your mobile number" maxlength="10"/>
      </div>
      <div>
        <label>Location</label>
        <input type="text" id="userLocation" placeholder="Enter your city / area"/>
      </div>
      <div class="login-error" id="userError"></div>
      <button class="login-submit" onclick="loginUser()">Enter as User →</button>
    </div>

    <div id="adminForm" class="login-form" style="display:none;">
      <div>
        <label>Username</label>
        <input type="text" id="adminUsername" placeholder="Enter admin username"/>
      </div>
      <div>
        <label>Password</label>
        <input type="password" id="adminPassword" placeholder="Enter admin password" onkeydown="if(event.key==='Enter') loginAdmin()"/>
      </div>
      <div class="login-error" id="adminError"></div>
      <button class="login-submit" onclick="loginAdmin()">Login as Admin →</button>
    </div>
  </div>
</div>

<!-- ==================== MAIN APP ==================== -->
<div id="mainApp">

  <!-- NAV -->
  <nav>
    <div class="nav-logo">⚡ AI Recommender</div>
    <ul class="nav-links" id="navLinks">
      <li><a onclick="showPage('home')" id="navHome" class="active">Home</a></li>
      <li><a onclick="showPage('products')" id="navProducts">Products</a></li>
      <li><a onclick="showPage('recommendations')" id="navRecommendations">Recommendations</a></li>
      <li><a onclick="showPage('pricecompare')" id="navPricecompare">Price Compare</a></li>
      <li><a onclick="showPage('nearbyshops')" id="navNearbyshops">Nearby Shops</a></li>
      <li class="admin-only"><a onclick="showPage('admin')" id="navAdmin">Admin Panel</a></li>
    </ul>
    <div class="nav-user-info">
      <span class="nav-user-badge" id="navUserBadge">User</span>
      <span id="navUserName" style="font-size:0.8rem;color:var(--muted);"></span>
      <button class="logout-btn" onclick="logout()">Logout</button>
    </div>
  </nav>

  <!-- HOME PAGE -->
  <div id="homePage" class="active" style="display:flex;flex-direction:column;padding-top:64px;min-height:100vh;">
    <div class="hero-section">
      <div class="hero-bg-orb orb1"></div>
      <div class="hero-bg-orb orb2"></div>
      <div class="hero-bg-orb orb3"></div>

      <div class="welcome-banner fade-up" id="welcomeBanner">👋 Welcome! You are logged in.</div>

      <div class="hero-badge fade-up" style="animation-delay:0.05s">
        <span class="badge-dot"></span>
        AI-Powered · Real-time Recommendations
      </div>

      <h1 class="hero-title fade-up" style="animation-delay:0.1s">
        Find the <span>Perfect Product</span><br/>with AI Intelligence
      </h1>

      <p class="hero-sub fade-up" style="animation-delay:0.2s">
        Search from thousands of products. Our AI engine recommends the best matches based on your needs, budget, and preferences.
      </p>

      <div class="search-container fade-up" style="animation-delay:0.3s">
        <input type="text" id="searchInput" class="search-bar"
          placeholder="Search: mobile, laptop, shoes, beauty, sports, appliance..."
          oninput="liveSearch(this.value)"
          onkeydown="if(event.key==='Enter') doSearch()" />
        <button class="search-btn" onclick="doSearch()">🔍</button>
      </div>

      <div class="search-tags fade-up" style="animation-delay:0.4s">
        <span class="tag" onclick="quickSearch('Mobile')">📱 Mobile</span>
        <span class="tag" onclick="quickSearch('Laptop')">💻 Laptop</span>
        <span class="tag" onclick="quickSearch('Headphones')">🎧 Headphones</span>
        <span class="tag" onclick="quickSearch('Smart Watch')">⌚ Smart Watch</span>
        <span class="tag" onclick="quickSearch('Shoes')">👟 Shoes</span>
        <span class="tag" onclick="quickSearch('Beauty')">💄 Beauty</span>
        <span class="tag" onclick="quickSearch('Sports')">🏅 Sports</span>
        <span class="tag" onclick="quickSearch('Appliance')">🏠 Home Appliance</span>
      </div>
    </div>
    <footer>Built with ❤️ · <span>AI Product Recommendation System</span> · Final Year Project</footer>
  </div>

  <!-- PRODUCTS PAGE -->
  <div id="productsPage" class="page">
    <div class="section-inner">
      <div class="section-label">Browse All</div>
      <h2 class="section-title">All Products</h2>
      <p class="section-sub">Explore our full catalogue of curated products across all categories.</p>

      <div class="filters-bar">
        <div class="filter-group">
          <label>Category</label>
          <select id="filterCategory" onchange="applyFilters()">
            <option value="all">All Categories</option>
            <option value="mobile">Mobile</option>
            <option value="laptop">Laptop</option>
            <option value="headphones">Headphones</option>
            <option value="watch">Smart Watch</option>
            <option value="shoes">Shoes</option>
            <option value="beauty">Beauty</option>
            <option value="sports">Sports</option>
            <option value="appliance">Home Appliance</option>
          </select>
        </div>
        <div class="filter-group">
          <label>Max Price (₹) <span class="range-val" id="priceVal">200000</span></label>
          <input type="range" id="filterPrice" min="500" max="200000" value="200000" step="500"
            oninput="document.getElementById('priceVal').textContent=parseInt(this.value).toLocaleString(); applyFilters()"/>
        </div>
        <div class="filter-group">
          <label>Min Rating</label>
          <select id="filterRating" onchange="applyFilters()">
            <option value="0">Any Rating</option>
            <option value="3">3★ & above</option>
            <option value="4">4★ & above</option>
            <option value="4.5">4.5★ & above</option>
          </select>
        </div>
        <div class="filter-group">
          <label>Sort By</label>
          <select id="filterSort" onchange="applyFilters()">
            <option value="default">Default</option>
            <option value="price-asc">Price: Low to High</option>
            <option value="price-desc">Price: High to Low</option>
            <option value="rating">Highest Rated</option>
          </select>
        </div>
        <button class="filter-btn" onclick="resetFilters()">↺ Reset</button>
      </div>

      <div class="products-grid" id="productsGrid"></div>
    </div>
    <footer>Built with ❤️ · <span>AI Product Recommendation System</span> · Final Year Project</footer>
  </div>

  <!-- RECOMMENDATIONS PAGE -->
  <div id="recommendationsPage" class="page">
    <div class="section-inner">
      <div class="section-label">AI Engine</div>
      <h2 class="section-title">AI Recommendations</h2>
      <p class="section-sub" id="recSubtitle">Search for a product to see personalised AI recommendations.</p>

      <div class="search-container" style="margin-bottom:32px;">
        <input type="text" id="recSearchInput" class="search-bar"
          placeholder="Search: mobile, laptop, headphones..."
          onkeydown="if(event.key==='Enter') doRecSearch()" />
        <button class="search-btn" onclick="doRecSearch()">🔍</button>
      </div>

      <div class="products-grid" id="recommendationsGrid">
        <div class="empty-state">
          <div class="empty-icon">🤖</div>
          <div class="empty-text">Enter a keyword above to activate AI recommendations.</div>
        </div>
      </div>
    </div>
    <footer>Built with ❤️ · <span>AI Product Recommendation System</span> · Final Year Project</footer>
  </div>

  <!-- PRICE COMPARE PAGE -->
  <div id="pricecomparePage" class="page">
    <div class="section-inner">
      <div class="section-label">Smart Shopping</div>
      <h2 class="section-title">Price Comparison</h2>
      <p class="section-sub" id="priceCompareSub">Compare prices across Amazon, Flipkart, and Local Shops to get the best deal.</p>

      <div class="search-container" style="margin-bottom:32px;">
        <input type="text" id="priceSearchInput" class="search-bar"
          placeholder="Search product to compare prices (e.g. shoes, laptop, beauty)..."
          onkeydown="if(event.key==='Enter') doPriceSearch()" />
        <button class="search-btn" onclick="doPriceSearch()">🔍</button>
      </div>

      <div class="price-table-wrap">
        <table id="priceTable">
          <thead>
            <tr>
              <th>Product</th>
              <th>Amazon (₹)</th>
              <th>Flipkart (₹)</th>
              <th>Local Shop (₹)</th>
              <th>Best Deal</th>
            </tr>
          </thead>
          <tbody id="priceTableBody"></tbody>
        </table>
      </div>

      <div class="chart-container">
        <canvas id="priceChart"></canvas>
      </div>
    </div>
    <footer>Built with ❤️ · <span>AI Product Recommendation System</span> · Final Year Project</footer>
  </div>

  <!-- NEARBY SHOPS PAGE -->
  <div id="nearbyshopsPage" class="page">
    <div class="section-inner">
      <div class="section-label">Location</div>
      <h2 class="section-title" id="nearbyShopsTitle">Nearby Shops</h2>
      <p class="section-sub" id="nearbyShopsSub">Find the closest stores around you to compare and purchase in person.</p>

      <div id="nearbyShopsBadge" style="display:none;margin-bottom:24px;">
        <span id="nearbyShopsBadgeText" style="
          display:inline-flex;align-items:center;gap:8px;
          background:rgba(91,155,255,0.1);
          border:1px solid rgba(91,155,255,0.25);
          border-radius:100px;padding:7px 18px;
          font-size:0.82rem;color:var(--accent);font-weight:600;
        "></span>
      </div>

      <div class="map-container">
        <iframe id="nearbyShopsMap"
          src="https://www.google.com/maps/embed?pb=!1m16!1m12!1m3!1d3890.3512808!2d80.2707!3d13.0827!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!2m1!1selectronics+shops+near+me!5e0!3m2!1sen!2sin!4v1700000000000!5m2!1sen!2sin"
          allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade">
        </iframe>
      </div>
    </div>
    <footer>Built with ❤️ · <span>AI Product Recommendation System</span> · Final Year Project</footer>
  </div>

  <!-- ADMIN PANEL PAGE -->
  <div id="adminPage" class="page">
    <div class="section-inner">
      <div class="section-label">Management</div>
      <h2 class="section-title">Admin Panel</h2>
      <p class="section-sub">Add new products to the catalogue. They'll appear instantly in the product grid.</p>

      <div class="admin-page-header">
        <div class="admin-avatar">🔐</div>
        <div>
          <h3>Welcome, Admin <span id="adminWelcomeName"></span></h3>
          <p>You have full access to manage the product catalogue below.</p>
        </div>
      </div>

      <div class="admin-grid">
        <div class="admin-form-card">
          <div class="form-title">➕ Add New Product</div>
          <div class="form-group">
            <label>Product Name</label>
            <input type="text" id="adminName" placeholder="e.g. Samsung Galaxy S24" />
          </div>
          <div class="form-group">
            <label>Category</label>
            <select id="adminCategory">
              <option value="mobile">Mobile</option>
              <option value="laptop">Laptop</option>
              <option value="headphones">Headphones</option>
              <option value="watch">Smart Watch</option>
              <option value="shoes">Shoes</option>
              <option value="beauty">Beauty</option>
              <option value="sports">Sports</option>
              <option value="appliance">Home Appliance</option>
            </select>
          </div>
          <div class="form-group">
            <label>Image URL</label>
            <input type="text" id="adminImage" placeholder="https://example.com/image.jpg" />
          </div>
          <div class="form-group">
            <label>Price (₹)</label>
            <input type="number" id="adminPrice" placeholder="e.g. 49999" />
          </div>
          <div class="form-group">
            <label>Rating (1-5)</label>
            <input type="number" id="adminRating" min="1" max="5" step="0.1" placeholder="e.g. 4.5" />
          </div>
          <div class="form-group">
            <label>Description</label>
            <textarea id="adminDesc" placeholder="Short product description..."></textarea>
          </div>
          <div class="form-group">
            <label>Amazon Link</label>
            <input type="text" id="adminAmazon" placeholder="https://amazon.in/..." />
          </div>
          <div class="form-group">
            <label>Flipkart Link</label>
            <input type="text" id="adminFlipkart" placeholder="https://flipkart.com/..." />
          </div>
          <button class="submit-btn" onclick="addAdminProduct()">Add Product to Catalogue</button>
        </div>

        <div class="admin-preview">
          <div class="admin-preview-title">📦 Products in Catalogue (<span id="productCount">0</span>)</div>
          <div class="admin-product-list" id="adminProductList"></div>
        </div>
      </div>
    </div>
    <footer>Built with ❤️ · <span>AI Product Recommendation System</span> · Final Year Project</footer>
  </div>

</div><!-- end #mainApp -->

<!-- TOAST -->
<div class="toast" id="toast">
  <span class="toast-icon" id="toastIcon">✅</span>
  <span class="toast-text" id="toastText">Done!</span>
</div>

<!-- ==================== JAVASCRIPT ==================== -->
<script>

/* ============================================================
   PRODUCT DATABASE
   ============================================================ */
let products = [
  { id:1,  name:"iPhone 15 Pro",               category:"mobile",     image:"https://images.unsplash.com/photo-1695048133142-1a20484d2569?w=600&q=80",  price:134900, rating:4.8, description:"A17 Pro chip, titanium design, 48MP camera, Action Button.",           amazon:"https://www.amazon.in/s?k=iPhone+15+Pro",              flipkart:"https://www.flipkart.com/search?q=iphone+15+pro",          tags:["mobile","apple","iphone","smartphone","ios"] },
  { id:2,  name:"Samsung Galaxy S24 Ultra",    category:"mobile",     image:"https://images.unsplash.com/photo-1706899462441-1b8d9ab59c78?w=600&q=80",  price:129999, rating:4.7, description:"200MP camera, built-in S Pen, 5000mAh, Snapdragon 8 Gen 3.",       amazon:"https://www.amazon.in/s?k=Samsung+Galaxy+S24+Ultra",   flipkart:"https://www.flipkart.com/search?q=samsung+galaxy+s24+ultra",tags:["mobile","samsung","galaxy","android","smartphone"] },
  { id:3,  name:"Dell XPS 15 Laptop",         category:"laptop",     image:"https://images.unsplash.com/photo-1588872657578-7efd1f1555ed?w=600&q=80",  price:149999, rating:4.6, description:"Core i7, 16GB RAM, 512GB SSD, OLED 4K display, 2-year warranty.",  amazon:"https://www.amazon.in/s?k=Dell+XPS+15",                flipkart:"https://www.flipkart.com/search?q=dell+xps+15",            tags:["laptop","dell","notebook","computer","windows"] },
  { id:4,  name:"MacBook Air M3",             category:"laptop",     image:"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=600&q=80",  price:114900, rating:4.9, description:"M3 chip, 18hr battery, 13.6-inch Liquid Retina, feather-light.",    amazon:"https://www.amazon.in/s?k=MacBook+Air+M3",             flipkart:"https://www.flipkart.com/search?q=macbook+air+m3",         tags:["laptop","apple","macbook","mac","computer"] },
  { id:5,  name:"Sony WH-1000XM5",            category:"headphones", image:"https://images.unsplash.com/photo-1618366712010-f4ae9c647dcb?w=600&q=80",  price:29990,  rating:4.8, description:"Industry-best ANC, 30hr battery, multipoint, LDAC Hi-Res Audio.", amazon:"https://www.amazon.in/s?k=Sony+WH-1000XM5",            flipkart:"https://www.flipkart.com/search?q=sony+wh1000xm5",         tags:["headphones","sony","wireless","noise cancelling","audio"] },
  { id:6,  name:"Bose QuietComfort 45",       category:"headphones", image:"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600&q=80",  price:24990,  rating:4.6, description:"Legendary Bose ANC, 24hr battery, TriPort acoustic, USB-C.",       amazon:"https://www.amazon.in/s?k=Bose+QuietComfort+45",       flipkart:"https://www.flipkart.com/search?q=bose+quietcomfort+45",   tags:["headphones","bose","wireless","noise cancelling","audio"] },
  { id:7,  name:"Apple Watch Series 9",       category:"watch",      image:"https://images.unsplash.com/photo-1434494878577-86c23bcb06b9?w=600&q=80",  price:41900,  rating:4.7, description:"S9 chip, Double Tap, Always-On Retina, crash detection.",          amazon:"https://www.amazon.in/s?k=Apple+Watch+Series+9",       flipkart:"https://www.flipkart.com/search?q=apple+watch+series+9",   tags:["watch","smart watch","apple","wearable","fitness"] },
  { id:8,  name:"Samsung Galaxy Watch 6",     category:"watch",      image:"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600&q=80",  price:28999,  rating:4.5, description:"Advanced sleep coaching, 3nm Exynos W930, sapphire crystal.",     amazon:"https://www.amazon.in/s?k=Samsung+Galaxy+Watch+6",     flipkart:"https://www.flipkart.com/search?q=samsung+galaxy+watch+6", tags:["watch","smart watch","samsung","wearable","fitness"] },
  { id:9,  name:"Nike Air Max 270",           category:"shoes",      image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=600&q=80",    price:12995,  rating:4.4, description:"Max Air heel unit, breathable mesh upper, foam midsole cushion.",  amazon:"https://www.amazon.in/s?k=Nike+Air+Max+270",           flipkart:"https://www.flipkart.com/search?q=nike+air+max+270",       tags:["shoes","nike","sneakers","running","sport"] },
  { id:10, name:"Adidas Ultraboost 23",       category:"shoes",      image:"https://images.unsplash.com/photo-1608231387042-66d1773070a5?w=600&q=80",  price:11999,  rating:4.6, description:"Boost midsole, Primeknit+ upper, Continental rubber outsole.",     amazon:"https://www.amazon.in/s?k=Adidas+Ultraboost+23",       flipkart:"https://www.flipkart.com/search?q=adidas+ultraboost",      tags:["shoes","adidas","sneakers","running","sport"] },
  { id:11, name:"OnePlus 12",                 category:"mobile",     image:"https://images.unsplash.com/photo-1598327105666-5b89351aff97?w=600&q=80",  price:64999,  rating:4.5, description:"Snapdragon 8 Gen 3, 50MP Hasselblad, 100W SUPERVOOC charge.",     amazon:"https://www.amazon.in/s?k=OnePlus+12",                 flipkart:"https://www.flipkart.com/search?q=oneplus+12",             tags:["mobile","oneplus","android","smartphone"] },
  { id:12, name:"HP Pavilion 15",             category:"laptop",     image:"https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=600&q=80",  price:62990,  rating:4.2, description:"AMD Ryzen 5, 8GB RAM, 512GB SSD, FHD IPS anti-glare display.",    amazon:"https://www.amazon.in/s?k=HP+Pavilion+15",             flipkart:"https://www.flipkart.com/search?q=hp+pavilion+15",         tags:["laptop","hp","notebook","windows","computer"] },
  { id:13, name:"Lakme Absolute Skin Natural Mousse", category:"beauty", image:"https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=600&q=80", price:449, rating:4.3, description:"SPF 8, lightweight mousse foundation, natural finish, 16hr coverage.", amazon:"https://www.amazon.in/s?k=Lakme+Absolute+Mousse", flipkart:"https://www.flipkart.com/search?q=lakme+absolute+mousse", tags:["beauty","makeup","foundation","lakme","face","cosmetics"] },
  { id:14, name:"Maybelline Fit Me Foundation", category:"beauty",   image:"https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=600&q=80",  price:399,    rating:4.5, description:"Matte+poreless formula, 40 shades, oil-control, 12hr wear.",       amazon:"https://www.amazon.in/s?k=Maybelline+Fit+Me+Foundation",flipkart:"https://www.flipkart.com/search?q=maybelline+fit+me",      tags:["beauty","makeup","foundation","maybelline","face","cosmetics"] },
  { id:15, name:"The Ordinary Niacinamide 10%", category:"beauty",  image:"https://images.unsplash.com/photo-1571781926291-c477ebfd024b?w=600&q=80",  price:690,    rating:4.6, description:"Reduces blemishes, balances sebum, minimises pores, vegan formula.",amazon:"https://www.amazon.in/s?k=The+Ordinary+Niacinamide",   flipkart:"https://www.flipkart.com/search?q=the+ordinary+niacinamide",tags:["beauty","skincare","serum","niacinamide","face","ordinary"] },
  { id:16, name:"Cosco Synthetic Leather Football", category:"sports", image:"https://images.unsplash.com/photo-1614632537423-1e6c2e7e0aab?w=600&q=80", price:899, rating:4.2, description:"Size 5, synthetic leather, machine-stitched, all-surface play.", amazon:"https://www.amazon.in/s?k=Cosco+Football", flipkart:"https://www.flipkart.com/search?q=cosco+football", tags:["sports","football","soccer","cosco","outdoor","ball"] },
  { id:17, name:"Yonex Badminton Racket Astrox 7", category:"sports", image:"https://images.unsplash.com/photo-1626224583764-f87db24ac4ea?w=600&q=80", price:2499, rating:4.5, description:"Isometric frame, graphite shaft, attack-focused head-heavy balance.", amazon:"https://www.amazon.in/s?k=Yonex+Astrox+7", flipkart:"https://www.flipkart.com/search?q=yonex+astrox+7", tags:["sports","badminton","racket","yonex","indoor","shuttle"] },
  { id:18, name:"Boldfit Yoga Mat 6mm",       category:"sports",     image:"https://images.unsplash.com/photo-1588286840104-8957b019727f?w=600&q=80",  price:599,    rating:4.4, description:"6mm thick, non-slip surface, carrying strap included, eco-friendly.",amazon:"https://www.amazon.in/s?k=Boldfit+Yoga+Mat",           flipkart:"https://www.flipkart.com/search?q=boldfit+yoga+mat",       tags:["sports","yoga","mat","fitness","exercise","gym","boldfit"] },
  { id:19, name:"Philips Air Fryer HD9200",   category:"appliance",  image:"https://images.unsplash.com/photo-1585515320310-259814833e62?w=600&q=80",  price:6995,   rating:4.6, description:"4.1L capacity, Rapid Air technology, 90% less fat, digital touchscreen.",amazon:"https://www.amazon.in/s?k=Philips+Air+Fryer+HD9200", flipkart:"https://www.flipkart.com/search?q=philips+air+fryer",     tags:["appliance","home appliance","air fryer","philips","kitchen","cooking"] },
  { id:20, name:"LG 260L Frost Free Refrigerator", category:"appliance", image:"https://images.unsplash.com/photo-1571175443880-49e1d25b2bc5?w=600&q=80", price:28990, rating:4.5, description:"260L, smart inverter compressor, multi air flow, 10yr warranty.", amazon:"https://www.amazon.in/s?k=LG+260L+Refrigerator", flipkart:"https://www.flipkart.com/search?q=lg+260l+refrigerator", tags:["appliance","home appliance","refrigerator","fridge","lg","kitchen"] },
  { id:21, name:"Bosch 7kg Washing Machine",  category:"appliance",  image:"https://images.unsplash.com/photo-1626806787461-102c1bfaaea1?w=600&q=80",  price:32990,  rating:4.7, description:"7kg, front load, 1200 RPM, EcoSilence motor, 15 wash programs.",  amazon:"https://www.amazon.in/s?k=Bosch+7kg+Washing+Machine",  flipkart:"https://www.flipkart.com/search?q=bosch+7kg+washing+machine",tags:["appliance","home appliance","washing machine","bosch","laundry"] }
];

/* ============================================================
   PRICE COMPARISON DATA
   ============================================================ */
const priceComparisons = [
  { name:"iPhone 15 Pro",                    tags:["mobile","iphone","apple","ios","smartphone"],         amazon:134900, flipkart:131999, local:138000 },
  { name:"Samsung Galaxy S24 Ultra",         tags:["mobile","samsung","galaxy","android","smartphone"],   amazon:129999, flipkart:127499, local:133000 },
  { name:"OnePlus 12",                       tags:["mobile","oneplus","android","smartphone"],            amazon:64999,  flipkart:62999,  local:67000  },
  { name:"Dell XPS 15 Laptop",               tags:["laptop","dell","notebook","windows","computer"],      amazon:149999, flipkart:147000, local:155000 },
  { name:"MacBook Air M3",                   tags:["laptop","apple","macbook","mac","computer"],          amazon:114900, flipkart:112999, local:118000 },
  { name:"HP Pavilion 15",                   tags:["laptop","hp","notebook","windows","computer"],        amazon:62990,  flipkart:60999,  local:65000  },
  { name:"Sony WH-1000XM5",                  tags:["headphones","sony","wireless","audio","noise"],       amazon:29990,  flipkart:27990,  local:32000  },
  { name:"Bose QuietComfort 45",             tags:["headphones","bose","wireless","audio","noise"],       amazon:24990,  flipkart:23499,  local:26500  },
  { name:"Apple Watch Series 9",             tags:["watch","smart watch","apple","wearable","fitness"],   amazon:41900,  flipkart:40500,  local:44000  },
  { name:"Samsung Galaxy Watch 6",           tags:["watch","smart watch","samsung","wearable","fitness"], amazon:28999,  flipkart:27499,  local:30500  },
  { name:"Nike Air Max 270",                 tags:["shoes","nike","sneakers","running","sport"],          amazon:12995,  flipkart:11999,  local:13500  },
  { name:"Adidas Ultraboost 23",             tags:["shoes","adidas","sneakers","running","sport"],        amazon:11999,  flipkart:10999,  local:12500  },
  { name:"Lakme Absolute Mousse Foundation", tags:["beauty","makeup","foundation","lakme","cosmetics"],   amazon:449,    flipkart:399,    local:480    },
  { name:"Maybelline Fit Me Foundation",     tags:["beauty","makeup","foundation","maybelline","face"],   amazon:399,    flipkart:349,    local:420    },
  { name:"The Ordinary Niacinamide 10%",     tags:["beauty","skincare","serum","niacinamide","face"],     amazon:690,    flipkart:650,    local:720    },
  { name:"Cosco Synthetic Football",         tags:["sports","football","soccer","cosco","outdoor","ball"],amazon:899,    flipkart:799,    local:950    },
  { name:"Yonex Astrox 7 Badminton Racket",  tags:["sports","badminton","racket","yonex","indoor"],       amazon:2499,   flipkart:2299,   local:2699   },
  { name:"Boldfit Yoga Mat 6mm",             tags:["sports","yoga","mat","fitness","exercise","gym"],     amazon:599,    flipkart:499,    local:650    },
  { name:"Philips Air Fryer HD9200",         tags:["appliance","home appliance","air fryer","philips","kitchen"], amazon:6995, flipkart:6499, local:7500 },
  { name:"LG 260L Refrigerator",            tags:["appliance","home appliance","refrigerator","fridge","lg"],    amazon:28990, flipkart:27500, local:30000 },
  { name:"Bosch 7kg Washing Machine",        tags:["appliance","home appliance","washing machine","bosch","laundry"], amazon:32990, flipkart:31499, local:34500 }
];

let currentSearchQuery = '';

/* ============================================================
   AUTH
   ============================================================ */
const ADMIN_CREDENTIALS = { username:"admin", password:"admin123" };
let currentRole  = 'user';
let selectedRole = 'user';

function selectRole(role) {
  selectedRole = role;
  document.getElementById('roleUser').classList.toggle('active', role === 'user');
  document.getElementById('roleAdmin').classList.toggle('active', role === 'admin');
  document.getElementById('userForm').style.display  = role === 'user'  ? 'flex' : 'none';
  document.getElementById('adminForm').style.display = role === 'admin' ? 'flex' : 'none';
  document.getElementById('userError').textContent  = '';
  document.getElementById('adminError').textContent = '';
}

function loginUser() {
  const phone    = document.getElementById('userPhone').value.trim();
  const location = document.getElementById('userLocation').value.trim();
  if (!phone || phone.length < 10 || !/^\d+$/.test(phone)) {
    document.getElementById('userError').textContent = '⚠️ Enter a valid 10-digit mobile number.'; return;
  }
  if (!location) {
    document.getElementById('userError').textContent = '⚠️ Please enter your location.'; return;
  }
  currentRole = 'user';
  launchApp('User', phone);
}

function loginAdmin() {
  const username = document.getElementById('adminUsername').value.trim();
  const password = document.getElementById('adminPassword').value;
  if (username === ADMIN_CREDENTIALS.username && password === ADMIN_CREDENTIALS.password) {
    currentRole = 'admin';
    launchApp('Admin', username);
  } else {
    document.getElementById('adminError').textContent = '⚠️ Invalid username or password.';
  }
}

function launchApp(role, identifier) {
  document.getElementById('loginPage').style.display = 'none';
  document.getElementById('mainApp').style.display   = 'block';

  document.getElementById('navUserBadge').textContent = role;
  document.getElementById('navUserBadge').style.background =
    role === 'Admin' ? 'rgba(176,111,255,0.15)' : 'rgba(91,155,255,0.12)';
  document.getElementById('navUserBadge').style.color =
    role === 'Admin' ? '#b06fff' : 'var(--accent)';
  document.getElementById('navUserName').textContent = identifier;

  if (role === 'Admin') {
    document.getElementById('navHome').parentElement.style.display            = 'none';
    document.getElementById('navProducts').parentElement.style.display        = 'none';
    document.getElementById('navRecommendations').parentElement.style.display = 'none';
    document.getElementById('navPricecompare').parentElement.style.display    = 'none';
    document.getElementById('navNearbyshops').parentElement.style.display     = 'none';
    document.querySelectorAll('.admin-only').forEach(el => el.style.display = 'list-item');
    document.getElementById('adminWelcomeName').textContent = identifier;
    document.getElementById('welcomeBanner').style.display = 'none';
    renderProducts(products);
    buildPriceTable('');
    renderAdminList();
    buildChart(priceComparisons, '');
    showPage('admin');
  } else {
    document.getElementById('navHome').parentElement.style.display            = 'list-item';
    document.getElementById('navProducts').parentElement.style.display        = 'list-item';
    document.getElementById('navRecommendations').parentElement.style.display = 'list-item';
    document.getElementById('navPricecompare').parentElement.style.display    = 'list-item';
    document.getElementById('navNearbyshops').parentElement.style.display     = 'list-item';
    document.querySelectorAll('.admin-only').forEach(el => el.style.display = 'none');
    const loc = document.getElementById('userLocation').value.trim();
    document.getElementById('welcomeBanner').textContent      = `👋 Welcome! Logged in from ${loc}`;
    document.getElementById('welcomeBanner').style.display    = '';
    renderProducts(products);
    buildPriceTable('');
    renderAdminList();
    buildChart(priceComparisons, '');
    showPage('home');
  }
}

function logout() {
  document.getElementById('loginPage').style.display = 'flex';
  document.getElementById('mainApp').style.display   = 'none';
  ['userPhone','userLocation','adminUsername','adminPassword'].forEach(id => document.getElementById(id).value = '');
  document.getElementById('userError').textContent  = '';
  document.getElementById('adminError').textContent = '';
  ['navHome','navProducts','navRecommendations','navPricecompare','navNearbyshops'].forEach(id => {
    document.getElementById(id).parentElement.style.display = '';
  });
  document.querySelectorAll('.admin-only').forEach(el => el.style.display = 'none');
  selectRole('user');
  currentRole = 'user';
}

/* ============================================================
   PAGE NAVIGATION
   ============================================================ */
const pages = ['home','products','recommendations','pricecompare','nearbyshops','admin'];

function showPage(page) {
  pages.forEach(p => {
    const el = document.getElementById(p + 'Page');
    if (el) { el.style.display = 'none'; el.classList.remove('active'); }
  });
  const target = document.getElementById(page + 'Page');
  if (target) {
    target.style.display = (page === 'home') ? 'flex' : 'block';
    if (page === 'home') target.style.flexDirection = 'column';
    target.classList.add('active');
  }
  if (page === 'pricecompare') {
    const psi = document.getElementById('priceSearchInput');
    if (psi) psi.value = currentSearchQuery;
    buildPriceTable(currentSearchQuery);
  }
  if (page === 'nearbyshops') updateNearbyShopsMap(currentSearchQuery);
  pages.forEach(p => {
    const navEl = document.getElementById('nav' + p.charAt(0).toUpperCase() + p.slice(1));
    if (navEl) navEl.classList.remove('active');
  });
  const activeNav = document.getElementById('nav' + page.charAt(0).toUpperCase() + page.slice(1));
  if (activeNav) activeNav.classList.add('active');
}

/* ============================================================
   RENDER CARD
   ============================================================ */
function renderCard(p, isRec = false) {
  const stars    = renderStars(p.rating);
  const fallback = `https://placehold.co/600x400/111425/4f8ef7?text=${encodeURIComponent(p.name)}`;
  return `
    <div class="product-card">
      <div class="card-img-wrap">
        <img src="${p.image}" alt="${p.name}" onerror="this.onerror=null;this.src='${fallback}'" />
        <span class="card-cat-badge">${p.category}</span>
        ${isRec ? '<span class="rec-ribbon">AI Pick</span>' : ''}
      </div>
      <div class="card-body">
        <div class="card-name">${p.name}</div>
        <div class="card-desc">${p.description}</div>
        <div class="card-rating">
          <span class="stars">${stars}</span>
          <span class="rating-num">${p.rating} / 5</span>
        </div>
        <div class="card-price-row">
          <div class="card-price">₹${p.price.toLocaleString()}</div>
        </div>
        <div class="buy-links">
          <a href="${p.amazon}"   target="_blank" class="buy-btn amazon-btn">Amazon</a>
          <a href="${p.flipkart}" target="_blank" class="buy-btn flipkart-btn">Flipkart</a>
        </div>
      </div>
    </div>`;
}

function renderStars(rating) {
  let s = '';
  for (let i = 1; i <= 5; i++) {
    if (rating >= i) s += '★';
    else if (rating >= i - 0.5) s += '½';
    else s += '☆';
  }
  return s;
}

function renderProducts(list, gridId = 'productsGrid') {
  const grid = document.getElementById(gridId);
  if (!grid) return;
  if (!list || list.length === 0) {
    grid.innerHTML = `<div class="empty-state"><div class="empty-icon">🔍</div><div class="empty-text">No products found. Try adjusting your filters.</div></div>`;
    return;
  }
  grid.innerHTML = list.map(p => renderCard(p)).join('');
}

/* ============================================================
   AI RECOMMENDATION LOGIC
   ============================================================ */
function getRecommendations(query) {
  if (!query || query.trim() === '') return [];
  const keywords = query.toLowerCase().trim().split(/\s+/);
  const scored = products.map(p => {
    let score = 0;
    const nameL = p.name.toLowerCase();
    const catL  = p.category.toLowerCase();
    const descL = p.description.toLowerCase();
    const tagsL = p.tags.map(t => t.toLowerCase());
    keywords.forEach(kw => {
      if (nameL.includes(kw))              score += 10;
      if (catL.includes(kw))               score += 8;
      if (tagsL.some(t => t.includes(kw))) score += 6;
      if (descL.includes(kw))              score += 3;
    });
    score += p.rating * 0.5;
    return { ...p, score };
  });
  return scored.filter(p => p.score > 0).sort((a, b) => b.score - a.score);
}

/* ============================================================
   HOME SEARCH
   ============================================================ */
function doSearch() {
  const q = document.getElementById('searchInput').value;
  currentSearchQuery = q;
  document.getElementById('recSearchInput').value = q;
  doRecSearch();
  showPage('recommendations');
}

function liveSearch(q) {
  if (!q.trim()) { renderProducts(products); return; }
  renderProducts(getRecommendations(q));
}

function quickSearch(keyword) {
  currentSearchQuery = keyword;
  document.getElementById('searchInput').value    = keyword;
  document.getElementById('recSearchInput').value = keyword;
  doRecSearch();
  showPage('recommendations');
}

/* ============================================================
   RECOMMENDATIONS PAGE SEARCH
   ============================================================ */
function doRecSearch() {
  const q    = document.getElementById('recSearchInput').value;
  currentSearchQuery = q;
  const recs = getRecommendations(q);
  const grid = document.getElementById('recommendationsGrid');
  const sub  = document.getElementById('recSubtitle');

  if (!q.trim()) {
    grid.innerHTML = `<div class="empty-state"><div class="empty-icon">🤖</div><div class="empty-text">Enter a keyword to activate AI recommendations.</div></div>`;
    sub.textContent = 'Search for a product above to see personalised AI recommendations.';
    return;
  }
  if (recs.length === 0) {
    grid.innerHTML = `<div class="empty-state"><div class="empty-icon">😕</div><div class="empty-text">No recommendations found for "${q}". Try a different keyword.</div></div>`;
    sub.textContent = `No results for "${q}".`;
    return;
  }
  sub.textContent = `Showing ${recs.length} AI-recommended product${recs.length > 1 ? 's' : ''} for "${q}".`;
  grid.innerHTML  = recs.map(p => renderCard(p, true)).join('');
}

/* ============================================================
   FILTER LOGIC
   ============================================================ */
function applyFilters() {
  const cat  = document.getElementById('filterCategory').value;
  const maxP = parseInt(document.getElementById('filterPrice').value);
  const minR = parseFloat(document.getElementById('filterRating').value);
  const sort = document.getElementById('filterSort').value;

  let filtered = [...products];
  if (cat !== 'all') filtered = filtered.filter(p => p.category === cat);
  filtered = filtered.filter(p => p.price <= maxP && p.rating >= minR);
  if (sort === 'price-asc')  filtered.sort((a,b) => a.price - b.price);
  if (sort === 'price-desc') filtered.sort((a,b) => b.price - a.price);
  if (sort === 'rating')     filtered.sort((a,b) => b.rating - a.rating);
  renderProducts(filtered);
}

function resetFilters() {
  document.getElementById('filterCategory').value = 'all';
  document.getElementById('filterPrice').value    = 200000;
  document.getElementById('filterRating').value   = 0;
  document.getElementById('filterSort').value     = 'default';
  document.getElementById('priceVal').textContent = '2,00,000';
  renderProducts(products);
}

/* ============================================================
   PRICE COMPARISON TABLE
   ============================================================ */
let priceChartInstance = null;

function getFilteredPriceRows(query) {
  if (!query || !query.trim()) return priceComparisons;
  const keywords = query.toLowerCase().trim().split(/\s+/);
  return priceComparisons.filter(row => {
    const nameL = row.name.toLowerCase();
    return keywords.some(kw => nameL.includes(kw) || row.tags.some(t => t.includes(kw)));
  });
}

function buildPriceTable(query) {
  const tbody = document.getElementById('priceTableBody');
  if (!tbody) return;
  const rows = getFilteredPriceRows(query);
  const sub  = document.getElementById('priceCompareSub');
  if (sub) {
    if (!query || !query.trim()) {
      sub.textContent = 'Compare prices across Amazon, Flipkart, and Local Shops to get the best deal.';
    } else if (rows.length === 0) {
      sub.textContent = `No price data found for "${query}". Try a different keyword.`;
    } else {
      sub.textContent = `Showing price comparison for ${rows.length} product${rows.length>1?'s':''} matching "${query}".`;
    }
  }
  if (rows.length === 0) {
    tbody.innerHTML = `<tr><td colspan="5" style="text-align:center;padding:40px;color:var(--muted);">No matching products found. Try searching something else.</td></tr>`;
    buildChart([], query); return;
  }
  tbody.innerHTML = rows.map(row => {
    const prices  = [row.amazon, row.flipkart, row.local];
    const minP    = Math.min(...prices);
    const bestSrc = prices.indexOf(minP) === 0 ? 'Amazon' : prices.indexOf(minP) === 1 ? 'Flipkart' : 'Local Shop';
    const fmt = n => '₹' + n.toLocaleString();
    const cls = v => v === minP ? 'price-lowest' : v === Math.max(...prices) ? 'price-high' : 'price-mid';
    return `<tr>
      <td><strong>${row.name}</strong></td>
      <td class="${cls(row.amazon)}">${fmt(row.amazon)}</td>
      <td class="${cls(row.flipkart)}">${fmt(row.flipkart)}</td>
      <td class="${cls(row.local)}">${fmt(row.local)}</td>
      <td><span style="background:rgba(0,240,204,0.1);border:1px solid rgba(0,240,204,0.3);color:var(--accent3);padding:3px 10px;border-radius:100px;font-size:0.72rem;font-weight:700;">${bestSrc}</span></td>
    </tr>`;
  }).join('');
  buildChart(rows, query);
}

/* ============================================================
   CHART.JS
   ============================================================ */
function buildChart(rows, query) {
  if (!rows) rows = priceComparisons;
  const ctx = document.getElementById('priceChart');
  if (!ctx) return;
  if (priceChartInstance) { priceChartInstance.destroy(); priceChartInstance = null; }

  const labels    = rows.map(r => r.name.split(' ').slice(0,3).join(' '));
  const amazon    = rows.map(r => r.amazon);
  const flipkart  = rows.map(r => r.flipkart);
  const local     = rows.map(r => r.local);
  const titleText = (!query || !query.trim())
    ? 'Price Comparison Chart (₹) — All Products'
    : `Price Comparison Chart (₹) — "${query}"`;

  priceChartInstance = new Chart(ctx.getContext('2d'), {
    type: 'bar',
    data: {
      labels,
      datasets: [
        { label:'Amazon',   data:amazon,   backgroundColor:'rgba(255,153,0,0.75)',  borderRadius:6 },
        { label:'Flipkart', data:flipkart, backgroundColor:'rgba(64,124,248,0.75)', borderRadius:6 },
        { label:'Local',    data:local,    backgroundColor:'rgba(0,240,204,0.65)',  borderRadius:6 }
      ]
    },
    options: {
      responsive: true,
      plugins: {
        legend: { labels: { color:'#7a7f9a', font:{ family:'DM Sans', size:12 } } },
        title: {
          display: true, text: titleText,
          color: '#eceef8',
          font: { family:'Syne', size:14, weight:700 },
          padding: { bottom:20 }
        }
      },
      scales: {
        x: { ticks:{ color:'#7a7f9a', font:{ family:'DM Sans' }, maxRotation:30 }, grid:{ color:'rgba(255,255,255,0.04)' } },
        y: {
          ticks:{ color:'#7a7f9a', font:{ family:'DM Sans' }, callback: v => '₹'+(v>=1000?(v/1000).toFixed(0)+'k':v) },
          grid:{ color:'rgba(255,255,255,0.04)' }
        }
      }
    }
  });
}

function doPriceSearch() {
  const q = document.getElementById('priceSearchInput').value.trim();
  currentSearchQuery = q;
  buildPriceTable(q);
}

/* ============================================================
   NEARBY SHOPS MAP
   ============================================================ */
function getShopCategory(query) {
  if (!query || !query.trim()) return null;
  const q = query.toLowerCase();

  const beautyWords = ['beauty','makeup','foundation','lipstick','skincare','serum','cosmetic','moisturizer','kajal','mascara','blush','lakme','maybelline','loreal','niacinamide','sunscreen','cream','face'];
  if (beautyWords.some(w => q.includes(w))) return {
    type:'beauty', label:'💄 Showing Nearby Beauty & Cosmetic Shops',
    mapQuery:'beauty+cosmetics+shops+near+me',
    title:'Nearby Beauty & Cosmetic Shops',
    sub:'Find beauty stores, cosmetic shops and salons near you to buy beauty products in person.'
  };

  const sportsWords = ['sports','shoe','shoes','sneaker','ball','football','cricket','badminton','volleyball','basketball','bat','racket','yoga','gym','fitness','jersey','sport','running','adidas','nike','yonex','cosco'];
  if (sportsWords.some(w => q.includes(w))) return {
    type:'sports', label:'🏅 Showing Nearby Sports & Fitness Shops',
    mapQuery:'sports+goods+shop+near+me',
    title:'Nearby Sports & Fitness Shops',
    sub:'Find sports goods stores and fitness equipment shops near you.'
  };

  const applianceWords = ['appliance','home appliance','washing machine','refrigerator','fridge','tv','television','fan','ac','air conditioner','microwave','oven','mixer','grinder','cooler','geyser','iron','vacuum','bosch','lg','samsung appliance','philips','whirlpool'];
  if (applianceWords.some(w => q.includes(w))) return {
    type:'appliance', label:'🏠 Showing Nearby Home Appliance & Electronics Shops',
    mapQuery:'home+appliance+electronics+shop+near+me',
    title:'Nearby Home Appliance & Electronics Shops',
    sub:'Find electronics and home appliance stores near you.'
  };

  const electronicsWords = ['mobile','phone','smartphone','iphone','samsung','oneplus','laptop','macbook','dell','hp','computer','notebook','headphone','earphone','earbuds','watch','smartwatch','tablet','ipad','charger','cable','electronic','gadget','tech'];
  if (electronicsWords.some(w => q.includes(w))) return {
    type:'electronics', label:'📱 Showing Nearby Mobile & Electronics Shops',
    mapQuery:'mobile+electronics+shops+near+me',
    title:'Nearby Mobile & Electronics Shops',
    sub:'Find mobile phone stores and electronics showrooms near you.'
  };

  return {
    type:'general', label:'🛍️ Showing Nearby Shopping Stores',
    mapQuery:'shopping+stores+near+me',
    title:'Nearby Shopping Stores',
    sub:'Find shops near you to purchase products in person.'
  };
}

function updateNearbyShopsMap(query) {
  const info     = query && query.trim() ? getShopCategory(query) : null;
  const title    = document.getElementById('nearbyShopsTitle');
  const sub      = document.getElementById('nearbyShopsSub');
  const badge    = document.getElementById('nearbyShopsBadge');
  const badgeTxt = document.getElementById('nearbyShopsBadgeText');
  const iframe   = document.getElementById('nearbyShopsMap');

  if (!info) {
    title.textContent     = 'Nearby Electronics Shops';
    sub.textContent       = 'Find the closest electronic stores around you to compare and purchase in person.';
    badge.style.display   = 'none';
    iframe.src = 'https://www.google.com/maps/embed?pb=!1m16!1m12!1m3!1d3890.3512808!2d80.2707!3d13.0827!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!2m1!1selectronics+shops+near+me!5e0!3m2!1sen!2sin!4v1700000000000!5m2!1sen!2sin';
    return;
  }

  title.textContent       = info.title;
  sub.textContent         = info.sub;
  badgeTxt.textContent    = info.label;
  badge.style.display     = 'block';
  const ts = Date.now();
  iframe.src = `https://www.google.com/maps/embed?pb=!1m16!1m12!1m3!1d3890.3512808!2d80.2707!3d13.0827!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!2m1!1s${info.mapQuery}!5e0!3m2!1sen!2sin!4v${ts}!5m2!1sen!2sin`;
}

/* ============================================================
   ADMIN PANEL
   ============================================================ */
function addAdminProduct() {
  const name     = document.getElementById('adminName').value.trim();
  const category = document.getElementById('adminCategory').value;
  const image    = document.getElementById('adminImage').value.trim();
  const price    = parseInt(document.getElementById('adminPrice').value);
  const rating   = parseFloat(document.getElementById('adminRating').value);
  const desc     = document.getElementById('adminDesc').value.trim();
  const amazon   = document.getElementById('adminAmazon').value.trim()   || 'https://amazon.in';
  const flipkart = document.getElementById('adminFlipkart').value.trim() || 'https://flipkart.com';

  if (!name)                                          { showToast('⚠️','Please enter a product name.','#ffd166'); return; }
  if (!price || isNaN(price))                         { showToast('⚠️','Please enter a valid price.','#ffd166');  return; }
  if (!rating||isNaN(rating)||rating<1||rating>5)     { showToast('⚠️','Rating must be 1–5.','#ffd166');          return; }
  if (!desc)                                          { showToast('⚠️','Please enter a description.','#ffd166');  return; }

  const newProduct = {
    id: Date.now(), name, category,
    image: image || `https://placehold.co/600x400/111425/4f8ef7?text=${encodeURIComponent(name)}`,
    price, rating, description: desc, amazon, flipkart,
    tags: [category, name.toLowerCase()]
  };
  products.unshift(newProduct);
  renderProducts(products);
  renderAdminList();
  ['adminName','adminImage','adminPrice','adminRating','adminDesc','adminAmazon','adminFlipkart']
    .forEach(id => document.getElementById(id).value = '');
  showToast('✅', `"${name}" added successfully!`, '#00e5c0');
}

function deleteAdminProduct(id) {
  products = products.filter(p => p.id !== id);
  renderProducts(products);
  renderAdminList();
  showToast('🗑️','Product removed.','#ff5050');
}

function renderAdminList() {
  const list = document.getElementById('adminProductList');
  if (!list) return;
  document.getElementById('productCount').textContent = products.length;
  if (products.length === 0) {
    list.innerHTML = '<div style="color:var(--muted);font-size:0.82rem;text-align:center;padding:20px 0;">No products yet.</div>';
    return;
  }
  list.innerHTML = products.slice(0,10).map(p => `
    <div class="admin-product-item">
      <img src="${p.image}"
           onerror="this.onerror=null;this.src='https://placehold.co/44x44/151828/4f8ef7?text=${encodeURIComponent(p.name.charAt(0))}'"
           alt="${p.name}"/>
      <div class="admin-item-info">
        <div class="admin-item-name">${p.name}</div>
        <div class="admin-item-price">₹${p.price.toLocaleString()} · ${renderStars(p.rating)}</div>
      </div>
      <button class="admin-delete" onclick="deleteAdminProduct(${p.id})">Remove</button>
    </div>`).join('');
  if (products.length > 10) {
    list.innerHTML += `<div style="text-align:center;color:var(--muted);font-size:0.78rem;padding:10px 0;">+${products.length-10} more products</div>`;
  }
}

/* ============================================================
   TOAST
   ============================================================ */
function showToast(icon, text, color = 'var(--accent)') {
  const toast = document.getElementById('toast');
  document.getElementById('toastIcon').textContent = icon;
  document.getElementById('toastText').textContent = text;
  document.getElementById('toastText').style.color = color;
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 3200);
}

/* ============================================================
   INIT
   ============================================================ */
window.addEventListener('DOMContentLoaded', () => {
  selectRole('user');
});

</script>
</body>
</html>
