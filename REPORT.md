# Laporan Programming Assignment 1: Basic C++

**Nama:** Sania Vita Dewi  
**NRP:** 5024251049

## Penjelasan
Melengkapi tiga fungsi utama untuk mengolah data tanggal lahir menggunakan struktur data `tm` dari library `<ctime>`.
1. **yearsOld**: Menghitung selisih tahun antara waktu sekarang dan tanggal lahir. Saya menambahkan pengecekan kondisi jika bulan/tanggal sekarang belum melewati hari ulang tahun, maka umur dikurangi 1 agar akurat.
2. **monthsOld**: Menghitung total bulan dengan rumus `(selisih_tahun * 12) + selisih_bulan`.
3. **dayOfDate**: Menggunakan fungsi `mktime()` untuk mengisi variabel `tm_wday` secara otomatis, lalu memetakannya ke dalam array string hari (Minggu-Sabtu).

