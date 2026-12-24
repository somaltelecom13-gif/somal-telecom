<!DOCTYPE html>
<html lang="pa">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Somal Telecom — QR Shop Poster & Custom Domain Guide</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Gurmukhi:wght@400;600;700;800&family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Inter', 'Noto Sans Gurmukhi', sans-serif;
      background: #f1f5f9;
      color: #0f172a;
      padding: 20px;
    }
    .app-wrap { max-width: 820px; margin: 0 auto; }
    .tabs {
      display: flex;
      gap: 10px;
      margin-bottom: 18px;
    }
    .tab-btn {
      flex: 1;
      padding: 12px 16px;
      border: 1px solid #cbd5e1;
      background: #ffffff;
      color: #334155;
      font-weight: 700;
      border-radius: 10px;
      cursor: pointer;
      font-size: 15px;
    }
    .tab-btn.active {
      background: #0d6efd;
      color: #ffffff;
      border-color: #0d6efd;
    }
    .controls {
      background: #ffffff;
      padding: 18px;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.06);
      margin-bottom: 20px;
    }
    .controls label {
      display: block;
      font-weight: 700;
      font-size: 14px;
      margin-bottom: 6px;
      color: #1e293b;
    }
    .input-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }
    .input-row input {
      flex: 1;
      min-width: 240px;
      padding: 10px 12px;
      border: 1px solid #94a3b8;
      border-radius: 8px;
      font-size: 14px;
    }
    .btn {
      padding: 10px 18px;
      border: none;
      border-radius: 8px;
      font-weight: 700;
      font-size: 14px;
      cursor: pointer;
    }
    .btn-primary { background: #0d6efd; color: #fff; }
    .btn-success { background: #198754; color: #fff; }
    .btn-row { display: flex; gap: 10px; flex-wrap: wrap; }

    /* Printable A4 Shop Poster */
    .poster {
      background: #ffffff;
      border: 4px solid #0d6efd;
      border-radius: 18px;
      padding: 36px 28px;
      text-align: center;
      box-shadow: 0 8px 28px rgba(13,110,253,0.12);
      max-width: 680px;
      margin: 0 auto;
    }
    .brand {
      font-size: 38px;
      font-weight: 800;
      color: #0d6efd;
      letter-spacing: 0.5px;
      margin-bottom: 4px;
    }
    .location {
      font-size: 17px;
      font-weight: 600;
      color: #334155;
      margin-bottom: 20px;
    }
    .services-box {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 18px 20px;
      text-align: left;
      margin-bottom: 24px;
    }
    .service-item {
      padding: 10px 0;
      border-bottom: 1px dashed #cbd5e1;
      font-size: 16px;
      line-height: 1.5;
    }
    .service-item:last-child { border-bottom: none; }
    .service-item strong { color: #0f172a; }
    .qr-section {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin: 18px 0;
    }
    .qr-cta {
      font-size: 18px;
      font-weight: 700;
      color: #0d6efd;
      margin-bottom: 14px;
    }
    #qrcode {
      padding: 16px;
      background: #ffffff;
      border: 2px solid #0f172a;
      border-radius: 12px;
      display: inline-block;
    }
    .qr-url-label {
      margin-top: 10px;
      font-size: 14px;
      color: #475569;
      word-break: break-all;
    }
    .contact-bar {
      margin-top: 22px;
      background: #198754;
      color: #ffffff;
      padding: 14px 20px;
      border-radius: 12px;
      font-size: 22px;
      font-weight: 800;
    }

    /* Domain Guide Card */
    .guide-card {
      background: #ffffff;
      padding: 28px;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.06);
      line-height: 1.65;
    }
    .guide-card h2 { color: #0d6efd; margin-bottom: 12px; }
    .guide-card h3 { margin: 18px 0 8px; color: #0f172a; }
    .guide-card ol, .guide-card ul { margin-left: 20px; }
    .guide-card li { margin-bottom: 8px; }
    code {
      background: #f1f5f9;
      padding: 2px 6px;
      border-radius: 4px;
      font-family: monospace;
      font-size: 13px;
    }
    .hidden { display: none; }

    @media print {
      body { background: #ffffff; padding: 0; }
      .tabs, .controls { display: none !important; }
      .poster {
        box-shadow: none;
        border: 4px solid #0d6efd;
        max-width: 100%;
        margin: 0 auto;
        page-break-inside: avoid;
      }
    }
  </style>
</head>
<body>
  <div class="app-wrap">
    <div class="tabs">
      <button class="tab-btn active" onclick="showTab('qr', this)">QR Shop Poster Generator</button>
      <button class="tab-btn" onclick="showTab('domain', this)">Custom Domain Guide</button>
    </div>

    <!-- TAB 1: QR POSTER -->
    <div id="tab-qr">
      <div class="controls">
        <label for="site-url">Paste your live website link (Netlify / GitHub Pages / Custom Domain):</label>
        <div class="input-row">
          <input id="site-url" type="url" placeholder="Paste your live https:// link here" value="" />
          <button class="btn btn-primary" onclick="generateQR()">Update QR Code</button>
        </div>
        <div class="btn-row">
          <button class="btn btn-success" onclick="window.print()">Print A4 Shop Poster</button>
          <button class="btn btn-primary" onclick="downloadQR()">Download QR Image (PNG)</button>
        </div>
      </div>

      <div class="poster">
        <div class="brand">SOMAL TELECOM</div>
        <div class="location">ਕੋਠੇ ਪੋਨਾ, ਜਗਰਾਓਂ (Kothe Pona, Jagraon)</div>

        <div class="services-box">
          <div class="service-item">
            <strong>1. CCTV Surveillance Systems:</strong> CP Plus IP &amp; Hikvision cameras, 8-Ch NVR, PoE switch, CAT6 outdoor cabling, gCMOB live viewing.
          </div>
          <div class="service-item">
            <strong>2. Computer &amp; Laptop Repair:</strong> Windows 10/11 installation, firmware updates &amp; troubleshooting.
          </div>
          <div class="service-item">
            <strong>3. Online Work, Websites &amp; Village Services:</strong> ਵੈੱਬਸਾਈਟ ਅਤੇ ਪਿੰਡ ਦੀਆਂ ਆਨਲਾਈਨ ਸੇਵਾਵਾਂ।
          </div>
        </div>

        <div class="qr-section">
          <div class="qr-cta">Scan to Chat with Somal AI Helper<br>ਸਵਾਲ ਪੁੱਛਣ ਲਈ ਸਕੈਨ ਕਰੋ</div>
          <div id="qrcode"></div>
          <div class="qr-url-label" id="url-display">Enter your live website link above</div>
        </div>

        <div class="contact-bar">WhatsApp / Call: 9781004116</div>
      </div>
    </div>

    <!-- TAB 2: CUSTOM DOMAIN GUIDE -->
    <div id="tab-domain" class="guide-card hidden">
      <h2>How to Connect a Custom Domain (e.g., somaltelecom.in)</h2>
      <p>Once your <code>index.html</code> is live on Netlify or GitHub Pages, follow these steps to replace the free URL with your own domain name:</p>

      <h3>Step 1: Buy a Domain</h3>
      <p>Purchase an available domain (such as <code>somaltelecom.in</code> or <code>somaltelecom.com</code>) from a registrar like Hostinger, GoDaddy, or Namecheap.</p>

      <h3>Step 2: Add the Domain in Your Host</h3>
      <ul>
        <li><strong>If using Netlify:</strong> Open your site → <strong>Domain management</strong> → <strong>Add custom domain</strong> → enter your domain name.</li>
        <li><strong>If using GitHub Pages:</strong> Open your repository → <strong>Settings</strong> → <strong>Pages</strong> → <strong>Custom domain</strong> → enter your domain and click <strong>Save</strong>.</li>
      </ul>

      <h3>Step 3: Update DNS Records at Your Registrar</h3>
      <ol>
        <li>Open your domain registrar’s <strong>DNS Management</strong> page.</li>
        <li>Add the <strong>A Record</strong> (for the root domain <code>@</code>) and the <strong>CNAME Record</strong> (for <code>www</code>) shown by Netlify or GitHub Pages.</li>
        <li>Save the changes and remove any conflicting old records pointing to a parked page.</li>
      </ol>

      <h3>Step 4: Wait for HTTPS (Padlock)</h3>
      <p>DNS propagation typically takes anywhere from 15 minutes to 24 hours. Once verified, both Netlify and GitHub Pages automatically issue a free HTTPS SSL certificate so customers see the secure padlock icon.</p>
    </div>
  </div>

  <script>
    let qrInstance = null;

    function showTab(name, btn) {
      document.getElementById('tab-qr').classList.toggle('hidden', name !== 'qr');
      document.getElementById('tab-domain').classList.toggle('hidden', name !== 'domain');
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
    }

    function generateQR() {
      const raw = document.getElementById('site-url').value.trim();
      const target = raw || 'https://wa.me/919781004116';
      const container = document.getElementById('qrcode');
      container.innerHTML = '';
      qrInstance = new QRCode(container, {
        text: target,
        width: 210,
        height: 210,
        colorDark: '#0f172a',
        colorLight: '#ffffff',
        correctLevel: QRCode.CorrectLevel.H
      });
      document.getElementById('url-display').textContent = raw
        ? raw
        : 'Default: WhatsApp Direct Chat (9781004116) — paste your site link above to update';
    }

    function downloadQR() {
      const canvas = document.querySelector('#qrcode canvas');
      if (!canvas) {
        alert('Please click Update QR Code first.');
        return;
      }
      const link = document.createElement('a');
      link.download = 'somal-telecom-qr.png';
      link.href = canvas.toDataURL('image/png');
      link.click();
    }

    generateQR();
  </script>
</body>
</html>
