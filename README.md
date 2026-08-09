
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>IPO Watcher</title>

  <style>
    :root {
      --primary: #4f46e5;
      --primary-dark: #3730a3;
      --purple: #7c3aed;
      --dark: #111827;
      --text: #172033;
      --muted: #6b7280;
      --bg: #f5f7fb;
      --white: #fff;
      --border: #e5e7eb;
      --green: #15803d;
      --green-bg: #dcfce7;
      --yellow: #92400e;
      --yellow-bg: #fef3c7;
      --red: #b91c1c;
      --red-bg: #fee2e2;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: var(--bg);
      color: var(--text);
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    button,
    input {
      font: inherit;
    }

    button {
      cursor: pointer;
    }

    .container {
      width: min(1180px, 92%);
      margin: auto;
    }

    .hidden {
      display: none !important;
    }

    /* Navbar */

    .navbar {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(255, 255, 255, .95);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid #eef0f4;
    }

    .nav-inner {
      min-height: 72px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    .logo {
      color: var(--primary);
      font-size: 25px;
      font-weight: 800;
      white-space: nowrap;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 25px;
      color: #4b5563;
      font-size: 14px;
    }

    .nav-links a:hover {
      color: var(--primary);
    }

    .nav-buttons {
      display: flex;
      gap: 10px;
    }

    .btn {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      border: none;
      border-radius: 9px;
      padding: 11px 18px;
      font-weight: bold;
    }

    .btn-primary {
      color: white;
      background: var(--primary);
    }

    .btn-primary:hover {
      background: var(--primary-dark);
    }

    .btn-outline {
      color: var(--primary);
      border: 1px solid var(--primary);
      background: white;
    }

    .mobile-button {
      display: none;
      border: none;
      background: transparent;
      font-size: 26px;
    }

    /* Hero */

    .hero {
      padding: 90px 0 75px;
      background:
        radial-gradient(circle at 10% 10%, #e0e7ff, transparent 30%),
        radial-gradient(circle at 90% 20%, #ede9fe, transparent 30%),
        white;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      gap: 55px;
    }

    .hero-content h1 {
      font-size: clamp(38px, 5vw, 63px);
      line-height: 1.08;
      letter-spacing: -2px;
    }

    .hero-content h1 span {
      color: var(--primary);
    }

    .hero-content p {
      max-width: 600px;
      margin: 22px 0 28px;
      color: var(--muted);
      line-height: 1.7;
      font-size: 17px;
    }

    .hero-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .hero-note {
      color: var(--muted);
      font-size: 13px;
      margin-top: 18px;
    }

    .preview {
      padding: 20px;
      border: 1px solid #e7e9ff;
      border-radius: 22px;
      background: white;
      box-shadow: 0 25px 65px rgba(79, 70, 229, .18);
    }

    .preview-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .preview-title {
      font-weight: bold;
      font-size: 18px;
    }

    .live {
      color: var(--green);
      font-size: 12px;
    }

    .preview-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-bottom: 15px;
    }

    .preview-stat {
      padding: 13px 10px;
      border-radius: 10px;
      background: #f8fafc;
    }

    .preview-stat small {
      display: block;
      color: var(--muted);
      font-size: 11px;
    }

    .preview-stat strong {
      display: block;
      font-size: 22px;
      margin-top: 7px;
    }

    .preview-list {
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
    }

    .preview-row {
      display: grid;
      grid-template-columns: 1.4fr 1fr .8fr;
      gap: 8px;
      padding: 13px;
      font-size: 12px;
      border-bottom: 1px solid #eef0f4;
    }

    .preview-row:last-child {
      border-bottom: none;
    }

    /* Section */

    .section {
      padding: 75px 0;
    }

    .section-title {
      max-width: 650px;
      margin: auto auto 35px;
      text-align: center;
    }

    .section-title h2 {
      font-size: clamp(28px, 4vw, 42px);
      margin-bottom: 12px;
    }

    .section-title p {
      color: var(--muted);
      line-height: 1.6;
    }

    /* IPO section */

    .ipo-section {
      background: var(--bg);
    }

    .ipo-toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
      margin-bottom: 20px;
    }

    .search {
      flex: 1;
      padding: 13px;
      border: 1px solid var(--border);
      border-radius: 10px;
      outline: none;
      background: white;
    }

    .tabs {
      display: flex;
      gap: 8px;
    }

    .tab {
      border: none;
      padding: 11px 16px;
      border-radius: 9px;
      background: #e5e7eb;
      color: #4b5563;
      font-weight: bold;
    }

    .tab.active {
      color: white;
      background: var(--primary);
    }

    .ipo-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .ipo-card {
      padding: 20px;
      border: 1px solid var(--border);
      border-radius: 16px;
      background: white;
      transition: .2s;
    }

    .ipo-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 30px rgba(15, 23, 42, .08);
    }

    .ipo-card h3 {
      margin-bottom: 8px;
    }

    .ipo-symbol {
      color: var(--muted);
      font-size: 12px;
      margin-bottom: 16px;
    }

    .ipo-info {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 11px;
    }

    .info-item {
      padding: 10px;
      border-radius: 9px;
      background: #f8fafc;
    }

    .info-item small {
      display: block;
      color: var(--muted);
      font-size: 11px;
      margin-bottom: 5px;
    }

    .info-item strong {
      font-size: 13px;
    }

    .ipo-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-top: 17px;
    }

    .status {
      display: inline-block;
      padding: 6px 10px;
      border-radius: 20px;
      font-size: 11px;
      font-weight: bold;
    }

    .open {
      color: var(--green);
      background: var(--green-bg);
    }

    .upcoming {
      color: var(--yellow);
      background: var(--yellow-bg);
    }

    .closed {
      color: var(--red);
      background: var(--red-bg);
    }

    .details-button {
      border: none;
      padding: 9px 12px;
      border-radius: 8px;
      color: var(--primary);
      background: #eef2ff;
      font-size: 12px;
      font-weight: bold;
    }

    .loading,
    .empty {
      grid-column: 1 / -1;
      padding: 35px;
      text-align: center;
      color: var(--muted);
    }

    /* Features */

    .features {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .feature {
      padding: 25px;
      border: 1px solid var(--border);
      border-radius: 15px;
      background: white;
    }

    .feature-icon {
      width: 48px;
      height: 48px;
      display: grid;
      place-items: center;
      border-radius: 13px;
      background: #eef2ff;
      color: var(--primary);
      font-size: 23px;
      margin-bottom: 15px;
    }

    .feature h3 {
      margin-bottom: 9px;
    }

    .feature p {
      color: var(--muted);
      line-height: 1.6;
      font-size: 14px;
    }

    /* CTA */

    .cta {
      padding: 70px 0;
      color: white;
      background: var(--dark);
    }

    .cta-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 25px;
    }

    .cta h2 {
      font-size: 36px;
      margin-bottom: 10px;
    }

    .cta p {
      color: #cbd5e1;
    }

    /* Footer */

    footer {
      padding: 30px 0;
      color: #cbd5e1;
      background: #0b1120;
    }

    .footer-top {
      display: flex;
      justify-content: space-between;
      gap: 20px;
    }

    .footer-logo {
      color: #a5b4fc;
      font-size: 20px;
      font-weight: bold;
    }

    .footer-links {
      display: flex;
      gap: 20px;
      font-size: 14px;
    }

    .copyright {
      padding-top: 18px;
      margin-top: 20px;
      border-top: 1px solid #1f2937;
      text-align: center;
      color: #94a3b8;
      font-size: 13px;
    }

    /* Modal */

    .modal-overlay {
      position: fixed;
      inset: 0;
      z-index: 50;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      background: rgba(15, 23, 42, .7);
    }

    .modal {
      width: min(900px, 100%);
      max-height: 90vh;
      overflow-y: auto;
      padding: 25px;
      border-radius: 18px;
      background: white;
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      gap: 15px;
      margin-bottom: 18px;
    }

    .close {
      width: 35px;
      height: 35px;
      border: none;
      border-radius: 50%;
      background: #f3f4f6;
      font-size: 22px;
    }

    .detail-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin: 20px 0;
    }

    .detail {
      padding: 13px;
      border-radius: 10px;
      background: #f8fafc;
    }

    .detail small {
      display: block;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .about {
      white-space: pre-line;
      color: #374151;
      line-height: 1.65;
    }

    @media (max-width: 950px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }

      .hero-content {
        text-align: center;
      }

      .hero-content p {
        margin-left: auto;
        margin-right: auto;
      }

      .hero-buttons {
        justify-content: center;
      }

      .ipo-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .features {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 700px) {
      .nav-links,
      .nav-buttons {
        display: none;
      }

      .mobile-button {
        display: block;
      }

      .nav-inner.open {
        flex-wrap: wrap;
        padding-bottom: 16px;
      }

      .nav-inner.open .nav-links,
      .nav-inner.open .nav-buttons {
        display: flex;
        width: 100%;
        flex-direction: column;
        align-items: stretch;
        gap: 12px;
      }

      .hero {
        padding: 60px 0;
      }

      .preview-stats {
        grid-template-columns: 1fr;
      }

      .ipo-toolbar {
        align-items: stretch;
        flex-direction: column;
      }

      .tabs {
        width: 100%;
      }

      .tab {
        flex: 1;
      }

      .ipo-grid,
      .features {
        grid-template-columns: 1fr;
      }

      .cta-inner,
      .footer-top {
        align-items: flex-start;
        flex-direction: column;
      }

      .detail-grid {
        grid-template-columns: 1fr 1fr;
      }
    }
  </style>
</head>

<body>

  <!-- Navbar -->
  <header class="navbar">
    <div id="navInner" class="container nav-inner">

      <a href="#home" class="logo">
        ◉ IPO Watcher
      </a>

      <nav class="nav-links">
        <a href="#home">Home</a>
        <a href="#ipo-section">IPOs</a>
        <a href="#features">Features</a>
        <a href="#about">About</a>
      </nav>

      <div class="nav-buttons">
        <a href="login.html" class="btn btn-outline">
          Login
        </a>

        <a href="login.html" class="btn btn-primary">
          Register
        </a>
      </div>

      <button id="mobileButton" class="mobile-button">
        ☰
      </button>
    </div>
  </header>


  <!-- Hero -->
  <section id="home" class="hero">
    <div class="container hero-grid">

      <div class="hero-content">
        <h1>
          Track Every IPO,
          <span>Every Time.</span>
        </h1>

        <p>
          IPO Watcher पर Mainboard और SME IPOs की पूरी जानकारी देखें।
          Price band, lot size, issue size, dates, rating और company analysis
          login से पहले भी उपलब्ध है।
        </p>

        <div class="hero-buttons">
          <a href="#ipo-section" class="btn btn-primary">
            Explore IPOs
          </a>

          <a href="login.html" class="btn btn-outline">
            Login to Dashboard
          </a>
        </div>

        <p class="hero-note">
          ✓ Mainboard IPOs &nbsp;&nbsp;
          ✓ SME IPOs &nbsp;&nbsp;
          ✓ Detailed IPO Analysis
        </p>
      </div>


      <div class="preview">
        <div class="preview-header">
          <div class="preview-title">IPO Overview</div>
          <div class="live">● Live Data</div>
        </div>

        <div class="preview-stats">
          <div class="preview-stat">
            <small>Total IPOs</small>
            <strong id="heroTotal">-</strong>
          </div>

          <div class="preview-stat">
            <small>Open IPOs</small>
            <strong id="heroOpen">-</strong>
          </div>

          <div class="preview-stat">
            <small>SME IPOs</small>
            <strong id="heroSme">-</strong>
          </div>
        </div>

        <div class="preview-list">
          <div class="preview-row">
            <strong>Company</strong>
            <strong>Price</strong>
            <strong>Status</strong>
          </div>

          <div id="previewRows">
            <div class="preview-row">
              <span>Loading...</span>
              <span>-</span>
              <span>-</span>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>


  <!-- IPO Section -->
  <section id="ipo-section" class="section ipo-section">
    <div class="container">

      <div class="section-title">
        <h2>Latest IPOs</h2>
        <p>
          Login से पहले Mainboard और SME IPOs की पूरी details देखें।
        </p>
      </div>

      <div class="ipo-toolbar">
        <input
          id="searchInput"
          class="search"
          type="search"
          placeholder="Company या symbol search करें..."
        >

        <div class="tabs">
          <button class="tab active" data-segment="mainboard">
            Mainboard
          </button>

          <button class="tab" data-segment="sme">
            SME
          </button>
        </div>
      </div>

      <div id="ipoGrid" class="ipo-grid">
        <div class="loading">
          Firebase से IPO data load हो रहा है...
        </div>
      </div>

    </div>
  </section>


  <!-- Features -->
  <section id="features" class="section">
    <div class="container">

      <div class="section-title">
        <h2>IPO Watcher Features</h2>
        <p>
          IPO tracking के लिए simple और useful features।
        </p>
      </div>

      <div class="features">

        <div class="feature">
          <div class="feature-icon">📊</div>
          <h3>Real-Time IPO Tracking</h3>
          <p>
            Open, upcoming और listing IPOs की जानकारी realtime में देखें।
          </p>
        </div>

        <div class="feature">
          <div class="feature-icon">🏢</div>
          <h3>Mainboard और SME</h3>
          <p>
            दोनों categories को अलग-अलग tabs में आसानी से explore करें।
          </p>
        </div>

        <div class="feature">
          <div class="feature-icon">📈</div>
          <h3>Full IPO Details</h3>
          <p>
            Price band, lot size, issue size, rating, risk और recommendation।
          </p>
        </div>

        <div class="feature">
          <div class="feature-icon">⭐</div>
          <h3>Favorites</h3>
          <p>
            Login करने के बाद अपने पसंदीदा IPOs को save करें।
          </p>
        </div>

        <div class="feature">
          <div class="feature-icon">🔔</div>
          <h3>IPO Alerts</h3>
          <p>
            Important IPO dates और updates को track करने की सुविधा।
          </p>
        </div>

        <div class="feature">
          <div class="feature-icon">🔐</div>
          <h3>Secure Dashboard</h3>
          <p>
            Login के बाद personalized profile और saved IPOs manage करें।
          </p>
        </div>

      </div>
    </div>
  </section>


  <!-- About -->
  <section id="about" class="section">
    <div class="container">

      <div class="section-title">
        <h2>About IPO Watcher</h2>

        <p id="aboutText">
          IPO Watcher is your complete solution for tracking and analyzing
          upcoming Initial Public Offerings.
        </p>
      </div>

    </div>
  </section>


  <!-- CTA -->
  <section class="cta">
    <div class="container cta-inner">

      <div>
        <h2>Track IPOs Smarter</h2>
        <p>
          Dashboard, favorites और profile features के लिए login करें।
        </p>
      </div>

      <a href="login.html" class="btn btn-primary">
        Login Now
      </a>
    </div>
  </section>


  <!-- Footer -->
  <footer>
    <div class="container">

      <div class="footer-top">
        <div class="footer-logo">
          ◉ IPO Watcher
        </div>

        <div class="footer-links">
          <a href="#home">Home</a>
          <a href="#ipo-section">IPOs</a>
          <a href="#features">Features</a>
          <a href="login.html">Login</a>
          <a href="register.html">Register</a>
        </div>
      </div>

      <div class="copyright">
        © 2026 IPO Watcher. Track Every IPO, Every Time.
      </div>
    </div>
  </footer>


  <!-- Full Details Modal -->
  <div id="modalOverlay" class="modal-overlay hidden">
    <div class="modal">

      <div class="modal-header">
        <div>
          <h2 id="modalCompany">IPO Details</h2>
          <p id="modalSymbol" style="color:#6b7280; margin-top:5px;"></p>
        </div>

        <button id="closeModal" class="close">
          ×
        </button>
      </div>

      <span id="modalStatus" class="status"></span>

      <div class="detail-grid">

        <div class="detail">
          <small>IPO Type</small>
          <strong id="modalIpoType">-</strong>
        </div>

        <div class="detail">
          <small>Price Band</small>
          <strong id="modalPriceBand">-</strong>
        </div>

        <div class="detail">
          <small>Price Range</small>
          <strong id="modalPriceRange">-</strong>
        </div>

        <div class="detail">
          <small>Face Value</small>
          <strong id="modalFaceValue">-</strong>
        </div>

        <div class="detail">
          <small>Issue Size</small>
          <strong id="modalIssueSize">-</strong>
        </div>

        <div class="detail">
          <small>Lot Size</small>
          <strong id="modalLotSize">-</strong>
        </div>

        <div class="detail">
          <small>Minimum Investment</small>
          <strong id="modalInvestment">-</strong>
        </div>

        <div class="detail">
          <small>Open Date</small>
          <strong id="modalOpenDate">-</strong>
        </div>

        <div class="detail">
          <small>Close Date</small>
          <strong id="modalCloseDate">-</strong>
        </div>

        <div class="detail">
          <small>Allotment Date</small>
          <strong id="modalAllotment">-</strong>
        </div>

        <div class="detail">
          <small>Refund Date</small>
          <strong id="modalRefund">-</strong>
        </div>

        <div class="detail">
          <small>Listing Date</small>
          <strong id="modalListingDate">-</strong>
        </div>

        <div class="detail">
          <small>Listing At</small>
          <strong id="modalListingAt">-</strong>
        </div>

        <div class="detail">
          <small>Apply Status</small>
          <strong id="modalApplyStatus">-</strong>
        </div>

        <div class="detail">
          <small>Rating</small>
          <strong id="modalRating">-</strong>
        </div>

        <div class="detail">
          <small>Fundamentals</small>
          <strong id="modalFundamentals">-</strong>
        </div>

        <div class="detail">
          <small>Growth</small>
          <strong id="modalGrowth">-</strong>
        </div>

        <div class="detail">
          <small>Management</small>
          <strong id="modalManagement">-</strong>
        </div>

        <div class="detail">
          <small>Risk</small>
          <strong id="modalRisk">-</strong>
        </div>

        <div class="detail">
          <small>Valuation</small>
          <strong id="modalValuation">-</strong>
        </div>

        <div class="detail">
          <small>Sentiment</small>
          <strong id="modalSentiment">-</strong>
        </div>

        <div class="detail">
          <small>ROE/ROCE</small>
          <strong id="modalRoe">-</strong>
        </div>

        <div class="detail">
          <small>Recommendation</small>
          <strong id="modalRecommendation">-</strong>
        </div>

      </div>

      <h3>About Company</h3>
      <br>

      <p id="modalAbout" class="about">
        Company details available नहीं हैं।
      </p>
    </div>
  </div>


  <!-- Firebase Realtime Database -->
  <script type="module">

    import {
      initializeApp
    } from
      "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

    import {
      getDatabase,
      ref,
      onValue,
      get
    } from
      "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";


    /*
      Firebase Console से अपनी config यहां डालें।
    */

    const firebaseConfig = {
      apiKey: "AIzaSyD6NGblTL1lnxpjCWxNGVW_V5nfGvqT5DI",
      authDomain: "ipowatcher-562f2.firebaseapp.com",
      databaseURL: "https://ipowatcher-562f2-default-rtdb.firebaseio.com",
      projectId: "ipowatcher-562f2",
      storageBucket: "ipowatcher-562f2.firebasestorage.app",
      messagingSenderId: "170472856544",
      appId: "1:170472856544:web:0c1607f4128d9575df2985"
    };


    const firebaseApp = initializeApp(firebaseConfig);
    const database = getDatabase(firebaseApp);

    let allIpos = [];
    let selectedSegment = "mainboard";

    let masterData = {};
    let detailData = {};


    function mergeIpoData() {

      const ids = new Set([
        ...Object.keys(masterData),
        ...Object.keys(detailData)
      ]);

      allIpos =
        Array.from(ids).map((id) => {
          return {
            id: id,
            ...(masterData[id] || {}),
            ...(detailData[id] || {})
          };
        });

      renderIpos();
      renderPreview();
    }


    /*
      Login से पहले IPO data load
    */

    onValue(
      ref(database, "ipos_master"),
      (snapshot) => {
        masterData =
          snapshot.exists() ? snapshot.val() : {};

        mergeIpoData();
      },
      (error) => {
        showDatabaseError(error);
      }
    );


    onValue(
      ref(database, "ipo_details"),
      (snapshot) => {
        detailData =
          snapshot.exists() ? snapshot.val() : {};

        mergeIpoData();
      },
      (error) => {
        showDatabaseError(error);
      }
    );


    /*
      IPO cards render
    */

    function renderIpos() {

      const search =
        document
          .getElementById("searchInput")
          .value
          .toLowerCase()
          .trim();

      const result =
        allIpos.filter((ipo) => {

          const type =
            normalize(ipo.ipoType);

          const company =
            String(ipo.companyName || "")
              .toLowerCase();

          const symbol =
            String(ipo.symbol || "")
              .toLowerCase();

          const segmentMatch =
            selectedSegment === "mainboard"
              ? type === "mainboard"
              : type === "sme";

          const searchMatch =
            !search ||
            company.includes(search) ||
            symbol.includes(search);

          return segmentMatch && searchMatch;
        });


      const container =
        document.getElementById("ipoGrid");

      if (result.length === 0) {
        container.innerHTML =
          `<div class="empty">
             इस category में कोई IPO नहीं मिला।
           </div>`;
        return;
      }


      container.innerHTML =
        result.map((ipo) => {

          return `
            <article class="ipo-card">
              <h3>${safe(ipo.companyName || "-")}</h3>

              <div class="ipo-symbol">
                ${safe(ipo.symbol || "")}
              </div>

              <div class="ipo-info">

                <div class="info-item">
                  <small>Price Band</small>
                  <strong>
                    ${safe(
                      ipo.priceBand ||
                      ipo.priceRange ||
                      "-"
                    )}
                  </strong>
                </div>

                <div class="info-item">
                  <small>Lot Size</small>
                  <strong>
                    ${safe(ipo.lotSize || "-")}
                  </strong>
                </div>

                <div class="info-item">
                  <small>Open Date</small>
                  <strong>
                    ${safe(
                      ipo.openDate ||
                      ipo.startBidding ||
                      "-"
                    )}
                  </strong>
                </div>

                <div class="info-item">
                  <small>Close Date</small>
                  <strong>
                    ${safe(
                      ipo.endBidding ||
                      ipo.scheduleCloseDate ||
                      "-"
                    )}
                  </strong>
                </div>

                <div class="info-item">
                  <small>Issue Size</small>
                  <strong>
                    ${safe(ipo.issueSize || "-")}
                  </strong>
                </div>

                <div class="info-item">
                  <small>Min Investment</small>
                  <strong>
                    ${safe(ipo.minInvestment || "-")}
                  </strong>
                </div>

              </div>

              <div class="ipo-footer">
                <span class="status ${statusClass(ipo.status)}">
                  ${safe(ipo.status || "-")}
                </span>

                <button
                  class="details-button"
                  data-details="${ipo.id}">
                  Full Details
                </button>
              </div>
            </article>
          `;
        }).join("");


      document
        .querySelectorAll("[data-details]")
        .forEach((button) => {

          button.onclick = () => {
            openDetails(button.dataset.details);
          };
        });
    }


    /*
      Hero preview
    */

    function renderPreview() {

      const total =
        allIpos.length;

      const open =
        allIpos.filter((ipo) => {
          return normalize(ipo.status) === "open";
        }).length;

      const sme =
        allIpos.filter((ipo) => {
          return normalize(ipo.ipoType) === "sme";
        }).length;

      document.getElementById("heroTotal").textContent =
        total;

      document.getElementById("heroOpen").textContent =
        open;

      document.getElementById("heroSme").textContent =
        sme;


      const preview =
        allIpos.slice(0, 3);

      const container =
        document.getElementById("previewRows");

      if (preview.length === 0) {
        container.innerHTML =
          `<div class="preview-row">
             <span>No data</span>
             <span>-</span>
             <span>-</span>
           </div>`;
        return;
      }

      container.innerHTML =
        preview.map((ipo) => {
          return `
            <div class="preview-row">
              <span>${safe(ipo.companyName || "-")}</span>
              <span>
                ${safe(
                  ipo.priceBand ||
                  ipo.priceRange ||
                  "-"
                )}
              </span>
              <span>${safe(ipo.status || "-")}</span>
            </div>
          `;
        }).join("");
    }


    /*
      Full IPO details modal
    */

    function openDetails(id) {

      const ipo =
        allIpos.find((item) => item.id === id);

      if (!ipo) {
        return;
      }

      document.getElementById("modalCompany").textContent =
        ipo.companyName || "-";

      document.getElementById("modalSymbol").textContent =
        ipo.symbol || "";

      document.getElementById("modalStatus").textContent =
        ipo.status || "-";

      document.getElementById("modalStatus").className =
        "status " + statusClass(ipo.status);

      document.getElementById("modalIpoType").textContent =
        ipo.ipoType || "-";

      document.getElementById("modalPriceBand").textContent =
        ipo.priceBand || "-";

      document.getElementById("modalPriceRange").textContent =
        ipo.priceRange || "-";

      document.getElementById("modalFaceValue").textContent =
        ipo.faceValue || "-";

      document.getElementById("modalIssueSize").textContent =
        ipo.issueSize || "-";

      document.getElementById("modalLotSize").textContent =
        ipo.lotSize || "-";

      document.getElementById("modalInvestment").textContent =
        ipo.minInvestment || "-";

      document.getElementById("modalOpenDate").textContent =
        ipo.openDate ||
        ipo.startBidding ||
        ipo.scheduleOpenDate ||
        "-";

      document.getElementById("modalCloseDate").textContent =
        ipo.endBidding ||
        ipo.scheduleCloseDate ||
        "-";

      document.getElementById("modalAllotment").textContent =
        ipo.scheduleAllotment || "-";

      document.getElementById("modalRefund").textContent =
        ipo.scheduleRefund || "-";

      document.getElementById("modalListingDate").textContent =
        ipo.listingDate ||
        ipo.scheduleListing ||
        "-";

      document.getElementById("modalListingAt").textContent =
        ipo.listingAt || "-";

      document.getElementById("modalApplyStatus").textContent =
        ipo.applyStatus || "-";

      document.getElementById("modalRating").textContent =
        ipo.ratingStars ||
        ipo.rating ||
        "-";

      document.getElementById("modalFundamentals").textContent =
        ipo.fundamentals || "-";

      document.getElementById("modalGrowth").textContent =
        ipo.growth || "-";

      document.getElementById("modalManagement").textContent =
        ipo.management || "-";

      document.getElementById("modalRisk").textContent =
        ipo.risk || "-";

      document.getElementById("modalValuation").textContent =
        ipo.valuation || "-";

      document.getElementById("modalSentiment").textContent =
        ipo.sentiment || "-";

      document.getElementById("modalRoe").textContent =
        ipo.roeRoceStars || "-";

      document.getElementById("modalRecommendation").textContent =
        ipo.recommendation || "-";

      document.getElementById("modalAbout").textContent =
        ipo.aboutCompany ||
        "Company details available नहीं हैं।";

      document
        .getElementById("modalOverlay")
        .classList.remove("hidden");
    }


    document.getElementById("closeModal").onclick = () => {
      document
        .getElementById("modalOverlay")
        .classList.add("hidden");
    };

    document.getElementById("modalOverlay").onclick = (event) => {
      if (event.target.id === "modalOverlay") {
        event.currentTarget.classList.add("hidden");
      }
    };


    /*
      Search और tabs
    */

    document
      .getElementById("searchInput")
      .addEventListener("input", renderIpos);

    document
      .querySelectorAll("[data-segment]")
      .forEach((button) => {

        button.onclick = () => {

          document
            .querySelectorAll("[data-segment]")
            .forEach((item) => {
              item.classList.remove("active");
            });

          button.classList.add("active");

          selectedSegment =
            button.dataset.segment;

          renderIpos();
        };
      });


    /*
      Mobile menu
    */

    document
      .getElementById("mobileButton")
      .onclick = () => {
        document
          .getElementById("navInner")
          .classList.toggle("open");
      };


    /*
      app_info load
    */

    get(ref(database, "app_info"))
      .then((snapshot) => {

        if (snapshot.exists()) {
          const data = snapshot.val();

          document.getElementById("aboutText")
            .textContent =
            data.about || "";
        }
      })
      .catch((error) => {
        console.log("App info error:", error);
      });


    function normalize(value) {
      return String(value || "")
        .toLowerCase()
        .replace(/\s/g, "");
    }

    function statusClass(value) {

      const status =
        normalize(value);

      if (status === "open") {
        return "open";
      }

      if (
        status === "upcoming" ||
        status === "listing"
      ) {
        return "upcoming";
      }

      if (status === "closed") {
        return "closed";
      }

      return "upcoming";
    }

    function safe(value) {

      return String(value ?? "")
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;")
        .replaceAll("'", "&#039;");
    }

    function showDatabaseError(error) {

      console.log("Database error:", error);

      document.getElementById("ipoGrid").innerHTML =
        `<div class="empty">
          IPO data load नहीं हो सका।
          Firebase config और Realtime Database rules check करें।
        </div>`;
    }

  </script>
</body>
</html>
