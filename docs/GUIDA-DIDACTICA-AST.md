# Guía didáctica: autoinstalador pa C50

Proyeutu `sc_autoinst_C50_C20` cola mesma estructura que `sc_autoinst_*_C20`.

## Objetivu

Reinstalar el software de C50 (192.168.1.23) de forma reproducible, ensin
depender del escritoriu y comprobando discu y disponibilidad enantes d'instalar.

## Estructura

- `autoinstall_c50.sh`: orquestador principal.
- `app-catalog.json`: 224 aplicaciones mapeades a `apt`/Flatpak.
- `inventory-linux.json`: inventariu del equipu.
- `tools/`: rexeneración y validación del inventariu.
- `scripts/`, `.github/workflows/`, `.gitlab-ci.yml`: espeyu bidireccional.

## Práctica

```bash
python3 tools/verify_catalog.py app-catalog.json
./autoinstall_c50.sh --list
./autoinstall_c50.sh --dry-run --report prueba
./autoinstall_c50.sh --yes --report instalacion
```

`--dry-run` ye seguru. Pa más detalle, mira la [guía completa](../GUIA_DIDACTICA_AST.md).
