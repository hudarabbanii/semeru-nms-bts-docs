# Semeru — NMS BTS Documentation

Dokumentasi pengguna NMS BTS, dibangun dengan [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

## Menjalankan di lokal

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

Buka http://127.0.0.1:8000.

## Mengedit

- Halaman ada di `docs/`, satu file Markdown per menu.
- Gambar ada di `docs/assets/img/`.
- Urutan menu di sidebar diatur di bagian `nav:` pada `mkdocs.yml`.
- Setiap push ke branch `main` otomatis membangun ulang dan menerbitkan situs lewat GitHub Actions.
