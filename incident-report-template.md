# Incident Report — [Judul Insiden, mis. "SSH Brute-Force & Data Exfiltration di web01"]

**Analyst:** [nama kamu]
**Tanggal investigasi:** [tanggal]
**Sistem terdampak:** [hostname, mis. web01]
**Status:** [ Investigated / Contained / Resolved ]

---

## 1. Executive Summary
> 2–3 kalimat untuk manajer non-teknis. Apa yang terjadi, dampaknya, status sekarang. Tanpa jargon.

_[tulis di sini]_

## 2. Timeline
> Urutkan dari log, pakai jam yang kamu temukan di lab.

| Waktu | Kejadian | Bukti (log source) |
| --- | --- | --- |
| __:__:__ | Port scan dari IP penyerang | ufw / auth.log |
| __:__:__ | Brute-force SSH dimulai | auth.log |
| __:__:__ | Login berhasil sebagai `[akun]` | auth.log |
| __:__:__ | Backdoor (cron) dipasang | cron log |
| __:__:__ | Data dikirim keluar (exfiltration) | netflow |

## 3. How It Happened (Cyber Kill Chain)
> Jelaskan tiap tahap pakai bahasa sendiri.

- **Recon:** _[apa yang penyerang scan]_
- **Delivery (brute force):** _[jumlah percobaan gagal: __]_
- **Exploitation:** password lemah `[password]` tertebak → login sebagai `[akun]`
- **Installation / C2:** cron beacon tiap `[__]` menit ke IP `[__]`
- **Actions (exfiltration):** ~`[__]` MB data keluar

## 4. Evidence / Indicators of Compromise (IOC)

| Tipe | Nilai |
| --- | --- |
| IP penyerang | `[__]` |
| IP tujuan exfiltration | `[__]` |
| File mencurigakan | `[path]` |
| SHA-256 hash file | `[__]` |
| Hasil cek VirusTotal | `[__]` |

## 5. Impact
> Apa yang terdampak/hilang. Kuantifikasi kalau bisa.

_[tulis di sini]_

## 6. Remediation & Proof
> Apa yang dilakukan untuk menutup lubang, lalu bukti serangan yang sama gagal diulang.

- **Containment:** _[...]_
- **Eradication:** _[...]_
- **Recovery:** _[...]_
- **Proof:** setelah fix, brute-force diulang → hasil: _[__]_

## 7. Lessons Learned & Recommendations
> 2–3 poin: apa yang bikin serangan berhasil + apa yang harus diperbaiki.

- _[...]_
- _[...]_

---
*Investigasi dilakukan di lingkungan lab dengan data fiktif (Toko Batik Lestari). Semua IP memakai range dokumentasi (RFC 5737).*
