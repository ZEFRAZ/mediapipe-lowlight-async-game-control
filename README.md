# Adaptive Low-Light & Asynchronous Multithreaded MediaPipe Hands Pipeline

Repositori kode sumber, konfigurasi eksperimen, dan protokol reproducibility untuk
penelitian praktikum Metodologi Penelitian (25TI3102) — D4 Teknik Informatika,
JTK Politeknik Negeri Bandung (2026).

Tim Peneliti:
- Fauzan Juniar Mulyana (241524011)
- Rangga Muhamad Fajar (241524026)

## Struktur Direktori
- /src : Implementasi pipeline Baseline (single-thread) dan Usulan (3-thread Lock-Free Ring Buffer + Luminance-Gated YCrCb-CLAHE & Gamma).
- /configs : Parameter terkunci (experiment_config.yaml, random_seed = 42, pemisahan subjek kalibrasi vs uji).
- /scripts : Skrip simulasi beban game (workload_runner.py) dan uji statistik pra-registrasi (run_statistical_tests.py).
- /docs : Protokol akuisisi video terkontrol, lembar Informed Consent, dan dokumen audit metodologi.

## Instalasi Lingkungan (Windows 64-bit, Python 3.10.11)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

## Catatan Privasi & Lisensi
Dataset video mentah partisipan tidak diunggah ke repositori publik demi perlindungan
privasi (retensi lokal terenkripsi maksimal 1 bulan pasca-nilai). Model MediaPipe Hands
mengacu pada lisensi Apache 2.0 dan subset validasi eksternal HaGRID mengacu pada
lisensi CC BY 4.0.
