# PBMobile jadi app desktop pakai Pake (tanpa Electron)

Situs: https://pbmobile.ch/ — Point Blank versi browser (proyek fan-made,
bukan resmi Zepetto). Pake (https://github.com/tw93/Pake) membungkusnya
jadi aplikasi desktop native Rust + Tauri: memakai WebView bawaan OS
(WebView2 di Windows), bukan Chromium bawaan seperti Electron, jadi
installernya cuma beberapa MB.

## Cara 1 — Build .exe lewat GitHub Actions (tanpa install apa pun di PC)

1. Buat repo GitHub baru (boleh private).
2. Unggah folder ini apa adanya. File workflow harus tetap di
   `.github/workflows/build-pbmobile.yml`.
3. Buka tab **Actions** → **Build PBMobile (Pake, Windows)** → **Run workflow**.
4. Tunggu ±10–20 menit, unduh artifact **PBMobile-windows** di bawah
   halaman run. Isinya installer `.exe`/`.msi` buat Windows.

## Cara 2 — Build langsung di Windows (T480)

Butuh: Node.js, Rust (rustup, toolchain MSVC), dan Visual Studio Build
Tools (workload "Desktop development with C++"). WebView2 biasanya sudah
ada di Windows 10/11.

```powershell
npm install -g pake-cli
pake https://pbmobile.ch/ --name PBMobile --width 1280 --height 800 --maximize --wasm
```

Hasil installer muncul di folder tempat perintah dijalankan.

Catatan:
- `--wasm` diaktifkan karena game browser biasanya butuh WebAssembly.
- `--maximize` membuka jendela langsung penuh; di dalam game tetap bisa
  fullscreen dari tombol gamenya.
- Login akun game dilakukan di dalam aplikasinya seperti di browser;
  cookie tersimpan di profil WebView aplikasi ini, terpisah dari browser.
- Binary Linux hasil build di VM tidak jalan di Windows — buat T480
  pakai Cara 1 atau Cara 2.
