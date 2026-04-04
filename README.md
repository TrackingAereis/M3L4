# Discord Project Manager Bot

## Deskripsi
Bot Discord untuk mengelola proyek pribadi. Data proyek, status, dan keterampilan disimpan menggunakan SQLite.

## Fitur
- Menambahkan proyek baru
- Melihat semua proyek
- Mengubah data proyek
- Menghapus proyek
- Menambahkan keterampilan ke proyek
- Menyimpan status proyek

## Perintah

### `!start`
Memulai interaksi dengan bot dan menampilkan panduan.

### `!info`
Menampilkan semua perintah yang tersedia.

### `!new_project`
Menambahkan proyek baru:
- Nama proyek
- Link proyek
- Status proyek

### `!projects`
Menampilkan semua proyek milik pengguna.

### `!skills`
Menambahkan keterampilan ke proyek yang dipilih.

### `!update_projects`
Mengubah data proyek:
- Nama proyek
- Deskripsi
- Link
- Status

### `!delete`
Menghapus proyek yang dipilih.

## Struktur Database

### Tabel
- **projects**
  - project_id (PK)
  - user_id
  - project_name
  - description
  - url
  - status_id (FK)

- **skills**
  - skill_id (PK)
  - skill_name

- **project_skills**
  - project_id (FK)
  - skill_id (FK)

- **status**
  - status_id (PK)
  - status_name

## Data Default

**Skills**
- Python
- SQL
- API
- Discord

**Status**
- Pembuatan Prototipe
- Dalam Pengembangan
- Selesai, siap digunakan
- Diperbarui
- Selesai, tapi tidak sedang dilanjutkan

## Cara Setup

1. Install dependency:
```bash
pip install discord.py
```

2. Buat file `config.py`:
```python
DATABASE = "database.db"
token = "TOKEN_DISCORD_KAMU"
```

3. Inisialisasi database:
```bash
python logic.py
```

4. Jalankan bot:
```bash
python bot.py
```

## Catatan
- Menggunakan `sqlite3` sebagai database lokal
- Proyek disimpan berdasarkan `user_id`
- Validasi input terbatas pada data yang tersedia
