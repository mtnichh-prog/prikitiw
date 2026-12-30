#include <iostream>
#include <iomanip>
#include <string>

using namespace std;

int main() {
    // Deklarasi Variabel
    string namaAnggota;
    int jumlahBulan, hariTerlambat;
    int biayaDaftar = 0;
    float totalIuran, diskon, denda, totalBayar;
    float grandTotalKas = 0.0;
    char isAnggotaBaru, lanjutInput;

    // Format output mata uang
    cout << fixed << setprecision(0);

    do {
        cout << "=========================================" << endl;
        cout << "   PEMBAYARAN IURAN & REGISTRASI UKM     " << endl;
        cout << "=========================================" << endl;
        
        cout << "Masukkan Nama Anggota                  : ";
        cin.ignore();
        getline(cin, namaAnggota);
        
        cout << "Apakah Anggota Baru? (Y/N)             : ";
        cin >> isAnggotaBaru;
        
        cout << "Jumlah Bulan Iuran yang Dibayar        : ";
        cin >> jumlahBulan;
        
        cout << "Jumlah Hari Terlambat Bayar (0 jika 0) : ";
        cin >> hariTerlambat;

        // 1. Logika Biaya Pendaftaran
        if (isAnggotaBaru == 'Y' || isAnggotaBaru == 'y') {
            biayaDaftar = 25000;
        } else {
            biayaDaftar = 0;
        }

        // 2. Kalkulasi Total Iuran Dasar
        totalIuran = jumlahBulan * 15000.0f;

        // 3. Logika Diskon Pelunasan (>= 6 Bulan)
        if (jumlahBulan >= 6) {
            diskon = 0.10f * totalIuran;
        } else {
            diskon = 0.0f;
        }

        // 4. Logika Denda Keterlambatan
        if (hariTerlambat > 0) {
            denda = hariTerlambat * 1000.0f;
        } else {
            denda = 0.0f;
        }

        // 5. Total Biaya Per Anggota & Akumulasi Kas UKM
        totalBayar = biayaDaftar + totalIuran - diskon + denda;
        grandTotalKas += totalBayar;

        // 6. Cetak Kuitansi Transaksi
        cout << "\n-----------------------------------------" << endl;
        cout << "          KUITANSI PEMBAYARAN            " << endl;
        cout << "-----------------------------------------" << endl;
        cout << "Nama Anggota : " << namaAnggota << endl;
        cout << "Biaya Daftar : Rp " << biayaDaftar << endl;
        cout << "Total Iuran  : Rp " << totalIuran << endl;
        cout << "Diskon       : Rp " << diskon << endl;
        cout << "Denda        : Rp " << denda << endl;
        cout << "TOTAL BAYAR  : Rp " << totalBayar << endl;
        cout << "-----------------------------------------\n" << endl;

        cout << "Input transaksi anggota lain? (Y/N): ";
        cin >> lanjutInput;
        cout << endl;

    } while (lanjutInput == 'Y' || lanjutInput == 'y');

    cout << "=========================================" << endl;
    cout << "TOTAL KAS UKM TERKUMPUL: Rp " << grandTotalKas << endl;
    cout << "=========================================" << endl;

    return 0;
}
