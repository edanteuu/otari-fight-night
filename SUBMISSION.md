# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Paste your `fight-card.md` here. Its "Requests served locally" row must show 100% for your team, the official
stock sha256 `13571dac3037`, and a clean answer-key check in the Integrity section. Run it on a second seed too if you can; judges like a delta that holds.

# Fight card: Otari Fight Night

**lookup-clean** beat the stock team by **+12.9 points**: net repair 72.9% vs 60.0% on 50 rows (58 messy, 85 problems), preset `medium`. Generated 2026-11-30T14:04:24+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Windows 10 (AMD64)
- CPU: AMD64 Family 25 Model 80 Stepping 0, AuthenticAMD
- RAM: 30 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 60.0% | **72.9%** (+12.9) |
| Problems fixed | 60 / 85 | 62 / 85 |
| Clean cells broken | 9 | 0 |
| Cells exactly right (reference) | 85.5% | 90.8% |
| Duplicates kept | 1 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 0 |
| Rows a model lost or garbled (kept as-is) | 12 | 4 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 28 | 51 |
| Request seconds (including failures) | 484.6 | 456.5 |
| Requests | 12 | 23 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 31.1 | 37.8 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 88.0%, vendor 47.4%, amount 100.0%, category 58.3%, note 50.0%

Repair rate per column, yours: date 84.0%, vendor 57.9%, amount 84.6%, category 62.5%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 23 |
| Errors | 0 | 0 |
| Prompt tokens | 17579 | 33389 |
| Completion tokens | 6815 | 6737 |
| Avg gateway latency (ms) | 40197 | 19831 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 12 | 58 | 235.8 | 4 | 0 |
| check | qwen2.5:3b | 11 | 55 | 220.7 | 0 | 0 |

## Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 20898 | 5272 | 60.2% | 51.7% | ollama: 12 |
| check | 12491 | 3465 | 39.8% | 48.4% | ollama: 11 |

Most request time: **clean** (51.7%). Most tokens: **clean** (60.2%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f9dd96db03c3`, git `47fb706`
- Model digests from Ollama: qwen2.5:3b `357c53fb659c`
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1771, yours 3541
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=777 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4c2c04d2de55`. Team file sha256 `e3b34c69cbb7`, stock `4114389c87b4`.

## 2. Team

Your `team.yml` and every prompt it uses are in the repo. The team sha256 on your card must match
them. In a few sentences: why did you split the job this way, and which stage made the difference?

`team.yml` (`lookup-clean`) and every prompt it uses are in this repo: `prompts/clean-v2.md` (clean stage) and `prompts/check.md` (verify stage, unchanged from the starter kit).

The team is two stages, one model. `clean` (map, batch 5) fixes the rows; `check` (verify, batch 5) re-reads the result and refuses anything that would make it worse. Both stages run the same small local model, `qwen2.5:3b` (1.93 GB), so the whole team fits a 16 GB machine with room to spare and every request is served locally.

The difference is the clean prompt. The stock team asks the model to guess vendor names and categories from the messy text; ours hands it the exact lookup tables instead — all 29 vendor names, the vendor-to-category map, the category synonyms, the seven date formats, and the fixed note values — all public knowledge from the generator. The model looks up instead of guessing. That is where the delta comes from: vendor repair 47.4% → 57.9% and category 58.3% → 62.5% on this card, and vendor was the biggest gain on every fight we ran (33.3% → 66.7% at 20 rows, 23.5% → 52.9% on seed 12345 at 50 rows).

The stage that made the difference is `clean` — but the stage that kept the win safe is `check`. The kit's own paired experiment showed removing the verifier drops net repair from 44.4% to 0.0%, and on this card the verifier is why we broke 0 clean cells while the stock team broke 9. Small batches (5 instead of 10) also helped: fewer rows lost or garbled (4 vs the stock team's 12).

Second seed, same config (ROWS=50, PRESET=medium, SEED=12345): lookup-clean 34.6% vs stock 27.2% (+7.4). At ROWS=20, SEED=330706: 66.7% vs 38.1% (+28.6). The delta holds across seeds.

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

[DRAF — baca ulang dan ubah dengan kata-kata sendiri sebelum dikirim:]

Hambatan terbesar saya ada di tahap setup, sebelum fight pertama bisa berjalan. Docker Desktop ternyata membutuhkan Windows 22H2, sementara PC saya masih di Windows 21H2, jadi instalasi tidak bisa langsung dilanjutkan dan saya harus memperbarui Windows terlebih dahulu. Setelah itu, fitur Virtual Machine Platform juga harus diaktifkan, dan WSL harus di-update, sebelum Docker bisa berjalan dengan benar. Ketiga hal ini berurutan — masing-masing baru ketahuan setelah yang sebelumnya selesai — sehingga waktu setup jauh lebih lama dari yang saya perkirakan.

Saat fight sudah berjalan, ada dua hal yang melambatkan proses. Pertama, mode seleksi PowerShell (QuickEdit): mengklik ke dalam jendela PowerShell ternyata menjeda output fight, sehingga fight terlihat seperti berhenti padahal sebenarnya hanya tertahan oleh mode seleksi. Kedua, Ollama berjalan di CPU di mesin saya, sehingga satu fight 50 baris memakan waktu sekitar 16 menit. Akibatnya, setiap percobaan — termasuk mengulang fight dengan seed berbeda — membutuhkan waktu tunggu yang panjang, dan jumlah iterasi yang bisa saya coba dalam satu sesi jadi terbatas.

**What did you look for in Otari (dashboard, logs, config) and not find?**

[ISI SENDIRI — jawab dengan pengalamanmu sendiri.]

**Would you put Otari in front of your own local models after this? Why or why not?**

[ISI SENDIRI — jawab dengan pengalamanmu sendiri.]

## 4. Video

Link to your screen recording, up to 3 minutes, with your voice: `make fight` running, your fight
card, and what you changed in `team.yml` and why.

[LINK VIDEO — isi setelah merekam.]
