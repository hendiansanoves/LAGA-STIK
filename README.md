# Laga Stik (Offline & GitHub Pages Ready)

Game pertarungan *arcade* berbasis deteksi gerakan tubuh menggunakan kamera.

## Cara Upload ke GitHub & Aktifkan GitHub Pages
1. Ekstrak seluruh isi file ZIP ini.
2. Upload semua file dan folder (`index.html`, `README.md`, `models/`, `mediapipe/`) ke repositori GitHub Anda.
3. Buka **Settings > Pages** di repositori GitHub Anda, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
4. Game siap dimainkan secara online maupun offline!

## Cara Menjalankan Secara Offline di Komputer Lokal
Karena browser memblokir *ES Modules* apabila dibuka lewat klik ganda (`file:///`), jalankan lewat server lokal:
* Menggunakan **VS Code**: Klik kanan pada `index.html` lalu pilih **Open with Live Server**.
* Menggunakan **Python**: Buka terminal di folder ini dan ketik `python -m http.server 8080`, lalu buka `http://localhost:8080`.
