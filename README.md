# Fenrir X6873

Patch set **Fenrir 6/6** for `lk` Infinix GT 30 Pro (`X6873`, MT6897 / Dimensity 8350 Ultimate).

This repo only patches Fenrir on the stock `lk` image. To patch Fastboot (Power + Volume Down), use this repo's output as input [Tachikoma](https://github.com/RapliVx/Tachikoma).

## Contents

- `config/x6873.json` — 6/6 patches:
  - `sec_get_vfy_policy`
  - `bypass_security_control`
  - `spoof_lock_state`
  - `force_green_state_a` / `force_green_state_b`
  - `spoof_sboot_state`
  - `dont_relock_seccfg`
- `scripts/fenrir_patch.py` — runs Fenrir, then trims trailing zeros to partition size.
- `.github/workflows/patch-fenrir.yml` — build via GitHub Actions.

## GitHub Actions

Open **Actions** -> **Patch Fenrir for X6873** -> **Run workflow**:

| Input | Value |
| --- | --- |
| `lk_url` | raw stock `lk` URL, example `https://raw.githubusercontent.com/AidansQwert/Lk/main/lk_b.img` |
| `partition_size` | `8388608` |
| `output_name` | `lk-fenrir.img` |

Slot `lk_a`: `https://raw.githubusercontent.com/AidansQwert/Lk/main/lk_a.img`

Once done, download artifact `lk-fenrir-<run_id>`. The result is already 8,388,608 bytes and ready to use with Tachikoma or flash to the appropriate slot.

The workflow also automatically converts `github.com/.../blob/...` URLs to raw, and rejects files that are not `lk` images.

## Local (Termux/Linux)

```bash
git clone https://github.com/AidansQwert/Fenrir-X6873.git
cd Fenrir-X6873
git clone --depth 1 https://github.com/RapliVx/fenrir.git fenrir
python3 -m pip install "git+https://github.com/R0rt1z2/liblk" pyasn1

python3 scripts/fenrir_patch.py lk_b.img lk_b_fenrir.img config/x6873.json 8388608
```

Then patch Fastboot with Tachikoma:

```bash
python3 patch_lk_fastboot.py x6873 lk_b_fenrir.img -o lk_b_fastboot.img
```

## Notes

- Input must be **stock** `lk` (never Fenrir'ed). If already Fenrir'ed, just use Tachikoma directly.
- Output remains `8388608` bytes; only trailing zeros from `CertBypass.OVERRIDE` are discarded.
- Do not cross-flash `lk_a` and `lk_b`; they are different.
- Always backup the `lk` partition before flashing.
