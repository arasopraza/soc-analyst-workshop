# SOC Analyst Workshop — First Shift

Materi workshop hands-on: investigasi satu insiden keamanan nyata dari log, lalu ubah jadi **incident report** yang bisa masuk portfolio.

Skenario fiktif: web server Toko Batik Lestari (`web01`) dibobol lewat brute-force SSH → cron backdoor → data exfiltration. Semua data fiktif; semua IP memakai range dokumentasi (RFC 5737), jadi aman dipublish.

## Isi

| File | Untuk apa |
| --- | --- |
| `lab/SOC-Console-Toko-Batik-Lestari.html` | Lab utama — mini-SIEM offline. Buka di browser. |
| `cheat-sheet.html` / `cheat-sheet.pdf` | Contekan 1 halaman: cara pakai tool + alur investigasi (tanpa jawaban). |
| `incident-report-template.md` | Template incident report buat kamu isi (7-day challenge). |

## Cara jalanin lab

1. Download `lab/SOC-Console-Toko-Batik-Lestari.html`.
2. Buka di browser (Chrome/Firefox) — **offline aman**, nggak butuh internet.
3. Jawab 8 pertanyaan + bonus. Tiap jawaban dicek otomatis di dalam lab.
4. Buka `cheat-sheet` kalau nyangkut.

Tool pendukung (gratis, jalan di browser):
- [CyberChef](https://gchq.github.io/CyberChef/) — decode base64.
- [VirusTotal](https://www.virustotal.com/) — cek reputasi file dari SHA-256 hash.

## 7-Day Challenge

Selesaikan investigasi, lalu tulis incident report pakai `incident-report-template.md` dan **publish** (GitHub atau blog) dalam 7 hari. Report itu jadi karya portfolio security pertama kamu — yang dicari recruiter, bukan cuma sertifikat.

Report ditulis untuk **dua pembaca**: ringkasan non-teknis buat manajer, dan detail teknis (IOC, timeline) buat tim.

---
Workshop **GCC x EKRAF** — Google Career Certificates.
