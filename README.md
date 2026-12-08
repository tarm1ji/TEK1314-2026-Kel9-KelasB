# TEK1314 — Keamanan Siber | Kelompok 9 Kelas B

**Proyek:** Smart Soil Monitoring System untuk Tanaman Kopi (replika lab)

**Incident report:** [PDF](Docs/final/incident_report.pdf)

---

## Anggota & Peran

| Peran | Nama |
|---|---|
| Lead | Wahyu Pratomo |
| Blue Team | Hilman Rabbani Dwinarno |
| Blue Team | Zenko Erwin Ardiansyah |
| Red Team (Attacker) | Ahdi Khalida Fathir |

---

## 1. Ringkasan

Lab ini mereplika backend IoT pemantauan tanah kopi: ESP32 mengirim telemetri ke Flask API `:5000`, data disimpan di PostgreSQL `:5432`, dan dashboard membaca database. Pengujian memakai tiga node VirtualBox pada jaringan internal `intnet`:

| Node | Peran | IP |
|---|---|---|
| Kali Linux | Attacker | `192.168.9.10` |
| Ubuntu Server | Target + database | `192.168.9.70` |
| Security Onion | Monitoring | `192.168.9.90` |

Tiga skenario diuji dengan **Purple Team Loop**: serang → deteksi → analisis → respons → verifikasi. Demo live dijalankan pada kondisi **hardened**; bukti baseline ditampilkan sebagai **bukti historis** berlabel, tanpa mengaktifkan `app_baseline.py`.

---

## 2. Hasil Tiga Skenario

| Skenario | Serangan | Deteksi | Hasil |
|---|---|---|---|
| **1. Reconnaissance** | `nmap -sV -p 22,5000,5432 192.168.9.70` | Squert: `ET SCAN Suspicious inbound to PostgreSQL port 5432`; Zeek `conn.log`/`ssh.log` | `22 open`, `5000 open`, `5432 filtered`; recon terdeteksi |
| **2. SSH Brute-Force** | `hydra -l kel9 -P pw.txt ssh://192.168.9.70` | `auth.log` preauth; Zeek `ssh.log`; bukti historis fail2ban ban | Hydra gagal: *does not support password authentication*; tidak ada ban baru pada target hardened |
| **3. Telemetry Spoofing** | `curl POST /api/telemetry` (tanpa token / nilai mustahil / data sah) | `soil_security.log`; Zeek `conn.log` port 5000 | `401` tanpa token, `422` nilai mustahil, `201` data sah |

**Bukti utama:**
- Squert event `ET SCAN ... port 5432` (1 event, 23:46:48 UTC).
- Zeek `ssh.log`: `"client":"SSH-2.0-Nmap-SSH2-Hostkey"` dari `192.168.9.10`.
- Zeek `conn.log`: koneksi ke `192.168.9.70:22`, `:5000`, `:5432`.
- `soil_security.log`: `UNAUTHORIZED_ACCESS` (401), `ANOMALY_INPUT` (422), `TELEMETRY_OK` (201).

---

## 3. Catatan Penting

1. **Fail2ban tidak mem-ban pada target hardened.**  
   `PasswordAuthentication no` membuat Hydra berhenti sebelum mencoba password. Tidak ada `Failed password`, jadi fail2ban menunjukkan `Currently failed: 0`, `Total failed: 0`, `Currently banned: 0`. Ini normal. Kontrol utama adalah key-only SSH; fail2ban hanya lapisan sekunder. Bukti ban historis dari baseline ditampilkan sebagai bukti historis.

2. **`app_baseline.py` tidak diaktifkan pada demo final.**  
   Bukti data poisoning `id=59` dan Hydra `kel9:123` adalah bukti historis berlabel. Demo live memakai `app.py` hardened.

3. **Port 5000 harus hidup sebelum rekam.**  
   Jika `app.py` belum jalan, nmap menunjukkan `5000 closed`. Jalankan:
   ```bash
   cd ~/soil-backend
   setsid ./venv/bin/python app.py > /tmp/app.log 2>&1 < /dev/null &
   ss -ltnp | grep 5000
   ```

4. **API key 401 palsu.**  
   Saat menguji dengan curl, set key di terminal yang sama:
   ```bash
   API_KEY=$(tr -d '\r\n' < /home/kali/api_key.txt)
   ```
   Atau jalankan `/home/kali/send_telemetry.sh`. Header kosong menghasilkan 401 sebelum validasi data — ini artifact pengujian, bukan kerentanan.

5. **Timezone WIB vs UTC.**  
   Kali/target memakai WIB (UTC+7); SO/Squert menampilkan UTC. `07:00 WIB = 00:00 UTC`. Saat memfilter Squert, pastikan time range mencakup tanggal scan (UTC); gunakan **Last 24 hours** jika scan melewati tengah malam.

6. **`http.log` tidak tersedia.**  
   Zeek tidak mem-parse port 5000 sebagai HTTP pada image ini. Monitoring API memakai `conn.log` (port 5000) + `soil_security.log` target.

7. **Squert dan Zeek.**  
   Squert dipakai untuk alert Snort/OSSEC; Zeek untuk koneksi mentah dan client string. Keduanya saling melengkapi.

---

## 5. Struktur Repository

```
Docs/
├── final/
│   ├── incident_report.pdf
├── redteam/
│   ├── attack_plan.md
│   └── evidence/
├── blueteam/
│   ├── hardening_checklist.md
│   └── evidence/
├── Design/
│   ├── Topology.png
│   └── ip_plan.md
└── phase-1-baseline/
    ├── baseline-report.md
    └── assets/
```

---

## 6. Cara Menjalankan Demo

### Target

```bash
cd ~/soil-backend
ss -ltnp | grep 5000
pgrep -af app.py
```

Jika `5000` closed:

```bash
pkill -f '[a]pp_baseline' 2>/dev/null
pkill -f '[a]pp.py' 2>/dev/null
setsid ./venv/bin/python app.py > /tmp/app.log 2>&1 < /dev/null &
sleep 2
ss -ltnp | grep 5000
```

### Kali

```bash
nmap -sV -p 22,5000,5432 192.168.9.70

hydra -l kel9 -P /home/kali/pw.txt ssh://192.168.9.70 -t 4 -V

bash /home/kali/send_telemetry.sh
```

### Security Onion

```bash
sudo grep 192.168.9.70 /nsm/bro/logs/current/conn.log | tail -n 20 | cut -c1-200
sudo grep 192.168.9.70 /nsm/bro/logs/current/ssh.log | tail -n 20 | cut -c1-260
```

Squert: `https://localhost/squert/` — filter `192.168.9.70`, time range **Last 24 hours**, Refresh.

---

## 7. Logbook Ringkas

| Minggu | Fokus | Status |
|---|---|---|
| 1–2 | Pembentukan tim, kontrak PBL, pembagian peran | Selesai |
| 3 | Instalasi VM Kali, Ubuntu target, Security Onion | Selesai |
| 4 | Topologi, IP plan `192.168.9.0/26` | Selesai |
| 5–6 | Baseline traffic, firewall awal, monitoring | Selesai |
| 7–8 | UTS praktikum, evaluasi target | Selesai |
| 9 | Deklarasi tech stack, attack plan, 9 kontrol A/B/C | Selesai |
| 10–11 | Eksekusi Purple Team Loop, bukti red/blue team | Selesai |
| 12 | Analisis forensik & timeline insiden | Selesai |
| 13 | Remediasi dan rekomendasi IoT | Selesai |
| 14–15 | Video final, incident report, presentasi | Selesai |

---

## 8. Keterbatasan

1. Tidak ada pcap per skenario; verifikasi payload bergantung pada log aplikasi, `auth.log`, dan Zeek.
2. `http.log` tidak tersedia; monitoring API memakai `conn.log` + `soil_security.log`.
3. Status Snort/Zeek bergantung snapshot; verifikasi dengan `nsm_sensor_ps-status` dan `broctl status`.
4. Squert bukan alat debugging HTTP aplikasi; status `401/422/201` dibuktikan dari log target.
5. Timezone tampilan berbeda (WIB vs UTC); instant tetap sama.
6. Fail2ban tidak mem-ban pada target hardened karena tidak ada `Failed password`; ini konsekuensi key-only, bukan kegagalan kontrol.

---

## 9. Referensi

- NIST SP 800-61r2 — Computer Security Incident Handling Guide.
- OWASP API Security Top 10 — API authentication & input validation.
- Security Onion documentation — Squert, Zeek.
