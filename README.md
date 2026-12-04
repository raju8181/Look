# Look
batch sticker scanner 
यह रहा आपका अंतिम कोड, जिसमें सभी फीचर्स जैसे रोटेशन, ज़ूम, पैन और क्रॉपिंग मौजूद हैं, और सेक्शन दो को साफ़ रखा गया है।
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Batch Extractor & Individual QR Generator</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    :root { --primary: #0d6efd; --success: #198754; --dark: #212529; --bg: #f4f6f9; }
    body { font-family: system-ui, -apple-system, sans-serif; padding: 16px; max-width: 900px; margin: auto; background: var(--bg); color: var(--dark); }
    .card { background: #fff; padding: 18px; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.08); margin-bottom: 16px; }
    h3 { margin-top: 0; border-bottom: 1px solid #eee; padding-bottom: 8px; font-size: 1.1rem; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; margin: 10px 0; align-items: center; }
    button { padding: 9px 14px; border: none; border-radius: 6px; cursor: pointer; font-weight: 600; background: var(--primary); color: #fff; transition: 0.2s; }
    button:hover { opacity: 0.9; }
    button.secondary { background: #6c757d; }
    button.success { background: var(--success); }
    button.warning { background: #fd7e14; }
    select, textarea { padding: 9px; border: 1px solid #ced4da; border-radius: 6px; font-family: monospace; width: 100%; box-sizing: border-box; }
    .canvas-container { position: relative; width: 100%; height: 480px; border: 2px solid #adb5bd; background: #1a1a1a; border-radius: 6px; overflow: hidden; touch-action: none; }
    #viewport { width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; }
    canvas { display: block; max-width: none; max-height: none; cursor: crosshair; }
    #resultsArea { display: grid; grid-template-columns: repeat(auto-fill, minmax(175px, 1fr)); gap: 14px; margin-top: 16px; }
    .qr-card { background: #fff; border: 1px solid #dee2e6; border-radius: 8px; padding: 12px; text-align: center; box-shadow: 0 1px 4px rgba(0,0,0,0.05); }
    .qr-label { font-family: monospace; font-weight: 700; font-size: 14px; margin-bottom: 8px; word-break: break-all; color: #000; }
    .qr-box { display: flex; justify-content: center; }
    .hint { font-size: 13px; color: #555; margin: 4px 0; }
    .badge { display: inline-block; padding: 4px 10px; border-radius: 4px; font-size: 12px; font-weight: bold; background: #e9ecef; }
  </style>
</head>
<body>

<div class="card">
  <div class="row" style="justify-content: space-between; margin: 0;">
    <h3 style="border:none; margin:0;">Batch Scanner & QR Generator</h3>
    <button class="warning" onclick="copyFullHTMLCode()">कोड कॉपी करें (Copy HTML)</button>
  </div>
</div>

<div class="card">
  <h3>1. इमेज अपलोड, ज़ूम, पैन और क्रॉप</h3>
  <input type="file" id="imageInput" accept="image/*">
  
  <div class="row">
    <button class="secondary" onclick="rotateImage(-90)">↺ 90° बाएँ</button>
    <button class="secondary" onclick="rotateImage(90)">↻ 90° दाएँ</button>
    <button class="secondary" onclick="adjustZoom(0.2)">ज़ूम इन (+)</button>
    <button class="secondary" onclick="adjustZoom(-0.2)">ज़ूम आउट (-)</button>
    <button class="secondary" id="panToggleBtn" onclick="togglePanMode()">मोड: क्रॉप (Crop)</button>
    <button class="secondary" onclick="resetTransform()">रीसेट व्यू</button>
    <button class="secondary" onclick="clearSelection()">क्रॉप रीसेट</button>
  </div>
  <p class="hint">इमेज को हिलाने के लिए <b>मोड: पैन</b> चुनें (या Shift दबाकर ड्रैग करें)। क्रॉप करने के लिए <b>मोड: क्रॉप</b> में हरा बॉक्स खींचें。</p>
  
  <div class="canvas-container">
    <div id="viewport">
      <canvas id="editorCanvas"></canvas>
    </div>
  </div>
</div>

<div class="card">
  <h3>2. बैच स्कैन और QR जनरेशन</h3>
  <label style="display:block; margin-bottom:6px; font-weight:600;">बैच नंबर पैटर्न:</label>
  <select id="batchType">
    <option value="both">दोनों (10-अक्षर Alphanumeric और 4-अंक Numeric)</option>
    <option value="alpha10">केवल 10-अक्षर (उदा: D091591002, WU91500204)</option>
    <option value="num4">केवल 4-अंक (उदा: 6413, 7980, 8050)</option>
  </select>

  <div class="row" style="margin-top:12px;">
    <button onclick="runExtraction()">बैच स्कैन करें (Extract Batches)</button>
    <span id="status" class="badge">तैयार</span>
  </div>

  <label style="margin-top:12px; display:block; font-weight:600;">बैच सूची (क्रम जांचें, एडिट करें या मैन्युअल नंबर जोड़ें - प्रति लाइन एक):</label>
  <textarea id="batchList" rows="8" placeholder="यहाँ बैच नंबर्स क्रम से दिखाई देंगे..."></textarea>
  
  <div class="row" style="margin-top:12px;">
    <button class="success" style="flex:2;" onclick="generateQRs()">सभी बैच के अलग-अलग QR कोड बनाएँ</button>
    <button class="secondary" style="flex:1;" onclick="copyBatchList()">लिस्ट कॉपी करें</button>
  </div>
</div>

<div id="resultsArea"></div>

<script>
const canvas = document.getElementById('editorCanvas');
const ctx = canvas.getContext('2d');
const viewport = document.getElementById('viewport');

let baseImg = null;
let rotation = 0;
let scale = 1;
let panX = 0, panY = 0;
let panMode = false;
let isPanning = false;
let startX = 0, startY = 0;
let selection = null;
let isDrawing = false;
let drawStartX = 0, drawStartY = 0;

document.getElementById('imageInput').addEventListener('change', (e) => {
  const file = e.target.files[0];
  if (!file) return;
  const img = new Image();
  img.onload = () => {
    baseImg = img;
    rotation = 0;
    selection = null;
    resetTransform();
    updateStatus("फोटो लोड हो गई। ज़ूम करके Batch कॉलम क्रॉप करें।");
  };
  img.src = URL.createObjectURL(file);
});

function updateStatus(msg) {
  document.getElementById('status').innerText = msg;
}

function togglePanMode() {
  panMode = !panMode;
  const btn = document.getElementById('panToggleBtn');
  btn.innerText = panMode ? "मोड: पैन (Move)" : "मोड: क्रॉप (Crop)";
  btn.style.background = panMode ? "#0d6efd" : "#6c757d";
  canvas.style.cursor = panMode ? "grab" : "crosshair";
}

function rotateImage(deg) {
  if (!baseImg) return;
  rotation = (rotation + deg + 360) % 360;
  selection = null;
  resetTransform();
}

function resetTransform() {
  if (!baseImg) return;
  const rotCanvas = getRotatedCanvas();
  const container = document.querySelector('.canvas-container');
  const fitScale = Math.min(container.clientWidth / rotCanvas.width, container.clientHeight / rotCanvas.height, 1);
  scale = fitScale;
  panX = 0;
  panY = 0;
  applyTransform();
}

function adjustZoom(delta) {
  if (!baseImg) return;
  scale = Math.max(0.2, Math.min(5, scale + delta));
  applyTransform();
}

function clearSelection() {
  selection = null;
  renderCanvas();
}

function getCanvasCoords(clientX, clientY) {
  const rect = canvas.getBoundingClientRect();
  return {
    x: (clientX - rect.left) * (canvas.width / rect.width),
    y: (clientY - rect.top) * (canvas.height / rect.height)
  };
}

viewport.addEventListener('mousedown', (e) => {
  if (!baseImg) return;
  if (panMode || e.shiftKey || e.button === 1) {
    isPanning = true;
    startX = e.clientX - panX;
    startY = e.clientY - panY;
  } else {
    isDrawing = true;
    const p = getCanvasCoords(e.clientX, e.clientY);
    drawStartX = p.x;
    drawStartY = p.y;
  }
});

window.addEventListener('mousemove', (e) => {
  if (isPanning) {
    panX = e.clientX - startX;
    panY = e.clientY - startY;
    applyTransform();
  } else if (isDrawing) {
    const p = getCanvasCoords(e.clientX, e.clientY);
    selection = {
      x: Math.min(drawStartX, p.x),
      y: Math.min(drawStartY, p.y),
      w: Math.abs(p.x - drawStartX),
      h: Math.abs(p.y - drawStartY)
    };
    renderCanvas();
  }
});

window.addEventListener('mouseup', () => {
  isPanning = false;
  isDrawing = false;
});

viewport.addEventListener('touchstart', (e) => {
  if (!baseImg || e.touches.length !== 1) return;
  e.preventDefault();
  const t = e.touches[0];
  if (panMode) {
    isPanning = true;
    startX = t.clientX - panX;
    startY = t.clientY - panY;
  } else {
    isDrawing = true;
    const p = getCanvasCoords(t.clientX, t.clientY);
    drawStartX = p.x;
    drawStartY = p.y;
  }
}, { passive: false });

viewport.addEventListener('touchmove', (e) => {
  if (!baseImg || e.touches.length !== 1) return;
  e.preventDefault();
  const t = e.touches[0];
  if (isPanning) {
    panX = t.clientX - startX;
    panY = t.clientY - startY;
    applyTransform();
  } else if (isDrawing) {
    const p = getCanvasCoords(t.clientX, t.clientY);
    selection = {
      x: Math.min(drawStartX, p.x),
      y: Math.min(drawStartY, p.y),
      w: Math.abs(p.x - drawStartX),
      h: Math.abs(p.y - drawStartY)
    };
    renderCanvas();
  }
}, { passive: false });

viewport.addEventListener('touchend', () => {
  isPanning = false;
  isDrawing = false;
});

function applyTransform() {
  canvas.style.transform = `translate(${panX}px, ${panY}px) scale(${scale})`;
  renderCanvas();
}

function getRotatedCanvas() {
  const off = document.createElement('canvas');
  const octx = off.getContext('2d');
  if (rotation === 90 || rotation === 270) {
    off.width = baseImg.height;
    off.height = baseImg.width;
  } else {
    off.width = baseImg.width;
    off.height = baseImg.height;
  }
  octx.translate(off.width / 2, off.height / 2);
  octx.rotate(rotation * Math.PI / 180);
  octx.drawImage(baseImg, -baseImg.width / 2, -baseImg.height / 2);
  return off;
}

function renderCanvas() {
  if (!baseImg) return;
  const rotCanvas = getRotatedCanvas();
  canvas.width = rotCanvas.width;
  canvas.height = rotCanvas.height;
  ctx.drawImage(rotCanvas, 0, 0);

  if (selection && selection.w > 5 && selection.h > 5) {
    ctx.fillStyle = 'rgba(0, 0, 0, 0.45)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.drawImage(rotCanvas, selection.x, selection.y, selection.w, selection.h, selection.x, selection.y, selection.w, selection.h);
    ctx.strokeStyle = '#00ff66';
    ctx.lineWidth = Math.max(2, canvas.width / 300);
    ctx.strokeRect(selection.x, selection.y, selection.w, selection.h);
  }
}

function applyPreProcessing(sourceCanvas, sx, sy, sw, sh, upscale = 2.5) {
  const proc = document.createElement('canvas');
  proc.width = Math.round(sw * upscale);
  proc.height = Math.round(sh * upscale);
  const pctx = proc.getContext('2d');
  pctx.imageSmoothingEnabled = true;
  pctx.imageSmoothingQuality = 'high';
  pctx.drawImage(sourceCanvas, sx, sy, sw, sh, 0, 0, proc.width, proc.height);

  const imgData = pctx.getImageData(0, 0, proc.width, proc.height);
  const d = imgData.data;
  const w = proc.width;
  const h = proc.height;

  const grayBuf = new Float32Array(w * h);
  const contrastFactor = 1.65;
  for (let i = 0, p = 0; i < d.length; i += 4, p++) {
    const lum = 0.299 * d[i] + 0.587 * d[i + 1] + 0.114 * d[i + 2];
    const c = ((lum - 128) * contrastFactor) + 128;
    grayBuf[p] = Math.max(0, Math.min(255, c));
  }

  for (let y = 1; y < h - 1; y++) {
    for (let x = 1; x < w - 1; x++) {
      const idx = y * w + x;
      const sharp = 5 * grayBuf[idx]
        - grayBuf[idx - 1]
        - grayBuf[idx + 1]
        - grayBuf[idx - w]
        - grayBuf[idx + w];
      const clamped = Math.max(0, Math.min(255, sharp));
      const outIdx = idx * 4;
      d[outIdx] = d[outIdx + 1] = d[outIdx + 2] = clamped;
    }
  }

  pctx.putImageData(imgData, 0, 0);
  return proc;
}

function filterStrictBatches(rawText, mode) {
  const lines = rawText.split(/\r?\n/);
  const results = [];

  for (const line of lines) {
    const tokens = line.trim().split(/\s+/);
    for (let tok of tokens) {
      tok = tok.toUpperCase().replace(/[^A-Z0-9]/g, '');
      if (!tok) continue;

      if (tok.length === 10 && /^[A-Z]{1,2}[A-Z0-9]{8,9}$/.test(tok)) {
        const prefixLen = /^[A-Z]{2}/.test(tok) ? 2 : 1;
        const prefix = tok.slice(0, prefixLen);
        const suffix = tok.slice(prefixLen).replace(/O/g, '0').replace(/I/g, '1').replace(/S/g, '5');
        tok = prefix + suffix;
      }

      const isAlpha10 = /^(?:[A-Z]\d{9}|[A-Z]{2}\d{8})$/.test(tok);
      const isNum4 = /^\d{4}$/.test(tok);

      if (mode === 'alpha10' && isAlpha10) results.push(tok);
      else if (mode === 'num4' && isNum4) results.push(tok);
      else if (mode === 'both' && (isAlpha10 || isNum4)) results.push(tok);
    }
  }
  return [...new Set(results)];
}

async function runExtraction() {
  if (!baseImg) { alert("कृपया पहले फोटो अपलोड करें।"); return; }
  const batchType = document.getElementById('batchType').value;

  const rotCanvas = getRotatedCanvas();
  const sx = (selection && selection.w > 10) ? selection.x : 0;
  const sy = (selection && selection.h > 10) ? selection.y : 0;
  const sw = (selection && selection.w > 10) ? selection.w : rotCanvas.width;
  const sh = (selection && selection.h > 10) ? selection.h : rotCanvas.height;

  const cleanCanvas = applyPreProcessing(rotCanvas, sx, sy, sw, sh, 2.5);

  try {
    updateStatus("हाई-प्रिसिजन स्कैनिंग जारी है...");
    const pass1 = await Tesseract.recognize(cleanCanvas, 'eng', {
      tessedit_pageseg_mode: '6',
      tessedit_char_whitelist: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789\n '
    });
    const pass2 = await Tesseract.recognize(cleanCanvas, 'eng', {
      tessedit_pageseg_mode: '4',
      tessedit_char_whitelist: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789\n '
    });

    const combinedRaw = pass1.data.text + "\n" + pass2.data.text;
    const extracted = filterStrictBatches(combinedRaw, batchType);
    const textarea = document.getElementById('batchList');
    const existing = textarea.value.trim() ? textarea.value.trim().split(/\r?\n/).map(s => s.trim()).filter(Boolean) : [];
    const merged = [...new Set([...existing, ...extracted])];

    textarea.value = merged.join('\n');
    updateStatus(`पूर्ण: ${extracted.length} नए बैच मिले (कुल: ${merged.length})।`);
  } catch (err) {
    updateStatus("त्रुटि: " + err.message);
  }
}

function generateQRs() {
  const raw = document.getElementById('batchList').value;
  const resultsArea = document.getElementById('resultsArea');
  resultsArea.innerHTML = "";

  const batches = [...new Set(raw.split(/[\r\n,]+/).map(s => s.trim()).filter(Boolean))];
  if (batches.length === 0) {
    alert("कृपया कम से कम एक बैच नंबर दर्ज करें या स्कैन करें।");
    return;
  }

  batches.forEach((batch, index) => {
    const card = document.createElement('div');
    card.className = 'qr-card';
    card.innerHTML = `<div class="qr-label">${index + 1}. ${batch}</div><div class="qr-box"></div>`;
    resultsArea.appendChild(card);

    new QRCode(card.querySelector('.qr-box'), {
      text: batch,
      width: 140,
      height: 140,
      correctLevel: QRCode.CorrectLevel.H
    });
  });
  updateStatus(`${batches.length} अलग-अलग QR कोड जनरेट किए गए।`);
}

function copyBatchList() {
  const text = document.getElementById('batchList').value;
  if (!text.trim()) return;
  navigator.clipboard.writeText(text).then(() => updateStatus("बैच लिस्ट कॉपी हो गई!"));
}

function copyFullHTMLCode() {
  const fullHtml = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
  navigator.clipboard.writeText(fullHtml).then(() => {
    updateStatus("पूरा HTML कोड क्लिपबोर्ड पर कॉपी हो गया!");
    alert("पूरा HTML कोड कॉपी हो गया है।");
  });
}
</script>
</body>
</html>

