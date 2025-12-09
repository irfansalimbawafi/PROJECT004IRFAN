# Project 04 : System Health Check 
# Tujuan : Membuat Script otomatis untuk memeriksa kondisi sistem windows 
Langkah : 
1. Jalankan systeminfo untuk melihat Informasi sistem 
2. Jalankan chkdsk C: untuk cek disk 
3. Jalankan tasklist untuk melihat proses aktif 
4. Identifikasi proses yang menggunakan resource berlebih, disini saya menggunakan : tasklist /FI "MEMUSAGE gt 100000" 
5. Buat laporan kesehatan sistem dalam dokumen. 
