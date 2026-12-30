# Pemantau Suara MQTT (Broker Privat)

Proyek Praktikum 6 (MQTT) yang diamankan dengan broker Mosquitto privat
berautentikasi username/password. Tugas Mandiri Mata Kuliah Pilihan 1 (IoT).

- Nama: Tessa Damayanti
- NIM: 3312501024

## Komponen
- ESP32 + sensor suara KY-037 + LED Matrix MAX7219
- Broker Mosquitto privat di laptop (port 1883 untuk ESP32, 9001 WebSocket untuk web)
- Halaman web `pemantau.html`

## Cara menjalankan
1. Pasang Mosquitto, salin `broker/mosquitto.conf` ke satu folder kerja.
2. Buat user: `mosquitto_passwd -c passwd user1`
3. Jalankan broker: `mosquitto -c mosquitto.conf -v`
4. Salin `include/secrets.example.h` menjadi `include/secrets.h`, lalu isi WiFi, IP laptop, user, dan password.
5. Salin `config.example.js` menjadi `config.js`, lalu isi IP laptop, user, dan password.
6. Build dan upload ke ESP32 (PlatformIO), lalu buka `pemantau.html`.

## Keamanan
- `allow_anonymous false`: koneksi tanpa login ditolak.
- Kredensial disimpan di `secrets.h` dan `config.js` (tidak masuk GitHub).
- Bukti: akses tanpa kredensial ditolak (`Connection Refused: not authorised`), dengan kredensial berhasil.

## Video demo
https://drive.google.com/file/d/1K9X24fMKfI9hqgMnkwFiM2Afm8sSnG9O/view?usp=sharing