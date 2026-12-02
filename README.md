# Fenrir X6873

Patch set **Fenrir 6/6** untuk `lk` Infinix GT 30 Pro (`X6873`, MT6897 / Dimensity 8350 Ultimate).

Repo ini hanya melakukan patch Fenrir pada image `lk` stock. Untuk patch Fastboot (Power + Volume Down), gunakan output repo ini sebagai input [Tachikoma](https://github.com/RapliVx/Tachikoma).

## Isi

- `config/x6873.json` — 6/6 patch:
  - `sec_get_vfy_policy`
  - `bypass_security_control`
  - `spoof_lock_state`
  - `force_green_state_a` / `force_green_state_b`
  - `spoof_sboot_state`
  - `dont_relock_seccfg`
- `scripts/fenrir_patch.py` — menjalankan Fenrir, lalu memangkas trailing zero ke ukuran partisi.
- `.github/workflows/patch-fenrir.yml` — build via GitHub Actions.

## GitHub Actions

Buka **Actions** -> **Patch Fenrir for X6873** -> **Run workflow**:

| Input | Nilai |
| --- | --- |
| `lk_url` | URL raw stock `lk`, contoh `https://raw.githubusercontent.com/AidansQwert/Lk/main/lk_b.img` |
| `partition_size` | `8388608` |
| `output_name` | `lk-fenrir.img` |

Slot `lk_a`: `https://raw.githubusercontent.com/AidansQwert/Lk/main/lk_a.img`

Setelah selesai, download artifact `lk-fenrir-<run_id>`. Hasilnya sudah 8.388.608 byte dan siap dipakai Tachikoma atau di-flash ke slot yang sesuai.

Workflow juga otomatis mengubah URL `github.com/.../blob/...` menjadi raw, dan menolak file yang bukan image `lk`.

## Lokal (Termux/Linux)

```bash
git clone https://github.com/AidansQwert/Fenrir-X6873.git
cd Fenrir-X6873
git clone --depth 1 https://github.com/RapliVx/fenrir.git fenrir
python3 -m pip install "git+https://github.com/R0rt1z2/liblk" pyasn1

python3 scripts/fenrir_patch.py lk_b.img lk_b_fenrir.img config/x6873.json 8388608
```

Lalu patch Fastboot dengan Tachikoma:

```bash
python3 patch_lk_fastboot.py x6873 lk_b_fenrir.img -o lk_b_fastboot.img
```

## Catatan

- Input harus `lk` **stock** (belum pernah di-Fenrir). Kalau sudah Fenrir, langsung pakai Tachikoma.
- Output tetap `8388608` byte; hanya trailing zero dari `CertBypass.OVERRIDE` yang dibuang.
- Jangan cross-flash `lk_a` dan `lk_b`; keduanya berbeda.
- Selalu backup partisi `lk` sebelum flash.
