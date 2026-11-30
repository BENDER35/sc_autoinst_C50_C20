# Guide: C50 autoinstaller

Project `sc_autoinst_C50_C20` with the same structure as `sc_autoinst_*_C20`.

## Goal

Reinstall C50's software (192.168.1.23) reproducibly, desktop-independent,
checking disk and availability before installing.

## Structure

- `autoinstall_c50.sh`: main orchestrator.
- `app-catalog.json`: 224 apps mapped to `apt`/Flatpak.
- `inventory-linux.json`: host inventory.
- `tools/`: inventory regeneration and catalog validation.
- `scripts/`, `.github/workflows/`, `.gitlab-ci.yml`: bidirectional mirror.

## Practice

```bash
python3 tools/verify_catalog.py app-catalog.json
./autoinstall_c50.sh --list
./autoinstall_c50.sh --dry-run --report test
./autoinstall_c50.sh --yes --report install
```

`--dry-run` is safe. See the [full guide](../GUIA_DIDACTICA_EN.md).
