# NMAP

Nmap ("Network Mapper") adalah utilitas (lisensi) sumber gratis dan terbuka untuk penemuan jaringan dan audit keamanan. Banyak sistem dan administrator jaringan juga merasa berguna untuk tugas-tugas seperti inventaris jaringan, mengelola jadwal peningkatan layanan, dan memantau waktu aktif host atau layanan. Nmap menggunakan paket IP mentah dengan cara baru untuk menentukan host apa yang tersedia di jaringan, layanan apa (nama aplikasi dan versi) yang ditawarkan host tersebut, sistem operasi apa (dan versi OS) yang mereka jalankan, jenis paket filter / firewall apa sedang digunakan, dan puluhan karakteristik lainnya. Itu dirancang untuk secara cepat memindai jaringan besar, tetapi berfungsi dengan baik terhadap host tunggal. Nmap berjalan pada semua sistem operasi komputer utama, dan paket-paket biner resmi tersedia untuk Linux, Windows, dan Mac OS X. Selain garis perintah klasik yang dapat dieksekusi Nmap, paket Nmap mencakup GUI canggih dan penampil hasil (Zenmap), sebuah transfer data yang fleksibel, pengalihan, dan alat debugging (Ncat), sebuah utilitas untuk membandingkan hasil pemindaian (Ndiff), dan sebuah generasi paket dan alat analisis respons (Nping).

# NMAP Port Scanning
Memindai dalam mode verbose (-v), mengaktifkan deteksi OS, deteksi versi, pemindaian skrip, dan traceroute (-A), dengan deteksi versi (-sV) terhadap IP target (139.180.219.239):

![a](https://user-images.githubusercontent.com/32896544/73464353-5c989f80-43b1-11ea-8e7c-24c19666bc17.PNG)
![b](https://user-images.githubusercontent.com/32896544/73464354-5c989f80-43b1-11ea-88f7-1abf1d011e2f.PNG)

Setelah proses nmap selesai di server Suricata, periksa log dengan perintah berikut: tail -f /var/log/suricata/fast.log

![c](https://user-images.githubusercontent.com/32896544/73464355-5d313600-43b1-11ea-9362-f58493e1ba64.PNG)
![d](https://user-images.githubusercontent.com/32896544/73464356-5d313600-43b1-11ea-8aaf-5f577ca4526e.PNG)



