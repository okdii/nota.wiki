# Panduan Menambah Certificate ke Trusted CA (Linux & Windows)

### Overview
Panduan ini menyediakan langkah-langkah untuk menambah SSL certificate ke dalam trusted certificate store pada sistem operasi Linux (Debian/Ubuntu, RHEL/CentOS) dan Windows. Ini berguna untuk mengatasi isu SSL validation error untuk internal/private CAs atau self-signed certificates.

---

## Keperluan Awal

- **Fail Certificate**: Anda memerlukan fail certificate dalam format yang betul.
  - **Linux**: Gunakan format **PEM** (`.crt`, `.pem`).
  - **Windows**: Boleh menggunakan format **PEM** (`.crt`) atau **DER** (`.cer`).
- **Akses Administrator**: Semua arahan memerlukan akses `sudo` (Linux) atau `Administrator` (Windows).

### Contoh Fail Certificate
Dalam panduan ini, kita akan menggunakan `sectigo-intermediate.pem` sebagai contoh certificate yang akan ditambah.

---

## Linux

### 1. Debian / Ubuntu / Mint

Sistem berasaskan Debian menggunakan `update-ca-certificates` untuk menguruskan trust store.

**Langkah 1: Salin Fail Certificate**
Salin fail certificate anda (format `.crt`) ke direktori `/usr/local/share/ca-certificates/`. Fail `.pem` perlu dinamakan semula kepada `.crt`.

```bash
# Jika format fail adalah .pem, rename ke .crt
sudo cp sectigo-intermediate.pem /usr/local/share/ca-certificates/sectigo-intermediate.crt
```

**Langkah 2: Kemaskini Trust Store**
Jalankan arahan `update-ca-certificates`.

```bash
sudo update-ca-certificates
```

**Output:**
Anda akan melihat output yang menunjukkan 1 certificate baru telah ditambah.
```
Updating certificates in /etc/ssl/certs...
1 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
```

### 2. RHEL / CentOS / Fedora

Sistem berasaskan RHEL menggunakan `update-ca-trust`.

**Langkah 1: Salin Fail Certificate**
Salin fail certificate anda ke direktori `/etc/pki/ca-trust/source/anchors/`.

```bash
sudo cp sectigo-intermediate.pem /etc/pki/ca-trust/source/anchors/
```

**Langkah 2: Kemaskini Trust Store**
Jalankan arahan `update-ca-trust`.

```bash
sudo update-ca-trust extract
```

Sistem akan secara automatik mengemaskini trust bundle.

---

## Windows

Anda boleh menggunakan Command Line (`certutil`) atau GUI (`mmc`).

### 1. Menggunakan Command Prompt (certutil)

**Langkah 1: Buka Command Prompt sebagai Administrator**
- Cari `cmd`
- Klik kanan dan pilih **"Run as administrator"**

**Langkah 2: Tambah Certificate ke Root Store**
Gunakan arahan `certutil`. Anda boleh menambah ke store `ROOT` (Trusted Root) atau `CA` (Intermediate).

```powershell
# Tambah ke Trusted Root Certification Authorities store
certutil -addstore -f "ROOT" sectigo-intermediate.pem

# Tambah ke Intermediate Certification Authorities store
certutil -addstore -f "CA" sectigo-intermediate.pem
```

- `-f`: Force overwrite jika certificate sudah wujud.
- `"ROOT"`: Nama store untuk Trusted Root CAs.
- `"CA"`: Nama store untuk Intermediate CAs.

**Output:**
```
ROOT "Trusted Root Certification Authorities"
Certificate "your-certificate-name" added to store.
CertUtil: -addstore command completed successfully.
```

### 2. Menggunakan GUI (Microsoft Management Console)

**Langkah 1: Buka MMC**
- Tekan `Win + R`
- Taip `mmc` dan tekan Enter.

**Langkah 2: Tambah Certificate Snap-in**
- Dalam MMC, klik `File` -> `Add/Remove Snap-in...`
- Pilih `Certificates` dari senarai, dan klik `Add >`.
- Pilih **`Computer account`** dan klik `Next`.
- Pilih **`Local computer`** dan klik `Finish`.
- Klik `OK` untuk menutup tetingkap Snap-ins.

**Langkah 3: Import Certificate**
- Dalam tetingkap MMC, kembangkan `Certificates (Local Computer)`.
- Kembangkan store yang dikehendaki:
  - Untuk Root CA: `Trusted Root Certification Authorities`
  - Untuk Intermediate CA: `Intermediate Certification Authorities`
- Klik kanan pada folder `Certificates` di bawah store tersebut.
- Pilih `All Tasks` -> `Import...`.

**Langkah 4: Ikut Certificate Import Wizard**
- Klik `Next`.
- Klik `Browse...` untuk memilih fail certificate anda. **PENTING**: Tukar jenis fail dari "X.509 Certificate (*.cer, *.crt)" kepada **"All Files (*.*)"** untuk melihat fail `.pem`.
- Pilih fail `sectigo-intermediate.pem` dan klik `Open`.
- Klik `Next`.
- Pastikan certificate diletakkan dalam store yang betul (`Trusted Root` atau `Intermediate`). Klik `Next`.
- Klik `Finish` untuk melengkapkan proses import.

---

## Amaran Keselamatan

- Hanya tambah certificate dari sumber yang anda percayai sepenuhnya.
- Menambah root certificate yang tidak dipercayai boleh mendedahkan sistem anda kepada risiko sekuriti yang serius, termasuk serangan Man-in-the-Middle (MITM).


