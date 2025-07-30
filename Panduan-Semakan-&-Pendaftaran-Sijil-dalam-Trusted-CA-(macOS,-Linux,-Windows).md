# Panduan Semakan & Pendaftaran Sijil dalam Trusted CA (macOS, Linux, Windows)

## Pengenalan
Dokumen ini menyediakan panduan langkah-demi-langkah untuk menyemak kewujudan sijil CA (Pihak Berkuasa Sijil) dalam *trust store* sistem operasi anda dan cara mendaftarkannya jika tiada.

Ini adalah langkah penting untuk menyelesaikan ralat SSL/TLS seperti `"unable to verify the first certificate"` atau `"certificate signed by unknown authority"`, terutamanya apabila berurusan dengan CA perantaraan (Intermediate CA) yang tidak dihantar oleh pelayan (server) atau CA dalaman (internal CA).

**Prinsip Asas:** Anda hanya perlu menambah sijil **Root CA** atau **Intermediate CA** ke dalam *trust store*. **JANGAN** tambah sijil pelayan/domain individu.

**Fail Contoh:** Dalam panduan ini, kita akan menggunakan sijil Intermediate CA dari Google (`google-intermediate-ca.pem`) yang diekstrak dari `okdii.com` sebagai contoh.

# Kaedah Mendapatkan Sijil CA Dari Nama Domain

Jika anda hanya dibekalkan dengan nama domain (contoh: `okdii.com`) dan perlu menyemak atau mendaftarkan sijil CA yang berkaitan, anda boleh mengekstrak sijil-sijil ini terus dari pelayan.

### Langkah 1: Sambung ke Pelayan dan Lihat Rantaian Sijil (Certificate Chain)

Gunakan `openssl` untuk berhubung dengan pelayan dan memaparkan semua sijil yang dihantarnya.

```bash
# Gantikan okdii.com dengan domain sasaran anda
openssl s_client -connect okdii.com:443 -servername okdii.com -showcerts </dev/null 2>/dev/null
```

Output arahan ini akan menunjukkan rantaian sijil, biasanya dalam urutan:
1.  **Sijil Pelayan/Domain** (s: `CN=okdii.com`)
2.  **Sijil Intermediate CA** (s: `CN=WE1`, i: `CN=GTS Root R1`)
3.  **Sijil Root CA** (s: `CN=GTS Root R1`, i: `CN=GlobalSign Root CA`) - *kadangkala tidak dihantar*

> `s:` = subject (subjek sijil)
> `i:` = issuer (pengeluar sijil)

### Langkah 2: Simpan Sijil yang Diperlukan

Anda perlu menyimpan sijil **Intermediate CA** dan/atau **Root CA** jika ia tiada dalam sistem anda. Anda boleh menyalin setiap blok sijil (termasuk `-----BEGIN CERTIFICATE-----` dan `-----END CERTIFICATE-----`) dari output terminal dan menyimpannya ke dalam fail berasingan.

#### Kaedah Automatik (Disyorkan)

```bash
# Gantikan okdii.com dengan domain sasaran anda
openssl s_client -connect okdii.com:443 -servername okdii.com -showcerts </dev/null 2>/dev/null | \
sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > okdii_fullchain.pem
```

Arahan ini akan menghasilkan fail `okdii_fullchain.pem` yang mengandungi semua sijil dalam rantaian.

##### Memisahkan Sijil Individu

Untuk memisahkan sijil-sijil individu dari fail `okdii_fullchain.pem`, anda boleh menggunakan kaedah berikut:

```bash
# Ekstrak sijil pelayan (sijil pertama)
openssl x509 -in okdii_fullchain.pem -out okdii_server.pem
```

#### Kaedah Manual - Menyalin Sijil Intermediate

Jika anda perlu mendapatkan sijil intermediate secara manual, ikuti langkah berikut:

**1. Dapatkan output showcerts:**
```bash
openssl s_client -connect okdii.com:443 -servername okdii.com -showcerts </dev/null 2>/dev/null
```

**2. Cari sijil intermediate dalam output.** Dalam contoh `okdii.com`, sijil intermediate adalah sijil kedua (certificate 1):

```
 1 s:C=US, O=Google Trust Services, CN=WE1
   i:C=US, O=Google Trust Services LLC, CN=GTS Root R4
-----BEGIN CERTIFICATE-----
MIICnzCCAiWgAwIBAgIQf/MZd5csIkp2FV0TttaF4zAKBggqhkjOPQQDAzBHMQsw
CQYDVQQGEwJVUzEiMCAGA1UEChMZR29vZ2xlIFRydXN0IFNlcnZpY2VzIExMQzEU
MBIGA1UEAxMLR1RTIFJvb3QgUjQwHhcNMjMxMjEzMDkwMDAwWhcNMjkwMjIwMTQw
MDAwWjA7MQswCQYDVQQGEwJVUzEeMBwGA1UEChMVR29vZ2xlIFRydXN0IFNlcnZp
Y2VzMQwwCgYDVQQDEwNXRTEwWTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAARvzTr+
Z1dHTCEDhUDCR127WEcPQMFcF4XGGTfn1XzthkubgdnXGhOlCgP4mMTG6J7/EFmP
LCaY9eYmJbsPAvpWo4H+MIH7MA4GA1UdDwEB/wQEAwIBhjAdBgNVHSUEFjAUBggr
BgEFBQcDAQYIKwYBBQUHAwIwEgYDVR0TAQH/BAgwBgEB/wIBADAdBgNVHQ4EFgQU
kHeSNWfE/6jMqeZ72YB5e8yT+TgwHwYDVR0jBBgwFoAUgEzW63T/STaj1dj8tT7F
avCUHYwwNAYIKwYBBQUHAQEEKDAmMCQGCCsGAQUFBzAChhhodHRwOi8vaS5wa2ku
Z29vZy9yNC5jcnQwKwYDVR0fBCQwIjAgoB6gHIYaaHR0cDovL2MucGtpLmdvb2cv
ci9yNC5jcmwwEwYDVR0gBAwwCjAIBgZngQwBAgEwCgYIKoZIzj0EAwMDaAAwZQIx
AOcCq1HW90OVznX+0RGU1cxAQXomvtgM8zItPZCuFQ8jSBJSjz5keROv9aYsAm5V
sQIwJonMaAFi54mrfhfoFNZEfuNMSQ6/bIBiNLiyoX46FohQvKeIoJ99cx7sUkFN
7uJW
-----END CERTIFICATE-----
```

**3. Salin blok sijil intermediate** (termasuk `-----BEGIN CERTIFICATE-----` dan `-----END CERTIFICATE-----`) dan simpan ke dalam fail:

```bash
cat > google-intermediate-ca.pem << 'EOF'
-----BEGIN CERTIFICATE-----
MIICnzCCAiWgAwIBAgIQf/MZd5csIkp2FV0TttaF4zAKBggqhkjOPQQDAzBHMQsw
CQYDVQQGEwJVUzEiMCAGA1UEChMZR29vZ2xlIFRydXN0IFNlcnZpY2VzIExMQzEU
MBIGA1UEAxMLR1RTIFJvb3QgUjQwHhcNMjMxMjEzMDkwMDAwWhcNMjkwMjIwMTQw
MDAwWjA7MQswCQYDVQQGEwJVUzEeMBwGA1UEChMVR29vZ2xlIFRydXN0IFNlcnZp
Y2VzMQwwCgYDVQQDEwNXRTEwWTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAARvzTr+
Z1dHTCEDhUDCR127WEcPQMFcF4XGGTfn1XzthkubgdnXGhOlCgP4mMTG6J7/EFmP
LCaY9eYmJbsPAvpWo4H+MIH7MA4GA1UdDwEB/wQEAwIBhjAdBgNVHSUEFjAUBggr
BgEFBQcDAQYIKwYBBQUHAwIwEgYDVR0TAQH/BAgwBgEB/wIBADAdBgNVHQ4EFgQU
kHeSNWfE/6jMqeZ72YB5e8yT+TgwHwYDVR0jBBgwFoAUgEzW63T/STaj1dj8tT7F
avCUHYwwNAYIKwYBBQUHAQEEKDAmMCQGCCsGAQUFBzAChhhodHRwOi8vaS5wa2ku
Z29vZy9yNC5jcnQwKwYDVR0fBCQwIjAgoB6gHIYaaHR0cDovL2MucGtpLmdvb2cv
ci9yNC5jcmwwEwYDVR0gBAwwCjAIBgZngQwBAgEwCgYIKoZIzj0EAwMDaAAwZQIx
AOcCq1HW90OVznX+0RGU1cxAQXomvtgM8zItPZCuFQ8jSBJSjz5keROv9aYsAm5V
sQIwJonMaAFi54mrfhfoFNZEfuNMSQ6/bIBiNLiyoX46FohQvKeIoJ99cx7sUkFN
7uJW
-----END CERTIFICATE-----
EOF
```

Atau anda boleh menggunakan editor teks untuk mencipta fail tersebut.

**4. Verify sijil yang telah disimpan:**
```bash
openssl x509 -in google-intermediate-ca.pem -noout -subject -issuer

# Output yang dijangka:
# subject=C=US, O=Google Trust Services, CN=WE1
# issuer=C=US, O=Google Trust Services LLC, CN=GTS Root R4
```

### Langkah 3: Kenal Pasti Sijil Mana yang Perlu Didaftar

1.  **Lihat maklumat setiap sijil** untuk mengenal pasti peranannya.
    ```bash
    # Semak sijil pelayan yang telah diekstrak
    openssl x509 -in okdii_server.pem -noout -subject -issuer

    # Contoh Output untuk okdii.com:
    # subject=CN=okdii.com
    # issuer=C=US, O=Google Trust Services, CN=WE1
    ```
2.  **Kenal pasti sijil yang perlu ditambah**: Anda hanya perlu menambah sijil yang bertindak sebagai **CA (Root atau Intermediate)** yang mungkin tiada dalam sistem anda.
3.  **Namakan semula fail** untuk rujukan mudah. Dalam kes `okdii.com`, anda perlu mendapatkan sijil intermediate `WE1` dari Google Trust Services.
4.  **Daftarkan sijil tersebut** menggunakan panduan untuk sistem operasi anda di bawah.

---

## macOS

### Cara Semak Sijil

#### 1. Melalui GUI (Keychain Access)
1.  Buka aplikasi **Keychain Access**.
2.  Di bahagian "Keychains" di sebelah kiri, pilih **System**.
3.  Di bahagian "Category", pilih **Certificates**.
4.  Gunakan bar carian di penjuru atas kanan untuk mencari nama sijil (contoh: `Google` atau `GTS`).

#### 2. Melalui Terminal
Gunakan arahan `security find-certificate` untuk mencari sijil dalam keychain sistem.

```bash
# Gantikan "Google" dengan nama CA yang anda cari
security find-certificate -a -c "Google" /Library/Keychains/System.keychain

# -a: Cari semua sijil yang sepadan
# -c: Cari berdasarkan nama umum (case-insensitive)
```
Jika sijil ditemui, maklumatnya akan dipaparkan. Jika tidak, ia akan memaparkan mesej ralat `The specified item could not be found`.

### Cara Daftar Sijil (Jika Tiada)

#### 1. Melalui GUI (Keychain Access)
1.  Buka **Keychain Access** dan pilih keychain **System**.
2.  Seret (drag and drop) fail sijil anda (cth: `google-intermediate-ca.pem`) ke dalam tetingkap senarai sijil.
3.  Anda akan diminta memasukkan kata laluan pentadbir (administrator).
4.  Cari semula sijil yang baru ditambah, klik kanan padanya dan pilih **Get Info**.
5.  Kembangkan (expand) bahagian **Trust**.
6.  Untuk "When using this certificate:", pilih **Always Trust**.
7.  Tutup tetingkap dan masukkan kata laluan sekali lagi untuk mengesahkan perubahan.

#### 2. Melalui Terminal
Gunakan arahan `security add-trusted-cert`.

```bash
# Gantikan "google-intermediate-ca.pem" dengan laluan ke fail sijil anda
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain "google-intermediate-ca.pem"

# -d: Tambah ke dalam domain pentadbir (memerlukan sudo)
# -r trustRoot: Tetapkan polisi kepercayaan sebagai root yang dipercayai
# -k: Tentukan keychain untuk digunakan
```

---

## Linux

### Cara Semak Sijil

Gunakan `grep` untuk mencari nama sijil dalam fail bundle CA utama sistem.

#### 1. Debian / Ubuntu / Mint
```bash
# Gantikan "Google" dengan nama CA yang anda cari
grep -i "Google" /etc/ssl/certs/ca-certificates.crt
```

#### 2. RHEL / CentOS / Fedora
```bash
# Gantikan "Google" dengan nama CA yang anda cari
grep -i "Google" /etc/pki/tls/cert.pem
```
Jika `grep` memaparkan hasil, sijil tersebut mungkin sudah ada.

### Cara Daftar Sijil (Jika Tiada)

#### 1. Debian / Ubuntu / Mint
Sistem ini menggunakan skrip `update-ca-certificates`.
1.  **Salin fail sijil** ke direktori khas. Fail mesti mempunyai sambungan `.crt`.
    ```bash
    sudo cp google-intermediate-ca.pem /usr/local/share/ca-certificates/google-intermediate-ca.crt
    ```
2.  **Jalankan skrip kemas kini**.
    ```bash
    sudo update-ca-certificates
    ```
    Anda akan lihat mesej seperti `1 added, 0 removed; done.`

#### 2. RHEL / CentOS / Fedora
Sistem ini menggunakan skrip `update-ca-trust`.
1.  **Salin fail sijil** ke direktori khas.
    ```bash
    sudo cp google-intermediate-ca.pem /etc/pki/ca-trust/source/anchors/
    ```
2.  **Jalankan skrip kemas kini**.
    ```bash
    sudo update-ca-trust extract
    ```

---

## Windows

### Cara Semak Sijil

#### 1. Melalui GUI (Microsoft Management Console - MMC)
1.  Tekan `Win + R`, taip `mmc`, dan tekan Enter.
2.  Klik `File` -> `Add/Remove Snap-in...`.
3.  Pilih `Certificates`, klik `Add >`, pilih `Computer account`, `Next`, `Local computer`, `Finish`, dan `OK`.
4.  Kembangkan (expand) `Certificates (Local Computer)`.
5.  Untuk mencari **Intermediate CA**, navigasi ke `Intermediate Certification Authorities` -> `Certificates`.
6.  Untuk mencari **Root CA**, navigasi ke `Trusted Root Certification Authorities` -> `Certificates`.
7.  Klik kanan pada folder `Certificates`, pilih `Find Certificates...`, dan taip nama CA (cth: `Google` atau `GTS`).

#### 2. Melalui PowerShell
1.  Buka **PowerShell sebagai Administrator**.
2.  Gunakan `Get-ChildItem` untuk mencari sijil.
    ```powershell
    # Cari dalam Intermediate store
    Get-ChildItem -Path Cert:\LocalMachine\CA | Where-Object { $_.Subject -like "*Google*" }

    # Cari dalam Root store
    Get-ChildItem -Path Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*Google*" }
    ```

### Cara Daftar Sijil (Jika Tiada)

#### 1. Melalui GUI (MMC)
1.  Ikut langkah 1-5 di atas untuk membuka snap-in sijil yang betul.
2.  Klik kanan pada folder `Certificates` -> `All Tasks` -> `Import...`.
3.  Ikut wizard:
    -   Klik `Next`.
    -   Klik `Browse...` dan pilih fail sijil anda. Anda mungkin perlu menukar jenis fail kepada `All Files (*.*)` untuk melihat fail `.pem`.
    -   Klik `Next`. Pastikan *Certificate Store* yang dipilih adalah betul (`Intermediate` atau `Trusted Root`).
    -   Klik `Next` dan `Finish`.

#### 2. Melalui Command Prompt (certutil)
1.  Buka **Command Prompt (cmd) atau PowerShell sebagai Administrator**.
2.  Gunakan arahan `certutil`.
    ```powershell
    # Daftar sebagai Intermediate CA
    # Gantikan "path\to\" dengan laluan sebenar ke fail anda
    certutil -addstore -f "CA" "path\to\google-intermediate-ca.pem"

    # Daftar sebagai Root CA
    certutil -addstore -f "ROOT" "path\to\your-root-ca.pem"
    ```
    Mesej `command completed successfully` menunjukkan proses berjaya.

---

## Amaran Keselamatan
Hanya daftar sijil dari sumber yang anda percayai sepenuhnya. Mendaftar sijil CA yang tidak dipercayai boleh mendedahkan sistem anda kepada risiko keselamatan yang serius, termasuk serangan *Man-in-the-Middle* (MITM).

