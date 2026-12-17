# Proyek EAS Sistem Pengolahan Sinyal (PINN & Pengolahan Sinyal)

Repositori ini merangkum seluruh hasil pengolahan sinyal, Physics-Informed Neural Networks (PINN), dan analisis drift untuk tiga dataset UCI: **UCI 322**, **UCI 308**, dan **UCI 270**, beserta aplikasi dashboard desktop Python (`pywebview`).

## Instalasi dan akses hasil

Buka folder repositori di VS Code. Jalankan `python -m pip install -r requirements.txt` (Python 64-bit 3.11/3.12 disarankan). Dataset mentah tidak diikutsertakan; petunjuk sumber dan lokasi file ada di [data/README.md](data/README.md). Jalankan `python dashboard/dashboard_app.py` untuk membuka dashboard dengan keluaran yang sudah tersedia. Untuk melihat hasil UCI 322 tanpa memasang Python, buka `EAS_UCI322_VSCode/EAS_UCI322/Hasil_acuan/BUKA_HASIL.html`.

### Berkas hasil utama

- [part1_metrics.json (gabungan)](hasil_olahan/uci322/json/part1_metrics.json)
- [part2_metrics.json](hasil_olahan/uci322/json/part2_metrics.json)
- [part3_results.json](hasil_olahan/uci322/json/part3_results.json)
- [part4_results.json](hasil_olahan/uci308/json/part4_results.json)
- [bonus_uci270_results.json](hasil_olahan/uci270/json/bonus_uci270_results.json)
- Grafik PNG dan tabel CSV dikelompokkan per dataset di `hasil_olahan/`. Dashboard memakai struktur ini; salinan hasil acuan pada masing-masing kit sengaja dipertahankan untuk menjalankan program tanpa mengganggu alur semula. Hasil rerun tidak otomatis menggantikan seluruh snapshot `hasil_olahan/`; periksa dan salin hasil baru dengan sengaja jika ingin memperbarui dashboard.

## Struktur Folder Final

```text
SPS_EAS\
├── data\
│   ├── uci_270\                    # unduh batch1.dat .. batch10.dat
│   ├── uci_308\                    # unduh rawdata.csv.gz, features.csv
│   └── README.md                  # sumber dan petunjuk unduh dataset (UCI 322 memiliki folder sendiri)
├── EAS_UCI322_VSCode\EAS_UCI322\   # Kode sumber & Hasil_acuan UCI 322 (Bagian 1.1–1.5, P1, P2)
├── eas_uci308_kit\eas_uci308_kit\  # Kode sumber UCI 308 (Bagian 1.6 & Bagian 4 / P3)
├── eas_uci270_kit\eas_uci270_kit\  # Kode sumber UCI 270 (Bagian Bonus Drift)
├── hasil_olahan\
│   ├── uci322\
│   │   ├── json\                   # part1_metrics.json (gabungan + kunci uci308_part1_6), part2_metrics.json, part3_results.json, dll.
│   │   ├── grafik\                 # Figur PNG Bagian 1.2–1.5, P1, dan P2
│   │   └── tabel_csv\              # Tabel CSV Bagian 1.1–1.5, P1, dan P2
│   ├── uci308\
│   │   ├── json\                   # part1_6_metrics.json, part4_results.json
│   │   ├── grafik\                 # fig_part1_6_uci308_spectrum.png, fig_part4_fit_u.png, fig_part4_freq_validation.png
│   │   └── tabel_csv\              # tau_antar_sampel.csv
│   └── uci270\
│       ├── json\                   # bonus_uci270_results.json
│       └── grafik\                 # fig_bonus1_tau_ema.png, fig_bonus2_powerlaw_drift.png, fig_bonus3_rmse_per_batch.png
├── dashboard\
│   ├── dashboard_app.py            # Launcher jendela desktop native (pywebview)
│   └── ui\index.html               # UI modern tema cerah & pastel (sidebar kiri, 5 halaman)
├── .vscode\launch.json             # Konfigurasi F5 untuk VS Code
├── SPS_EAS.pyproj                  # Berkas proyek Python untuk Visual Studio
├── SPS_EAS.sln                     # Berkas solusi Visual Studio
└── README.md
```

## Cara Membuka Proyek & Menjalankan Dashboard di Visual Studio

1. **Visual Studio (2022/2019 dengan beban kerja Python Development):**
   - Buka `SPS_EAS.sln` (atau `SPS_EAS.pyproj`).
   - `dashboard\dashboard_app.py` sudah ditetapkan sebagai *Startup File*.
   - Tekan **F5** (atau klik **Start**) untuk langsung membuka jendela aplikasi desktop dashboard (tanpa membuka Microsoft Edge atau browser web).
2. **VS Code:**
   - Buka folder proyek dan tekan **F5** (memakai konfigurasi `Dashboard EAS SPS (Desktop GUI)` di `.vscode\launch.json`).
3. **Terminal / PowerShell:**
   ```powershell
   python dashboard/dashboard_app.py
   ```

## Satu Perintah per Bagian

Jalankan perintah berikut dari root proyek di PowerShell:

- **Bagian 1.1–1.5 (UCI 322 — Prapemrosesan Sinyal):**
  ```powershell
  python EAS_UCI322_VSCode/EAS_UCI322/analisis.py --part 1 --ulang
  ```
- **Bagian 1.6 (UCI 308 — DFT, Butterworth LP/HP, 13 Siklus):**
  ```powershell
  $env:EAS_DATA="./data/uci_308"; python eas_uci308_kit/eas_uci308_kit/part1_6_uci308.py
  ```
- **Bagian 2 / P1 (UCI 322 — Identifikasi Parameter Fisika):**
  ```powershell
  python EAS_UCI322_VSCode/EAS_UCI322/analisis.py --part 2
  ```
- **Bagian 3 / P2 (UCI 322 — Estimator Konsentrasi Berpandu Fisika):**
  ```powershell
  python EAS_UCI322_VSCode/EAS_UCI322/analisis.py --part 3
  ```
- **Bagian 4 / P3 (UCI 308 — PINN `autograd` & Stabilitas $\tau_i$):**
  ```powershell
  $env:EAS_DATA="./data/uci_308"; python eas_uci308_kit/eas_uci308_kit/part4_pinn_uci308.py
  ```
- **Bagian Bonus (UCI 270 — Analisis Drift 36 Bulan):**
  ```powershell
  $env:EAS_DATA="./data/uci_270"; python eas_uci270_kit/eas_uci270_kit/bonus_uci270.py
  ```
- **Membuka Dashboard Desktop:**
  ```powershell
  python dashboard/dashboard_app.py
  ```
