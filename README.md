# Task Manager Application 📋

Aplikasi manajemen tugas berbasis Java (Maven) untuk mengelola tugas **Personal** dan **Work**, lengkap dengan autentikasi pengguna dan penyimpanan data. Repository ini disiapkan untuk menerapkan pipeline **CI/CD** dari tahap *integration* hingga *deployment*.

---

## 📝 Deskripsi Singkat Proyek

Task Manager adalah aplikasi konsol (CLI) yang memungkinkan pengguna untuk registrasi/login, lalu menambah, mengubah, menghapus, dan menampilkan daftar tugas. Setiap tugas dikategorikan sebagai *Personal* atau *Work*, dan data disimpan secara persisten ke dalam berkas `.dat` menggunakan serialisasi objek Java.

### Arsitektur Pipeline CI/CD

Pipeline dirancang mengikuti alur standar dari kode hingga rilis:

```
  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌────────────┐
  │  Commit  │ → │  Build   │ → │   Test   │ → │ Package  │ → │   Deploy   │
  │  / Push  │   │ (compile)│   │ (JUnit + │   │  (JAR)   │   │ (release / │
  │          │   │          │   │  JaCoCo) │   │          │   │  artifact) │
  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └────────────┘
   Source Stage   Integration ───────────────► Delivery ─────► Deployment
```

- **Source / Integration**: setiap push atau pull request memicu pipeline. Kode dikompilasi (`mvn compile`) dan diuji (`mvn test`) secara otomatis.
- **Build & Test**: unit test JUnit 5 dijalankan oleh Surefire; laporan cakupan kode dibuat oleh JaCoCo sebagai *quality gate*.
- **Package**: artefak berupa JAR executable dihasilkan melalui `mvn package` (`target/tasklist.jar`).
- **Deploy**: artefak JAR dipublikasikan / dirilis (mis. sebagai GitHub Release atau ke environment target).

> Catatan: definisi pipeline (mis. file workflow di `.github/workflows/`) **belum diisi** dan disediakan sebagai placeholder untuk diimplementasikan sendiri.

---

## 👥 Tabel Pembagian Tugas Anggota Kelompok

| Nama Anggota | NIM | Komponen / Tanggung Jawab |
|---|---|---|
| _(isi nama)_ | _(isi NIM)_ | Source Stage — manajemen repository, branching, dan trigger pipeline |
| _(isi nama)_ | _(isi NIM)_ | Build Stage — konfigurasi Maven & kompilasi |
| _(isi nama)_ | _(isi NIM)_ | Test Stage — unit testing (JUnit) & laporan cakupan (JaCoCo) |
| _(isi nama)_ | _(isi NIM)_ | Package & Artifact — pembuatan JAR & manajemen artefak |
| _(isi nama)_ | _(isi NIM)_ | Deployment Stage — rilis / deploy artefak ke environment target |

---

## 🛠️ Daftar Tools & Teknologi per Tahap Pipeline

| Tahap Pipeline | Tools / Teknologi |
|---|---|
| Bahasa & Runtime | Java 21 |
| Build & Dependency Management | Apache Maven, `maven-compiler-plugin` |
| Version Control & Source | Git, GitHub |
| Testing (Integration) | JUnit 5 (Jupiter), `maven-surefire-plugin` |
| Code Coverage | JaCoCo (`jacoco-maven-plugin`) |
| Packaging / Artifact | `maven-jar-plugin` (executable JAR) |
| CI/CD Orchestration | _(isi: mis. GitHub Actions / GitLab CI / Jenkins)_ |
| Deployment Target | _(isi: mis. GitHub Releases / server / container)_ |

---

## 🌟 Fitur Aplikasi

- **User Authentication**: registrasi dan login pengguna agar tugas tetap privat.
- **Task Management**:
  - Menambah tugas baru (nama, deskripsi, tenggat waktu).
  - Mengubah tugas yang sudah ada.
  - Menghapus tugas.
  - Menampilkan semua tugas beserta sisa waktu hingga tenggat.
- **Task Categories**: tugas dikategorikan sebagai **Personal** dan **Work**.
- **Persistence**: tugas disimpan ke berkas `.dat` agar tidak hilang saat aplikasi ditutup.
- **Account Management**: ubah password dan hapus akun.

---

## 🏁 Panduan Menjalankan Proyek Secara Lokal

### Prasyarat

- **Java 21** atau lebih tinggi — [unduh JDK](https://www.oracle.com/java/technologies/downloads/).
- **Apache Maven** — [unduh Maven](https://maven.apache.org/download.cgi).

### Langkah-langkah

1. Clone repository:

   ```bash
   git clone <url-repository-anda>
   cd TaskList-Maven
   ```

2. Kompilasi dan jalankan unit test:

   ```bash
   mvn clean test
   ```

   Laporan cakupan kode JaCoCo akan tersedia di `target/site/jacoco/index.html`.

3. Build menjadi JAR executable:

   ```bash
   mvn clean package
   ```

4. Jalankan aplikasi — langsung via Maven:

   ```bash
   mvn exec:java
   ```

   atau melalui JAR hasil build:

   ```bash
   java -jar target/tasklist.jar
   ```

---

## 📚 Contoh Penggunaan

**Tambah Tugas**

```plaintext
Nama Tugas: Belajar Java
Deskripsi: Belajar tentang Polymorphism
Tenggat Waktu (dd-MM-yyyy): 12-12-2025
Jenis Tugas (Personal/Work): Personal
```

**Tampilkan Tugas**

```plaintext
Tugas 1
Nama Tugas      : Belajar Java
Deskripsi       : Belajar tentang Polymorphism
Tenggat Waktu   : 12-12-2025
Jenis Tugas     : Personal
Sisa Waktu      : 30 hari lagi.
```

---

## ⚠️ Error Handling

- **Format Tanggal Tidak Valid**: input selain `dd-MM-yyyy` akan ditolak.
- **Jenis Tugas Tidak Valid**: hanya `Personal` atau `Work` yang diterima.

---

## 📄 License

Proyek ini dilisensikan di bawah **MIT License**. Lihat berkas [LICENSE](LICENSE) untuk detail.
