# FluxMRC
Offline MRC PDF Compressor with on-device OCR, PDF/A-1b &amp; Adaptive AI — by Fariborz Developer
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FluxMRC — Offline MRC PDF Compressor &amp; OCR by Fariborz Developer</title>
  <meta name="description" content="Shrink 1 GB PDFs to under 100 MB 100% offline on Android using Mixed Raster Content (MRC), on-device OCR, PDF/A-1b, and Adaptive AI." />
  <style>
    :root {
      --bg: #070b12;
      --glass: rgba(20, 28, 42, 0.58);
      --glass-border: rgba(255, 255, 255, 0.14);
      --text: #f1f5f9;
      --muted: #94a3b8;
      --crimson: #e11d48;
      --cyan: #22d3ee;
      --blue: #3b82f6;
      --green: #10b981;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      overflow-x: hidden;
      min-height: 100vh;
    }
    .ambient {
      position: fixed; inset: 0; z-index: -1; pointer-events: none;
      background:
        radial-gradient(circle at 15% 15%, rgba(225, 29, 72, 0.22), transparent 42%),
        radial-gradient(circle at 85% 25%, rgba(34, 211, 238, 0.18), transparent 44%),
        radial-gradient(circle at 50% 85%, rgba(59, 130, 246, 0.16), transparent 48%);
    }
    .container { max-width: 980px; margin: 0 auto; padding: 20px 18px 60px; }
    .glass {
      background: var(--glass);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid var(--glass-border);
      border-radius: 24px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }
    nav {
      display: flex; align-items: center; justify-content: space-between;
      padding: 12px 18px; margin-bottom: 28px; position: sticky; top: 12px; z-index: 20;
    }
    .brand { display: flex; align-items: center; gap: 12px; font-weight: 800; font-size: 1.2rem; letter-spacing: -0.02em; }
    .nav-btn {
      background: linear-gradient(135deg, var(--cyan), var(--blue));
      color: #06101c; font-weight: 700; text-decoration: none;
      padding: 9px 18px; border-radius: 999px; font-size: 0.9rem;
    }
    .hero { padding: 34px 24px; text-align: center; margin-bottom: 24px; }
    .pill {
      display: inline-block; padding: 6px 14px; border-radius: 999px; font-size: 0.8rem; font-weight: 600;
      background: rgba(34, 211, 238, 0.12); border: 1px solid rgba(34, 211, 238, 0.35); color: var(--cyan);
      margin-bottom: 16px;
    }
    h1 {
      font-size: clamp(1.9rem, 5vw, 3rem); line-height: 1.15; font-weight: 800; margin-bottom: 14px;
      background: linear-gradient(135deg, #ffffff 35%, #67e8f9 100%);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }
    .subtitle { color: var(--muted); max-width: 640px; margin: 0 auto 26px; font-size: 1rem; }
    .dl-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; margin-top: 18px;
    }
    .dl-card {
      display: flex; flex-direction: column; align-items: center; padding: 14px 16px; border-radius: 18px;
      text-decoration: none; color: var(--text);
      background: rgba(255, 255, 255, 0.05); border: 1px solid rgba(255, 255, 255, 0.12);
      transition: transform 0.2s, border-color 0.2s;
    }
    .dl-card:hover { transform: translateY(-2px); border-color: var(--cyan); }
    .dl-primary {
      background: linear-gradient(135deg, rgba(34, 211, 238, 0.22), rgba(59, 130, 246, 0.24));
      border-color: rgba(34, 211, 238, 0.55);
    }
    .dl-card strong { font-size: 0.98rem; }
    .dl-card span { font-size: 0.78rem; color: var(--muted); margin-top: 2px; }
    .section-title { font-size: 1.25rem; font-weight: 700; margin: 28px 0 14px; }
    .features { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 14px; }
    .feat { padding: 20px; }
    .feat h3 { font-size: 1.02rem; margin-bottom: 6px; color: #fff; }
    .feat p { font-size: 0.88rem; color: var(--muted); }
    .roadmap { padding: 24px; margin-top: 22px; }
    .bar-bg {
      height: 12px; border-radius: 999px; background: rgba(255,255,255,0.08); overflow: hidden; margin: 12px 0;
    }
    .bar-fill {
      width: 10%; height: 100%; border-radius: 999px;
      background: linear-gradient(90deg, var(--crimson), var(--cyan));
    }
    .donate-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 12px; margin-top: 14px; }
    .wallet {
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
      padding: 12px 14px; border-radius: 16px; background: rgba(255,255,255,0.04); border: 1px solid var(--glass-border);
      font-size: 0.85rem;
    }
    .copy-btn {
      background: rgba(34,211,238,0.16); color: var(--cyan); border: 1px solid rgba(34,211,238,0.35);
      padding: 6px 12px; border-radius: 999px; cursor: pointer; font-weight: 600; font-size: 0.78rem;
    }
    footer { margin-top: 32px; padding: 22px; text-align: center; font-size: 0.86rem; color: var(--muted); }
    footer a { color: var(--cyan); text-decoration: none; margin: 0 8px; }
  </style>
</head>
<body>
  <div class="ambient"></div>
  <div class="container">
    <nav class="glass">
      <div class="brand">
        <svg width="34" height="34" viewBox="0 0 64 64" fill="none" aria-hidden="true">
          <rect width="64" height="64" rx="16" fill="#0B101B"/>
          <path d="M16 16L36 22L28 46L16 16Z" fill="#BE123C"/>
          <path d="M36 22L50 26L42 32L36 22Z" fill="#E11D48"/>
          <path d="M28 46L36 22L42 36L28 46Z" fill="#F43F5E"/>
          <path d="M35 20L27 47" stroke="#22D3EE" stroke-width="2.5" stroke-linecap="round"/>
        </svg>
        <span>FluxMRC</span>
      </div>
      <a class="nav-btn" href="https://github.com/Fariborz-devs/FluxMRC/releases/latest">Download APK</a>
    </nav>

    <section class="glass hero">
      <div class="pill">100% Offline MRC Engine • Android</div>
      <h1>Shrink 1 GB PDFs to &lt;100 MB.<br/>Zero Quality Loss.</h1>
      <p class="subtitle">
        Mixed Raster Content (MRC) 3-layer compression, on-device ML Kit OCR, PDF/A-1b archival export,
        free-zoom Before/After preview, and Adaptive AI — built by <strong>Fariborz Developer</strong>.
      </p>
      <div class="dl-grid">
        <a class="dl-card dl-primary" href="https://github.com/Fariborz-devs/FluxMRC/releases/latest">
          <strong>Universal APK</strong>
          <span>Works on all Android phones</span>
        </a>
        <a class="dl-card" href="https://github.com/Fariborz-devs/FluxMRC/releases/latest">
          <strong>arm64-v8a</strong>
          <span>Recommended • Modern 64-bit</span>
        </a>
        <a class="dl-card" href="https://github.com/Fariborz-devs/FluxMRC/releases/latest">
          <strong>armeabi-v7a</strong>
          <span>Legacy 32-bit devices</span>
        </a>
        <a class="dl-card" href="https://github.com/Fariborz-devs/FluxMRC/releases/latest">
          <strong>x86_64</strong>
          <span>Tablets &amp; Emulators</span>
        </a>
      </div>
    </section>

    <h2 class="section-title">Why FluxMRC?</h2>
    <div class="features">
      <div class="glass feat">
        <h3>1–10 MRC Scale &amp; Sharp Text</h3>
        <p>Separates crisp 1-bit text masks from smoothed backgrounds so scanned books shrink up to 10x while keeping fine text razor-sharp.</p>
      </div>
      <div class="glass feat">
        <h3>Unlimited Free-Zoom Preview</h3>
        <p>Pick any file and exact page number before starting. Pinch &amp; zoom freely side-by-side to inspect Before vs After quality.</p>
      </div>
      <div class="glass feat">
        <h3>Offline-First Adaptive AI</h3>
        <p>Analyzes each PDF locally and picks optimal settings per file—plus optional cloud AI chat &amp; reference-image matching when online.</p>
      </div>
      <div class="glass feat">
        <h3>Background Service + Live Progress</h3>
        <p>Runs reliably in a foreground service with live percentage notifications even when minimized or swiped from Recents.</p>
      </div>
      <div class="glass feat">
        <h3>On-Device OCR &amp; PDF/A-1b</h3>
        <p>Embeds searchable invisible text layers offline with ML Kit and outputs fast Xodo-compatible PDFs or archival PDF/A-1b.</p>
      </div>
      <div class="glass feat">
        <h3>Liquid Glass &amp; Switchable Icons</h3>
        <p>Modern Liquid Glass, Classic Material, and AMOLED themes with 7 selectable app launcher icons and compression FX.</p>
      </div>
    </div>

    <section class="glass roadmap">
      <h2 style="font-size:1.15rem;margin-bottom:6px;">Next Milestone: v2.5 Built-in PDF Reader &amp; Editor</h2>
      <p style="font-size:0.88rem;color:var(--muted);">
        FluxMRC is 100% free with no paywalls. Community support helps fund the built-in PDF reader &amp; annotation update.
      </p>
      <div class="bar-bg"><div class="bar-fill"></div></div>
      <div class="donate-row">
        <div class="wallet">
          <div><strong>TON Wallet:</strong> <span id="tonAddr">****...****</span></div>
          <button class="copy-btn" onclick="copyText('tonAddr')">Copy</button>
        </div>
        <div class="wallet">
          <div><strong>USDT (TRC20):</strong> <span id="usdtAddr">****...****</span></div>
          <button class="copy-btn" onclick="copyText('usdtAddr')">Copy</button>
        </div>
      </div>
    </section>

    <footer class="glass" id="privacy">
      <p><strong>Privacy Policy:</strong> FluxMRC processes all PDFs, images, and OCR 100% locally on your device. No files are uploaded unless you explicitly choose Online AI features.</p>
      <p style="margin-top:10px;">
        Developed by <strong>Fariborz Developer</strong> •
        <a href="mailto:fariborz.devs@gmail.com">fariborz.devs@gmail.com</a> •
        <a href="https://t.me/YOUR_TELEGRAM_ID">Telegram</a> •
        <a href="https://github.com/Fariborz-devs/FluxMRC">GitHub</a>
      </p>
    </footer>
  </div>
  <script>
    function copyText(id) {
      const val = document.getElementById(id).innerText;
      navigator.clipboard?.writeText(val);
      alert("Copied: " + val);
    }
  </script>
</body>
</html>
