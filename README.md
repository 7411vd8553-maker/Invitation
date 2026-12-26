<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Key Corners | Exclusive Client Experience</title>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;700&family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --navy: #0a192f;
      --navy-light: #112240;
      --gold: #d4af37;
      --gold-light: #f3e5ab;
      --text-light: #e6f1ff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background: radial-gradient(circle at center, #112240 0%, #060f1d 100%);
      color: var(--text-light);
      font-family: 'Montserrat', sans-serif;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      overflow-x: hidden;
    }

    .card-container {
      width: 100%;
      max-width: 480px;
      position: relative;
      perspective: 1200px;
    }

    /* Front Cover (Tap to Open) */
    .cover-card, .inner-card {
      background: var(--navy);
      border: 2px solid var(--gold);
      border-radius: 14px;
      padding: 36px 28px;
      text-align: center;
      box-shadow: 0 25px 50px rgba(0, 0, 0, 0.7), inset 0 0 0 6px var(--navy), inset 0 0 0 7px rgba(212, 175, 55, 0.45);
      transition: all 0.7s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .inner-card {
      display: none;
      opacity: 0;
      transform: translateY(20px) scale(0.97);
    }

    .inner-card.show {
      display: block;
      animation: fadeUp 0.8s forwards;
    }

    @keyframes fadeUp {
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .monogram {
      width: 72px;
      height: 72px;
      margin: 0 auto 20px;
      border: 2px solid var(--gold);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Cinzel', serif;
      font-size: 26px;
      color: var(--gold);
      background: rgba(212, 175, 55, 0.08);
      letter-spacing: 2px;
    }

    .brand-title {
      font-family: 'Cinzel', serif;
      font-size: 30px;
      letter-spacing: 4px;
      color: var(--gold);
      margin-bottom: 6px;
    }

    .brand-sub {
      font-size: 11px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--gold-light);
      opacity: 0.9;
      margin-bottom: 24px;
    }

    .divider {
      height: 1px;
      width: 60%;
      margin: 18px auto;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
    }

    .quote {
      font-family: 'Playfair Display', serif;
      font-style: italic;
      font-size: 20px;
      line-height: 1.5;
      color: var(--gold-light);
      margin: 22px 0;
    }

    .tap-btn {
      margin-top: 26px;
      padding: 14px 32px;
      background: transparent;
      border: 1.5px solid var(--gold);
      color: var(--gold);
      font-family: 'Cinzel', serif;
      font-size: 13px;
      letter-spacing: 2.5px;
      text-transform: uppercase;
      border-radius: 50px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .tap-btn:hover {
      background: var(--gold);
      color: var(--navy);
      box-shadow: 0 0 20px rgba(212, 175, 55, 0.5);
    }

    /* Inner Card Elements */
    .hero-image-wrap {
      position: relative;
      border: 1.5px solid var(--gold);
      border-radius: 8px;
      overflow: hidden;
      margin: 16px 0 22px;
    }

    .hero-image-wrap img {
      width: 100%;
      height: 220px;
      object-fit: cover;
      display: block;
    }

    .section-tag {
      font-family: 'Cinzel', serif;
      font-size: 12px;
      letter-spacing: 3px;
      color: var(--gold);
      text-transform: uppercase;
      margin-bottom: 8px;
    }

    .body-text {
      font-size: 13.5px;
      line-height: 1.7;
      color: #d6e2f0;
      margin-bottom: 18px;
    }

    .highlights {
      display: flex;
      justify-content: space-around;
      gap: 8px;
      margin: 18px 0;
      padding: 12px;
      background: rgba(212, 175, 55, 0.06);
      border-radius: 8px;
      border: 1px solid rgba(212, 175, 55, 0.25);
    }

    .highlight-item span {
      display: block;
      font-family: 'Cinzel', serif;
      color: var(--gold);
      font-size: 15px;
      font-weight: 700;
    }

    .highlight-item small {
      font-size: 10px;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: var(--gold-light);
    }

    .cta-group {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 22px;
    }

    .cta-primary {
      display: block;
      text-decoration: none;
      background: var(--gold);
      color: var(--navy);
      padding: 13px;
      border-radius: 6px;
      font-weight: 600;
      font-size: 13px;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .cta-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 18px rgba(212, 175, 55, 0.35);
    }

    .cta-secondary {
      display: block;
      text-decoration: none;
      border: 1px solid var(--gold);
      color: var(--gold);
      padding: 11px;
      border-radius: 6px;
      font-size: 12px;
      letter-spacing: 1.5px;
      text-transform: uppercase;
    }

    .footer-note {
      margin-top: 20px;
      font-size: 11px;
      color: #8ea4be;
      letter-spacing: 0.5px;
    }
  </style>
</head>
<body>
  <div class="card-container">
    <!-- COVER VIEW (Inspired by Tap-to-View Invitation) -->
    <div class="cover-card" id="coverCard">
      <div class="monogram">KC</div>
      <h1 class="brand-title">KEY CORNERS</h1>
      <p class="brand-sub">Architecture • Constructions • Interiors</p>
      <div class="divider"></div>
      <p class="quote">"A house is built with walls and beams, but a home is crafted from love and dreams."</p>
      <p class="body-text" style="font-size:12.5px; opacity:0.85;">
        An exclusive invitation to explore bespoke spaces with<br><strong>Build With Yallani</strong>
      </p>
      <button class="tap-btn" onclick="openCard()">Tap to View Invitation</button>
    </div>

    <!-- INNER CARD VIEW -->
    <div class="inner-card" id="innerCard">
      <div class="monogram" style="width:52px;height:52px;font-size:19px;margin-bottom:10px;">KC</div>
      <h2 class="brand-title" style="font-size:24px;">KEY CORNERS</h2>
      <p class="brand-sub" style="margin-bottom:10px;">Build With Yallani</p>

      <div class="hero-image-wrap">
        <!-- Replace src with your own 4K image URL from keycorners.com or GitHub repo -->
        <img src="https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?auto=format&fit=crop&w=1600&q=90" alt="Luxury Modern Home" />
      </div>

      <p class="section-tag">You Are Cordially Invited</p>
      <p class="quote" style="font-size:17px; margin:8px 0 14px;">
        "Every corner of your space holds a story waiting to be told. Let's write yours together."
      </p>

      <p class="body-text">
        Step into a world where visionary architecture, bespoke interiors, and master construction unite to build your lifetime sanctuary. Enjoy a <strong>Complimentary Design Walkthrough & Turnkey Home Consultation</strong>.
      </p>

      <div class="highlights">
        <div class="highlight-item">
          <span>200+</span>
          <small>Homes Delivered</small>
        </div>
        <div class="highlight-item">
          <span>3D</span>
          <small>Visualization</small>
        </div>
        <div class="highlight-item">
          <span>100%</span>
          <small>Turnkey Design</small>
        </div>
      </div>

      <div class="cta-group">
        <a href="https://www.keycorners.com/" target="_blank" class="cta-primary">Explore Key Corners Portfolio</a>
        <a href="https://www.instagram.com/buildwithyallani" target="_blank" class="cta-secondary">Follow @buildwithyallani</a>
      </div>

      <p class="footer-note">
        Bangalore's Premier Turnkey Construction & Interior Firm<br>
        <a href="#" onclick="resetCard(); return false;" style="color:var(--gold); text-decoration:none;">← Back to Cover</a>
      </p>
    </div>
  </div>

  <script>
    function openCard() {
      const cover = document.getElementById('coverCard');
      const inner = document.getElementById('innerCard');
      cover.style.display = 'none';
      inner.classList.add('show');
    }

    function resetCard() {
      const cover = document.getElementById('coverCard');
      const inner = document.getElementById('innerCard');
      inner.classList.remove('show');
      cover.style.display = 'block';
    }
  </script>
</body>
</html>

