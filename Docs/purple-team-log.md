# Log Purple Team Loop (Final)

**Kelompok:** Kelompok 9 — Kelas B  
**Proyek:** Smart Soil Monitoring System untuk Tanaman Kopi  

---

## Ringkasan

| Skenario | Serangan | Deteksi | Hasil |
|---|---|---|---|
| 1. Reconnaissance | nmap port 22/5000/5432 | Squert + Zeek | 22 open, 5000 open, 5432 filtered |
| 2. SSH Brute-Force | Hydra | auth.log + fail2ban + Zeek | Hydra |
| 3. Telemetry Spoofing | curl POST | soil_security.log + Zeek | 401 tanpa token, 422 nilai abnormal, 201 data sah |

---

## Skenario 1 — Reconnaissance

| Tahap | Aktivitas | Bukti |
|---|---|---|
| 1. Serang | `nmap -sV -p 22,5000,5432 192.168.9.70` dari Kali | ![nmap](final/figures/purple/s1_recon_nmap.png) |
| 2. Deteksi | Security Onion: Squert alert + Zeek `conn.log`/`ssh.log` | ![Squert](final/figures/purple/s1_squert_dashboard.png) · ![conn.log](final/figures/purple/s1_zeek_conn.png) · ![ssh.log](final/figures/purple/s1_zeek_ssh.png) |
| 3. Analisis | `5432 filtered` karena UFW + PostgreSQL localhost; `5000 open` karena `app.py` jalan; alert tetap muncul walau paket di-drop | — |
| 4. Respons | UFW hanya 22/5000; PostgreSQL `listen_addresses=localhost` | — |
| 5. Verifikasi | Scan ulang: `5432 filtered`, layanan sah tetap hidup | — |

**Catatan:** event Squert baru muncul setelah time range mencakup tanggal scan (UTC). Pada video, dashboard memakai filter `192.168.9.70`.

---

## Skenario 2 — SSH Credential Brute-Force

| Tahap | Aktivitas | Bukti |
|---|---|---|
| 1. Serang | `hydra -l kel9 -P pw.txt ssh://192.168.9.70 -t 4 -V` | ![Hydra](final/figures/purple/s2_hydra_error.png) |
| 2. Deteksi | `auth.log` mencatat `Connection closed ... [preauth]`; fail2ban status | ![Auth log](final/figures/purple/s2_authlog_fail2ban.png) |
| 3. Analisis | `PasswordAuthentication no` membuat Hydra berhenti sebelum mencoba password; tidak ada `Failed password`, sehingga fail2ban `Currently failed: 0`, `Total failed: 0`, `Currently banned: 0` | — |
| 4. Respons | Key-only SSH, `PermitRootLogin no`, fail2ban sebagai lapisan sekunder | — |
| 5. Verifikasi | Hydra gagal; SSH tanpa key ditolak `Permission denied (publickey)` | — |


---

## Skenario 3 — Telemetry Spoofing

| Tahap | Aktivitas | Bukti |
|---|---|---|
| 1. Serang | `curl POST /api/telemetry` tanpa token, dengan token + nilai abnormal, dan data sah | ![401](final/figures/purple/s3_api_401.png) · ![422](final/figures/purple/s3_api_422.png) · ![201](final/figures/purple/s3_api_201.png) |
| 2. Deteksi | `soil_security.log` mencatat `UNAUTHORIZED_ACCESS`, `ANOMALY_INPUT`, `TELEMETRY_OK`; Zeek `conn.log` port 5000 | ![Target log](final/figures/purple/s3_target_log.png) |
| 3. Analisis | Server memeriksa API key lebih dulu; tanpa token → 401, nilai abnormal → 422, data sah → 201. Data poisoning `id=59` adalah bukti historis baseline. | — |
| 4. Respons | API key dari `.env`, validasi rentang, logging aplikasi, user DB least privilege | — |
| 5. Verifikasi | 401/422/201 sesuai; hanya data sah yang masuk database | — |

**Catatan pengujian:** sempat muncul 401 saat data sah karena variabel shell `API_KEY` kosong (`X-API-Key:` kosong). Setelah key dibaca dari file (`$(cat /home/kali/api_key.txt)`), verifikasi menghasilkan 201. Ini artifact pengujian, bukan kerentanan server.

---

## Status Akhir

| Aspek | Status |
|---|---|
| Reconnaissance | Terdeteksi (Squert + Zeek) |
| SSH brute-force | Gagal total; key-only |
| Telemetry spoofing | Ditolak 401/422 |
| Data sah | Diterima 201 |
| Fail2ban | Aktif sebagai lapisan sekunder; tidak ada ban baru pada hardened |
| Monitoring | Squert + Zeek |
