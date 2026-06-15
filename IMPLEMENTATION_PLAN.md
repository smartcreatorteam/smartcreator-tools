# SmartCreator Tools — Technikai implementációs terv

> Ez a dokumentum a 3 eszköz **pontos felépítését** és a **kulcsfontosságú JavaScript függvényeket** írja le. A `shared.css` és a főoldal (`index.html`) már kész — ezek a tervek azt mutatják meg, hogyan épül rájuk a 3 aloldal.

---

## 0. Repo-struktúra és közös szabályok

```
/
├─ index.html            → href="./shared.css"
├─ shared.css            → KÉSZ (közös dizájnrendszer)
├─ audio-to-video/
│  └─ index.html         → href="../shared.css"   (+ opcionális /vendor mappa, lásd 1.2)
├─ qr-generator/
│  └─ index.html         → href="../shared.css"
└─ photo-optimizer/
   └─ index.html         → href="../shared.css"
```

**Minden aloldal ugyanazt a héjat használja** (rack-sín fejléc „← vissza” linkkel, `.label` + cím, `.panel` a vezérlőknek, `.preview` az eredménynek). Egységes sablon az aloldal tetejére:

```html
<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Audio Shorts — SmartCreator Tools</title>
  <link rel="stylesheet" href="../shared.css" />  <!-- FIGYELEM: ../ az aloldalakon! -->
</head>
<body>
  <header class="rail">
    <a class="rail__brand" href="../"><span class="mk"></span> ← SmartCreator·Tools</a>
    <span class="rail__status"><span class="dot"><span class="led is-on"></span> LOCAL</span></span>
  </header>
  <main class="section wrap">
    <p class="label"><span class="idx">[01]</span> · AUDIO</p>
    <h1 class="h2" style="margin:10px 0 28px;">Audio Shorts</h1>
    <div class="tool-grid tool-grid--split">
      <!-- BAL: vezérlők (.panel) -->
      <!-- JOBB: előnézet (.preview) -->
    </div>
  </main>
  <!-- ide jön az eszköz <script>-je -->
</body>
</html>
```

**Globális stabilitási alapelvek**

- Minden feldolgozás kliensoldali → semmilyen `fetch()` nem megy felhasználói adattal külső szerverre.
- Minden `try/catch`-be van zárva, és a hibák a felület nyelvén jelennek meg (mit rontottam el / hogyan javítom), nem dobott exception-ként.
- Nagy bemenetnél a memóriát kíméljük (lásd WORKERFS az 1. eszköznél).

---

## 1. Eszköz — „Audio Shorts” (Audio → MP4)

**Cél:** hangfájl + 1 állókép → letölthető `.mp4`, amit a TikTok/Shorts elfogad.
**Mag:** `ffmpeg.wasm` **v0.12.10, single-thread** (`@ffmpeg/core`, NEM `core-mt`).

### 1.1 Miért pont single-thread? (és miért megy így GitHub Pages-en)

A multi-thread mag `SharedArrayBuffer`-t igényel, ami csak `crossOriginIsolated` környezetben él — ahhoz **COOP/COEP HTTP-fejlécek** kellenek. **A GitHub Pages nem tud ilyen fejléceket küldeni**, ezért a multi-thread mag ott elvi szinten sem tölthető be. A single-thread mag ezzel szemben fejlécek nélkül is fut → ez nem kompromisszum, hanem a GitHub Pages **egyetlen járható útja**. (Cserébe lassabb, de egy állóképes kódolás amúgy is villámgyors.)

### 1.2 ⚠️ A LEGGYAKORIBB BUKTATÓ: a belső Web Worker

A v0.12-es `@ffmpeg/ffmpeg` a magot **egy Web Workerben** futtatja. Ha ez a worker egy **CDN-ről (cross-origin URL-ről)** próbál elindulni egy `…github.io` oldalon, a böngésző **same-origin policy** miatt blokkolja. Két megoldás:

**(A) Gyorsindítás — CDN + `toBlobURL`** *(a magot blobbá alakítjuk, ami már azonos origin):*

```html
<!-- A globálokat definiáló script-ek (önmagukban még nem indítanak workert) -->
<script src="https://cdn.jsdelivr.net/npm/@ffmpeg/ffmpeg@0.12.10/dist/umd/ffmpeg.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@ffmpeg/util@0.12.1/dist/umd/index.js"></script>
```

**(B) Sziklaszilárd, ÉLES út — self-host** *(ezt ajánlom GitHub Pages-re):*
Töltsd le EGYSZER jsDelivr-ről ezt a 4 fájlt, és commitold a repóba `audio-to-video/vendor/` alá:
`ffmpeg.js`, `ffmpeg-core.js`, `ffmpeg-core.wasm`, valamint a `@ffmpeg/ffmpeg` worker-chunkját (`814.ffmpeg.js` vagy aktuális neve). Így minden azonos originról jön → a worker is működik, **és az eszköz OFFLINE is fut** (ami a termék ígérete). A bájtok továbbra is jsDelivr-ből származnak, csak egyszer „befagyasztva”.

### 1.3 Betöltő függvény

```javascript
// ffmpeg.js + util globálok a v0.12 UMD buildben:
//   window.FFmpegWASM = { FFmpeg }
//   window.FFmpegUtil = { fetchFile, toBlobURL, downloadWithProgress }
const { FFmpeg }            = FFmpegWASM;
const { fetchFile, toBlobURL } = FFmpegUtil;

let ffmpeg = null;          // egyszer töltünk, utána újrahasználjuk

async function getFFmpeg(onLog, onProgress) {
  if (ffmpeg) return ffmpeg;

  ffmpeg = new FFmpeg();

  // Naplósor és haladás kötése MÉG a load() előtt
  ffmpeg.on('log', ({ message }) => onLog?.(message));
  ffmpeg.on('progress', ({ progress }) => onProgress?.(Math.max(0, Math.min(1, progress))));

  // Single-thread mag jsDelivr-ről, blobként (A út).
  // (B útnál a baseURL = './vendor', és nincs szükség toBlobURL-re az azonos origin miatt.)
  const baseURL = 'https://cdn.jsdelivr.net/npm/@ffmpeg/core@0.12.10/dist/umd';

  try {
    await ffmpeg.load({
      coreURL: await toBlobURL(`${baseURL}/ffmpeg-core.js`,   'text/javascript'),
      wasmURL: await toBlobURL(`${baseURL}/ffmpeg-core.wasm`, 'application/wasm'),
      // NINCS workerURL → single-thread.
      // Ha cross-origin worker hibát kapsz: válts a (B) self-host útra,
      // vagy adj meg classWorkerURL-t blobként.
    });
  } catch (err) {
    ffmpeg = null;
    throw new Error('Az FFmpeg motort nem sikerült betölteni. Próbáld újra, vagy használd a self-hostolt fájlokat (lásd vendor/).');
  }
  return ffmpeg;
}
```

### 1.4 Kódoló függvény — WORKERFS-szel a hangra (memóriakímélés)

**Kulcsötlet a WORKERFS-hez:** a WORKERFS **csak olvasásra**, *lustán* csatol fájlokat (nem másolja a teljes hangot a WASM-memóriába). Ezért:
- **kép** (kicsi) → sima MEMFS írás (`writeFile`),
- **hang** (nagy) → **WORKERFS mount**,
- **kimenet** (`.mp4`) → MEMFS-be (a WORKERFS írásra nem jó), majd `readFile`.

```javascript
async function encodeToMp4(audioFile, imageFile, { onLog, onProgress } = {}) {
  const ff = await getFFmpeg(onLog, onProgress);

  // 1) Kép a memória-FS-be (kicsi, nyugodtan bemásolható)
  await ff.writeFile('cover.jpg', await fetchFile(imageFile));

  // 2) Hang WORKERFS-re csatolva (NEM eszi meg a memóriát)
  const MOUNT = '/in';
  await ff.createDir(MOUNT);
  await ff.mount('WORKERFS', { files: [audioFile] }, MOUNT);
  const audioPath = `${MOUNT}/${audioFile.name}`;   // pl. /in/beszelgetes.mp3

  // 3) Kódolás. Bázisparancs + 2 fontos kiegészítés:
  //    -vf scale=…  → yuv420p PÁROS szélességet/magasságot követel; ez levágja a páratlan pixelt
  //    -tune stillimage → az x264-et állóképre optimalizálja (gyorsabb, kisebb fájl)
  //    -movflags +faststart → a moov atom a fájl elejére kerül (gyorsabb feltöltés/lejátszás)
  await ff.exec([
    '-loop', '1',
    '-i', 'cover.jpg',
    '-i', audioPath,
    '-vf', 'scale=trunc(iw/2)*2:trunc(ih/2)*2',
    '-c:v', 'libx264',
    '-preset', 'veryfast',
    '-tune', 'stillimage',
    '-crf', '23',
    '-pix_fmt', 'yuv420p',
    '-c:a', 'aac',
    '-b:a', '128k',
    '-shortest',
    '-movflags', '+faststart',
    'output.mp4',
  ]);

  // 4) Eredmény kiolvasása MEMFS-ből + takarítás
  const data = await ff.readFile('output.mp4');      // Uint8Array
  await ff.unmount(MOUNT);
  await ff.deleteDir(MOUNT);
  await ff.deleteFile('cover.jpg');
  await ff.deleteFile('output.mp4');

  // 5) Letölthető Blob URL
  return URL.createObjectURL(new Blob([data.buffer], { type: 'video/mp4' }));
}
```

### 1.5 Bekötés a felülethez (vázlat)

- Két `.dropzone`: egy hangra (`accept="audio/*"`), egy képre (`accept="image/*"`). Opcionálisan „kész háttér-gradiens” gomb, ami egy `<canvas>`-ra rajzolt 1080×1920 gradienst alakít `Blob`-bá, és azt használja kép helyett.
- `.btn-flame` „MP4 készítése” → `encodeToMp4(...)`, közben `.progress__fill` szélessége = `progress*100%`, és a `.log` mutatja az ffmpeg sorokat.
- Kész állapot: `<video controls src=blobUrl>` az előnézetben + `.btn` „Letöltés” (`<a download="audio-short.mp4">`).

---

## 2. Eszköz — „QR Studio” (brandelt QR-kód)

**Cél:** esztétikus, logós QR offline marketinghez. Letöltés **tűéles PNG**-ként.
**Megközelítés:** egy apró mátrix-könyvtár adja a fekete/fehér rácsot, a **rajzolást mi végezzük Canvasen** — így lesz a sarok-lekerekítés egy *folytonos csúszka* (négyzet → pötty), nem előre gyártott stílus.

```html
<script src="https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.js"></script>
<!-- globál: window.qrcode(typeNumber, errorCorrectionLevel) -->
```

### 2.1 Mátrix előállítása (magas hibajavítással a logó miatt)

```javascript
function buildMatrix(text) {
  // 0 = automatikus méret; 'H' = legmagasabb hibajavítás (~30%).
  // A 'H' KELL, mert a középre tett logó modulokat takar ki — a 'H' nélkül a kód olvashatatlanná válhat.
  const qr = qrcode(0, 'H');
  qr.addData(text);
  qr.make();
  return qr; // qr.getModuleCount(), qr.isDark(row, col)
}
```

### 2.2 Canvas-renderelő — lekerekítés + színátmenet + logó

```javascript
// opts = {
//   size,           // cél oldalhossz px-ben (NAGY legyen, pl. 1024–2048, a tűélességért)
//   margin,         // csendes zóna modulokban (ajánlott 4)
//   radius,         // 0 (éles négyzet) … 0.5 (teljes kör/pötty)  ← EZ a csúszka
//   bg,             // háttérszín
//   gradFrom, gradTo, // átlós színátmenet a sötét modulokra
//   logo,           // HTMLImageElement vagy null
//   logoScale       // a logó mérete a teljes oldalhoz képest (pl. 0.22)
// }
function renderQR(canvas, qr, opts) {
  const count  = qr.getModuleCount();
  const margin = opts.margin ?? 4;
  const total  = count + margin * 2;

  // EGÉSZ modul-méret → nincs elmosódott él (ez adja a "tűélességet")
  const px  = Math.max(1, Math.floor(opts.size / total));
  const dim = px * total;
  canvas.width = dim;
  canvas.height = dim;

  const ctx = canvas.getContext('2d');

  // háttér
  ctx.fillStyle = opts.bg;
  ctx.fillRect(0, 0, dim, dim);

  // előtér: átlós színátmenet (egyszer beállítjuk, minden modulra ez érvényes)
  const grad = ctx.createLinearGradient(0, 0, dim, dim);
  grad.addColorStop(0, opts.gradFrom);
  grad.addColorStop(1, opts.gradTo);
  ctx.fillStyle = grad;

  const r = Math.max(0, Math.min(0.5, opts.radius)) * px; // sugár px-ben

  // sötét modulok kirajzolása lekerekített négyzetként
  for (let row = 0; row < count; row++) {
    for (let col = 0; col < count; col++) {
      if (!qr.isDark(row, col)) continue;
      const x = (col + margin) * px;
      const y = (row + margin) * px;
      roundRectPath(ctx, x, y, px, px, r);
      ctx.fill();
    }
  }

  // logó középre, "kivágott" háttér-folttal (hogy legyen körülötte levegő)
  if (opts.logo) {
    const lw  = dim * (opts.logoScale ?? 0.22);
    const lx  = (dim - lw) / 2;
    const ly  = (dim - lw) / 2;
    const pad = px * 1.2;

    // 1) háttérszínű alátét → a logó körül "kioltjuk" a modulokat (olvashatóság)
    ctx.fillStyle = opts.bg;
    roundRectPath(ctx, lx - pad, ly - pad, lw + pad * 2, lw + pad * 2, r + pad * 0.4);
    ctx.fill();

    // 2) logó kirajzolása lekerekített maszkkal
    ctx.save();
    roundRectPath(ctx, lx, ly, lw, lw, Math.min(lw / 2, r * 2));
    ctx.clip();
    ctx.drawImage(opts.logo, lx, ly, lw, lw);
    ctx.restore();
  }
}

// Lekerekített téglalap útvonal — saját implementáció (nem a natív ctx.roundRect-re
// hagyatkozunk, hogy régebbi böngészőkben is biztosan menjen).
function roundRectPath(ctx, x, y, w, h, r) {
  r = Math.min(r, w / 2, h / 2);
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y,     x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x,     y + h, r);
  ctx.arcTo(x,     y + h, x,     y,     r);
  ctx.arcTo(x,     y,     x + w, y,     r);
  ctx.closePath();
}
```

### 2.3 PNG-export

```javascript
function downloadCanvasPNG(canvas, filename = 'smartcreator-qr.png') {
  canvas.toBlob((blob) => {
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = filename;
    a.click();
    URL.revokeObjectURL(url);
  }, 'image/png');                    // PNG = veszteségmentes → éles élek megmaradnak
}
```

### 2.4 Bekötés a felülethez (vázlat)

- `.input` az URL-nek (`oninput` → újrarajzol, így élőben látszik).
- Csúszka (`<input type="range" min="0" max="0.5" step="0.01">`) → `opts.radius`. **Ez a fő narancs vezérlő.**
- Paletták: pár `.swatch` gomb, mindegyik egy `{bg, gradFrom, gradTo}` hármast állít. (Esztétikus, kész párosítások — a kezdő felhasználónak nem kell színt kevernie.)
- Logó-feltöltés (`.dropzone`, `accept="image/*"`) → `new Image()` + `URL.createObjectURL` → `opts.logo`, majd újrarajzol.
- A preview-canvas CSS-ben kicsinyítve jelenik meg (`max-width:100%`), de belül nagy felbontáson renderel → letöltéskor tűéles.
- **Opcionális továbbfejlesztés:** „összefolyó” (blob) stílushoz szomszéd-érzékeny rajzolás (a szomszédos sötét modulok közti sarkokat nem kerekítjük). Az alap, modulonként független lekerekítés viszont pontosan a csúszka-élményt adja.

---

## 3. Eszköz — „InstaSharp” (méretezés + EXIF-törlés)

**Cél:** platform-méretre vág/átméretez ÉS törli a rejtett EXIF-et (GPS, kamera, időpont).
**Mag:** natív **Canvas API**.

### 3.1 ⚡ A kulcsfelismerés az EXIF-törléshez

A Canvasre rajzolt, majd `toBlob`-bal újrakódolt kép **soha nem hordoz EXIF-et** — az újrakódolás egyszerűen nem másolja át a metaadatot. Vagyis az **EXIF-törlés „ingyen” jár**, ha Canvasen át megyünk. Egyetlen dolgot kell tudatosan kezelni: az **orientációt**. Sok telefon EXIF-orientációval tárolja a képet; ha azt figyelmen kívül hagyjuk, a kimenet elfordulhat. Ezt a `createImageBitmap(..., { imageOrientation: 'from-image' })` oldja meg helyesen.

```javascript
async function loadImageStripped(file) {
  // A createImageBitmap a HELYES EXIF-orientációval rajzol,
  // és a kapott bitmap maga már metaadat-mentes.
  return await createImageBitmap(file, { imageOrientation: 'from-image' });
}
```

### 3.2 Platform-előbeállítások + „cover” méretezés

```javascript
const PRESETS = {
  'ig-portrait': { w: 1080, h: 1350, label: 'Instagram Portré (4:5)' },
  'ig-square':   { w: 1080, h: 1080, label: 'Instagram Négyzet (1:1)' },
  'ig-story':    { w: 1080, h: 1920, label: 'Story / Reels (9:16)' },
  'tiktok-pfp':  { w:  200, h:  200, label: 'TikTok profilkép' },
  'yt-thumb':    { w: 1280, h:  720, label: 'YouTube borító (16:9)' },
};

// "cover": kitölti a célkeretet, a felesleget KÖZÉPRE igazítva levágja.
function resizeCover(bitmap, targetW, targetH) {
  const canvas = document.createElement('canvas');
  canvas.width  = targetW;
  canvas.height = targetH;

  const ctx = canvas.getContext('2d');
  ctx.imageSmoothingEnabled = true;
  ctx.imageSmoothingQuality = 'high';

  const scale = Math.max(targetW / bitmap.width, targetH / bitmap.height);
  const dw = bitmap.width  * scale;
  const dh = bitmap.height * scale;
  const dx = (targetW - dw) / 2;     // középre igazított vágás
  const dy = (targetH - dh) / 2;

  ctx.drawImage(bitmap, dx, dy, dw, dh);
  return canvas;                     // friss canvas → garantáltan EXIF-mentes
}
```

### 3.3 Export (a tömörítés csúszkája)

```javascript
function exportImage(canvas, type = 'image/jpeg', quality = 0.85) {
  // FONTOS: a kimenet SOSEM tartalmaz EXIF-et → GPS/kamera/időpont eltűnik.
  // quality csak JPEG/WebP esetén él (0..1); PNG-nél nincs hatása.
  return new Promise((resolve) => canvas.toBlob((b) => resolve(b), type, quality));
}

async function processAndDownload(file, presetKey, { type = 'image/jpeg', quality = 0.85 } = {}) {
  const bmp = await loadImageStripped(file);
  const { w, h } = PRESETS[presetKey];
  const canvas = resizeCover(bmp, w, h);
  bmp.close?.();                                  // memória felszabadítása

  const blob = await exportImage(canvas, type, quality);
  const url  = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const ext = type === 'image/png' ? 'png' : 'jpg';
  a.href = url; a.download = `instasharp-${presetKey}.${ext}`;
  a.click();
  URL.revokeObjectURL(url);
}
```

### 3.4 Bekötés a felülethez (vázlat)

- `.dropzone` (`accept="image/*"`) → fájl, majd élő előnézet a kiválasztott preseten.
- `.select` a presetre (`PRESETS` kulcsai), `.select` a formátumra (JPG/PNG), csúszka a JPG minőségre (0.5–0.95). A minőség-csúszka mellett mutasd a várható kimeneti fájlméretet (`blob.size`) — kézzelfogható visszajelzés a kezdőnek.
- Egy kis „EXIF törölve ✓ — GPS, kamera, időpont eltávolítva” állapotsor a feldolgozás után (a bizalom miatt; ez a tool fő értéke).
- **Opcionális:** nagyon nagy → nagyon kicsi átméretezésnél (pl. 6000px → 200px TikTok pfp) több lépcsős kicsinyítés (50%-onként) élesebb eredményt ad, mint egyetlen `drawImage`.

---

## Összefoglaló buktató-lista (amire a kódolásnál figyelni kell)

| # | Eszköz | Buktató | Megoldás |
|---|--------|---------|----------|
| 1 | Audio | Multi-thread mag GitHub Pages-en nem tölthető | Csak single-thread (`@ffmpeg/core`), nincs COOP/COEP igény |
| 2 | Audio | Belső Web Worker cross-origin blokk | `toBlobURL`, vagy éles üzemre self-host `/vendor`-ba |
| 3 | Audio | `yuv420p` páros pixel-méretet követel | `-vf scale=trunc(iw/2)*2:trunc(ih/2)*2` |
| 4 | Audio | WORKERFS csak olvasásra jó | Kimenet MEMFS-be, csak a hang megy WORKERFS-re |
| 5 | Audio | v0.12 API ≠ régi `createFFmpeg` | `new FFmpeg()`, `exec()`, `writeFile/readFile` |
| 6 | QR | Logó kitakarja a modulokat | `'H'` hibajavítás + háttér-folt a logó körül |
| 7 | QR | Elmosódott él | Egész modul-méret (`Math.floor`), PNG-export |
| 8 | Image | Kimenet elfordul | `createImageBitmap(..., {imageOrientation:'from-image'})` |
| 9 | Image | EXIF „kézi” törlése bonyolult | Nem kell: a Canvas-újrakódolás eleve nem viszi át |

---

*Készen állok a következő lépésre: bármelyik (vagy mindhárom) aloldal teljes, működő `index.html`-jét meg tudom írni a fenti függvényekkel összedrótozva, a `shared.css` osztályaira építve.*
