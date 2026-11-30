# Guía didáctica: autoinstalador para C50

Proyecto `sc_autoinst_C50_C20` con la misma estructura que `sc_autoinst_*_C20`.

## Objetivo

Reinstalar el software de C50 (192.168.1.23) de forma reproducible, sin
depender del escritorio y verificando disco y disponibilidad antes de instalar.

## Estructura

- `autoinstall_c50.sh`: orquestador principal.
- `app-catalog.json`: 224 aplicaciones mapeadas a `apt`/Flatpak.
- `inventory-linux.json`: inventario del equipo.
- `tools/inventory_linux.sh` y `tools/verify_catalog.py`: regeneración y validación.
- `scripts/`, `.github/workflows/` y `.gitlab-ci.yml`: espejo bidireccional.

## Práctica

```bash
python3 tools/verify_catalog.py app-catalog.json
./autoinstall_c50.sh --list
./autoinstall_c50.sh --dry-run --report prueba
./autoinstall_c50.sh --yes --report instalacion
```

El modo `--dry-run` es seguro: no instala nada. Los informes `.json`, `.log` y
`.tsv` permiten revisar qué se habría instalado o qué falló.

Para más detalle, consulta la [guía completa](../GUIA_DIDACTICA.md).
