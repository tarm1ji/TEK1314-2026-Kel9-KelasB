# Log Purple Team Loop (Fase 2 - Minggu 9 s.d. 11)

**Kelompok:** Kelompok 9 - Kelas B
**Proyek IoT:** Smart Soil Monitoring System untuk Tanaman Kopi
**Topologi Lab:** Attacker Kali (`192.168.9.10`) $\rightarrow$ Target Ubuntu (`192.168.9.70`) | Monitoring Security Onion (`192.168.9.90`)

Dokumen ini mencatat siklus tertutup 5 tahap (Serang -> Deteksi -> Analisis -> Respons/Mitigasi -> Verifikasi) antara Red Team dan Blue Team untuk setiap skenario pengujian Fase 2.

> **Status keseluruhan:** ketiga skenario telah dieksekusi dengan bukti lima tahap. Skenario 2 dijalankan pada kondisi baseline menggunakan snapshot `pre-hydra` sebagai titik pemulihan, lalu konfigurasi hardened dipulihkan dan diverifikasi.

---

## Skenario 1: Pemetaan Port & Layanan Database Backend (Reconnaissance)

| Tahap | Aktivitas Red Team (`192.168.9.10`) | Aktivitas Blue Team (`192.168.9.70` & `192.168.9.90`) | Status | Bukti Dokumentasi |
| :--- | :--- | :--- | :---: | :--- |
| **1. Serang (Baseline)** | Menjalankan `sudo nmap -sV -sC -O -p 22,80,5000,5432 192.168.9.70` saat firewall belum membatasi port database. | Mengamati keterbukaan port layanan sebelum _host firewall_ diaktifkan. | Selesai | ![Nmap Baseline](blueteam/evidence/b1_b2_nmap_before.png) |
| **2. Deteksi** | - | Memeriksa Squert dan Kibana untuk mencari alert `ET SCAN`. Hasil: **tidak ada alert Snort**; 68 event yang tercatat 100% berasal dari OSSEC (HIDS). | Selesai (hasil negatif) | ![Status Sensor](redteam/evidence/s1_t2_so_nids_status.png) · ![Squert](redteam/evidence/s1_t2_so_squert.png) |
| **3. Analisis** | Menjelaskan bahwa terbukanya port `5432` memungkinkan penyerang menyerang database PostgreSQL secara langsung tanpa melewati API. | Menganalisis _root cause_: PostgreSQL mendengarkan pada seluruh interface (`*`) dan `ufw` belum menerapkan kebijakan _whitelist_. | Selesai | _Lihat catatan analisis di bawah tabel_ |
| **4. Respons (Mitigasi)** | - | Mengubah `listen_addresses = 'localhost'` di `postgresql.conf` (Kontrol B1) dan mengaktifkan `ufw` hanya untuk port `22` & `5000` (Kontrol B2). | Selesai | ![UFW Hardened](blueteam/evidence/b2_ufw_after.png) |
| **5. Verifikasi** | Mengulangi scan `nmap` yang sama ke `192.168.9.70` setelah mitigasi diterapkan. | Mengonfirmasi port `5432` kini berstatus _filtered_ dari jaringan luar. | Selesai | ![Nmap Verify](blueteam/evidence/b1_b2_nmap_after.png) · ![Nmap Aktual](redteam/evidence/s1_t2_nmap.png) |

**Hasil Aktual (Red Team):**

```
PORT      STATE     SERVICE     VERSION
22/tcp    open      ssh         OpenSSH 10.2p1 Ubuntu 2ubuntu3.8
80/tcp    filtered  http
5000/tcp  closed    upnp
5432/tcp  filtered  postgresql
OS: Linux 5.0 - 5.14
```

**Catatan Analisis Root Cause (Skenario 1):**
Pada kondisi baseline, port `5432` terbuka ke jaringan eksternal karena parameter `listen_addresses` mengizinkan seluruh interface dan _host-based firewall_ (`ufw`) belum diaktifkan. Padahal dalam alur sistem Smart Soil Monitoring, komunikasi eksternal dari ESP32 hanya membutuhkan endpoint HTTP REST API (`Port 5000`), sementara komunikasi ke database PostgreSQL berlangsung secara internal di dalam server. Pengikatan layanan database ke `127.0.0.1` dikombinasikan dengan aturan _default deny incoming_ pada `ufw` menutup eksposur database dari jaringan luar.

**Catatan Deteksi:** status `filtered` (bukan `closed`) menandakan paket di-*drop* oleh firewall, bukan ketiadaan proses. Ini menjadi bukti langsung bahwa kontrol B1 dan B2 bekerja, sekaligus menjelaskan mengapa pemindaian tidak menghasilkan balasan dari sisi target.

---

## Skenario 2: Brute-Force Kredensial Administrasi SSH (Exploitation / Akses)

| Tahap | Aktivitas Red Team (`192.168.9.10`) | Aktivitas Blue Team (`192.168.9.70` & `192.168.9.90`) | Status | Bukti Dokumentasi |
| :--- | :--- | :--- | :---: | :--- |
| **1. Serang (Baseline)** | Menjalankan `hydra -l kel9 -P pw.txt ssh://192.168.9.70 -t 4 -V` pada kondisi `PasswordAuthentication yes` dan `fail2ban` dinonaktifkan. | Memantau log autentikasi dan dashboard Security Onion saat serangan berlangsung. | Selesai | ![Hydra Attack](redteam/evidence/s2_t1_hydra_attack.png) |
| **2. Deteksi** | - | Membaca `/var/log/auth.log`: tiga entri `Failed password` dari `192.168.9.10` pada 23:02:52. Setelah `fail2ban` diaktifkan kembali (23:05:53), ia membaca riwayat journal dan mencatat `Ban 192.168.9.10`. | Selesai | ![Auth Log](redteam/evidence/s2_t2_auth_log.png) · ![Fail2ban Ban](redteam/evidence/s2_t3_fail2ban_ban.png) |
| **3. Analisis** | Menjelaskan teknik _dictionary attack_ untuk menebak kredensial akun server cloud. | Menganalisis _root cause_: autentikasi berbasis password masih diizinkan dan belum ada pembatasan _rate-limit_ percobaan login. | Selesai | _Lihat catatan analisis di bawah tabel_ |
| **4. Respons (Mitigasi)** | - | Menonaktifkan login root & password di `sshd_config` (Kontrol A1 & A2) serta mengaktifkan jail `[sshd]` pada `fail2ban` (Kontrol A3). | Selesai | ![Fail2ban Active](blueteam/evidence/a3_fail2ban_after.png) |
| **5. Verifikasi** | Menguji percobaan akses SSH tanpa kunci privat. | Mengonfirmasi akses tanpa SSH Key ditolak (`Permission denied (publickey)`) dan `fail2ban` siap memblokir IP penyerang. | Selesai | ![SSH Denied](blueteam/evidence/a1_a2_ssh_denied.png) |

**Catatan Analisis Root Cause (Skenario 2):**
Konfigurasi awal OpenSSH yang mengizinkan `PasswordAuthentication yes` dan `PermitRootLogin yes` tanpa mekanisme _rate-limiting_ memungkinkan penyerang melakukan percobaan autentikasi masif secara otomatis. Dengan menonaktifkan autentikasi berbasis password, beralih sepenuhnya ke _SSH Key-Based Authentication_, serta menerapkan `fail2ban` (`maxretry = 3`), percobaan _brute-force_ ditolak pada lapisan protokol sekaligus memblokir IP sumber serangan secara otomatis.

> **Pernyataan kejujuran analitis:** pengujian Hydra dijalankan pada kondisi baseline, ketika kontrol A1-A3 **sengaja dinonaktifkan**. Snapshot `pre-hydra` dibuat sebagai titik pemulihan. Kredensial ditemukan dalam kurang dari 5 detik, membuktikan bahwa tanpa kontrol A2 ketahanan akun sepenuhnya bergantung pada kompleksitas kata sandi.

**Kronologi lengkap (dari `/var/log/fail2ban.log`):**

| Waktu | Kejadian | Status kontrol |
| :--- | :--- | :--- |
| 23:00:43 | `fail2ban` **dihentikan** (`Exiting Fail2ban`) | A1-A3 nonaktif |
| 23:02:46 | Hydra mulai menyerang `ssh://192.168.9.70:22` | A1-A3 nonaktif |
| 23:02:50 | `1 valid password found` — kredensial ditemukan | A1-A3 nonaktif |
| 23:02:52 | Tiga entri `Failed password for kel9 from 192.168.9.10` pada `auth.log` | A1-A3 nonaktif |
| 23:05:53 | `fail2ban` **diaktifkan kembali** (pemulihan hardened) | A1-A3 aktif |
| 23:05:53 | `[sshd] Found 192.168.9.10 - 2026-11-29 23:02:52` (3 entri riwayat) | A1-A3 aktif |
| 23:05:53 | `[sshd] Ban 192.168.9.10` | A1-A3 aktif |
| 23:10:11 | `[sshd] Unban 192.168.9.10` (dibuka manual agar lab bisa dipakai) | A1-A3 aktif |

> **Catatan penting — jangan salah tafsir.** `fail2ban` **tidak aktif selama serangan baseline berlangsung**. Pemblokiran yang terlihat pada `s2_t3_fail2ban_ban.png` terjadi pada kondisi **hardened**, saat `fail2ban` dinyalakan kembali dan membaca riwayat journal (`findtime = 600` detik) sehingga tiga kegagalan dari serangan baseline ikut terhitung. Artinya bukti ini menunjukkan bahwa `fail2ban` **mampu merekonstruksi dan memblokir** berdasarkan riwayat autentikasi, **bukan** bahwa `fail2ban` memblokir serangan secara langsung saat serangan terjadi.

---

## Skenario 3: Spoofing Data Telemetri Kopi & Injeksi Input API (Web / API / Protokol IoT)

| Tahap | Aktivitas Red Team (`192.168.9.10`) | Aktivitas Blue Team (`192.168.9.70` & `192.168.9.90`) | Status | Bukti Dokumentasi |
| :--- | :--- | :--- | :---: | :--- |
| **1. Serang (Baseline)** | Mengirimkan payload JSON palsu (tanpa token ESP32 & nilai pH `-50`) menggunakan `curl` ke `POST http://192.168.9.70:5000/api/telemetry` (`app_baseline.py`). | Mengamati masuknya data anomali ke tabel database tanpa penolakan pada kondisi awal. | Selesai | ![API Spoof Baseline](redteam/evidence/s3_t1_api_spoof_201.png) |
| **2. Deteksi** | - | Memeriksa log keamanan aplikasi dan dashboard Security Onion. Hasil: **tidak terdeteksi** pada baseline (tidak ada security log, NIDS tidak berjalan). | Selesai (hasil negatif) | ![Squert](redteam/evidence/s1_t2_so_squert.png) |
| **3. Analisis** | Menjelaskan bagaimana penyerang dapat merusak akurasi pemantauan tanah kopi (_data poisoning_) jika endpoint API terbuka tanpa autentikasi. | Menganalisis _root cause_: ketiadaan verifikasi header `X-API-Key`, ketiadaan validasi batas nilai sensor, dan belum aktifnya _application logging_. | Selesai | ![DB Poisoning](redteam/evidence/s3_t2_db_poisoning.png) |
| **4. Respons (Mitigasi)** | - | Mengaktifkan `app.py` yang memverifikasi `X-API-Key` dari `.env` (Kontrol C2), memvalidasi rentang kelembaban/pH/suhu, menggunakan user DB terbatas (Kontrol C1), dan mencatat pelanggaran ke `soil_security.log` (Kontrol C3). | Selesai | ![Env & App Config](blueteam/evidence/c2_env_after.png) |
| **5. Verifikasi** | Mengirimkan ulang payload spoofing tanpa token, lalu dengan token + nilai ekstrem, lalu payload sah. | Mengonfirmasi penolakan `401`/`422`, penerimaan `201` untuk data sah, dan pencatatan lengkap di `soil_security.log`. | Selesai | ![401](redteam/evidence/s3_t3_api_401.png) · ![422](redteam/evidence/s3_t3_api_422.png) · ![201](redteam/evidence/s3_t3_api_201_valid.png) |

**Hasil Aktual (Red Team):**

| Ulangan | Kondisi | Status HTTP | Kategori log |
| :--- | :--- | :---: | :--- |
| Baseline | Payload palsu tanpa token | **201 Created** | (tidak ada log) |
| A | Payload identik tanpa token | **401 Unauthorized** | `UNAUTHORIZED_ACCESS` |
| B | Token valid + nilai ekstrem | **422 Unprocessable Entity** | `ANOMALY_INPUT` |
| C | Token valid + nilai wajar | **201 Created** | `TELEMETRY_OK` |

**Bukti integritas data (kondisi baseline):**

```
 id |   device_id    | soil_moisture | soil_ph | temperature
----+----------------+---------------+---------+-------------
 59 | ESP32-PALSU-99 |        999.90 |  -50.00 |      500.00
 58 | ESP32-KOPI-01  |         45.00 |    6.30 |       26.50
```

**Catatan Analisis Root Cause (Skenario 3):**
Endpoint HTTP API pada versi awal mempercayai seluruh input dari klien tanpa memverifikasi identitas pengirim (perangkat ESP32) maupun kewajaran nilai fisis sensor tanah. Hal ini membuka celah _telemetry spoofing_ yang merusak integritas data agronomi kopi di database. Implementasi verifikasi token melalui header `X-API-Key` yang disimpan di `.env`, pembatasan rentang nilai (`moisture` 0-100%, `pH` 0-14, `temperature` -10 s.d. 60°C), penggunaan akun database _least-privilege_ (`soil_app_user`), serta pencatatan ke `soil_security.log` memastikan integritas data terlindungi dan insiden dapat diaudit.

**Pentingnya ulangan C:** penerimaan kembali data sah (`201`) membuktikan mitigasi bersifat **penyaringan**, bukan **pemadaman** layanan. Tanpa ulangan ini, tidak dapat dibedakan antara "serangan digagalkan" dan "layanan dimatikan".

---

## Ringkasan Hasil

| Skenario | Terdeteksi? | Serangan digagalkan? | Kategori insiden | Severity |
| :--- | :---: | :---: | :--- | :---: |
| 1. Reconnaissance | Tidak (Snort tidak terinstall) | Ya (5432 filtered) | Reconnaissance | Low |
| 2. SSH Brute-Force | Ya (auth.log + fail2ban ban) | Ya (publickey only) | Unauthorized Access Attempt | High |
| 3. Telemetry Spoofing | Tidak (baseline) / Ya (log) | Ya (401 & 422) | Data Integrity Violation | High |

Analisis lengkap klasifikasi insiden, dampak fungsional, dan dampak informasi tersedia pada [`Docs/forensics/incident-forensics.md`](forensics/incident-forensics.md).
