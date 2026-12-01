# Bug Bounty Skills — Standard

Kumpulan 39 skill untuk berburu bug bounty. Varian menengah: semua isi varian lite, ditambah recon & OSINT, penulisan laporan, metodologi dan perkakas pendukung, serta 15 skill hunt untuk kelas bug paling umum.

Repo ini bagian dari 3 varian skill bounty milik zfamsz: **lite** (8 skill), **standard** (39 skill), dan **pro** (99 skill).

## Daftar skill

### Inti (8, sama seperti varian lite)

- `bounty_submission_dispatch`
- `bug-bounty`
- `bug-bounty-api`
- `bug-bounty-vrp`
- `bug-bounty-web`
- `bug-bounty-workflow`
- `triage-validation`
- `verify_before_asserting`

### Recon & OSINT (6)

- `cti-domain-research`
- `offensive-osint`
- `osint-methodology`
- `passive-recon`
- `recon-scope-triage`
- `web2-recon`

### Penulisan laporan (3)

- `bugcrowd-reporting`
- `redteam-report-template`
- `report-writing`

### Metodologi & perkakas (7)

- `agentic-bug-hunter`
- `awesome-bug-bounty`
- `bb-local-toolkit`
- `bb-methodology`
- `evidence-hygiene`
- `nucleifuzzer`
- `skill_vetting`

### Hunt inti (15 kelas bug paling umum)

- `hunt-auth-bypass`
- `hunt-csrf`
- `hunt-file-upload`
- `hunt-graphql`
- `hunt-idor`
- `hunt-jwt-crypto`
- `hunt-lfi`
- `hunt-oauth`
- `hunt-open-redirect`
- `hunt-race-condition`
- `hunt-rce`
- `hunt-sqli`
- `hunt-ssrf`
- `hunt-ssti`
- `hunt-xss`

### Semua folder skill (39)

- `agentic-bug-hunter`
- `awesome-bug-bounty`
- `bb-local-toolkit`
- `bb-methodology`
- `bounty_submission_dispatch`
- `bug-bounty`
- `bug-bounty-api`
- `bug-bounty-vrp`
- `bug-bounty-web`
- `bug-bounty-workflow`
- `bugcrowd-reporting`
- `cti-domain-research`
- `evidence-hygiene`
- `hunt-auth-bypass`
- `hunt-csrf`
- `hunt-file-upload`
- `hunt-graphql`
- `hunt-idor`
- `hunt-jwt-crypto`
- `hunt-lfi`
- `hunt-oauth`
- `hunt-open-redirect`
- `hunt-race-condition`
- `hunt-rce`
- `hunt-sqli`
- `hunt-ssrf`
- `hunt-ssti`
- `hunt-xss`
- `nucleifuzzer`
- `offensive-osint`
- `osint-methodology`
- `passive-recon`
- `recon-scope-triage`
- `redteam-report-template`
- `report-writing`
- `skill_vetting`
- `triage-validation`
- `verify_before_asserting`
- `web2-recon`

Catatan: 1 file aset font biner (`offensive-osint/scripts/assets/archivo-black.woff2`) tidak disertakan karena format snapshot GitHub hanya menerima file teks UTF-8. Fungsi skill tidak terpengaruh — file itu hanya font tampilan dashboard lokal.

## Cara pakai

1. Salin folder skill yang dibutuhkan ke folder skill agen yang kamu pakai (misalnya `~/.claude/skills/`).
2. Panggil skill dengan namanya, misalnya `/web2-recon` untuk recon atau `/hunt-ssrf` untuk berburu SSRF.
3. Ikuti alur di dalam skill: pahami scope program, cari kandidat, uji dengan PoC, lalu laporkan.

## Aturan famsz

- Tanya dulu sebelum submit, kirim, atau belanja apa pun.
- Laporan bounty butuh persetujuan famsz, kecuali temuan segar/unik yang sudah pre-approved.
- Jangan sentuh target di luar scope program. Jangan bayar deposit/stake tanpa perintah.
- Verifikasi klaim dari dua sumber independen sebelum melapor.
