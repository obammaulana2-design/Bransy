# **🚀 BrandSync Manager Dashboard**

**BrandSync** adalah platform manajemen laporan divisi real-time yang dirancang untuk menyinkronkan data operasional antara Unit Lead (Staff) dan Brand Manager secara efisien.

## **🌟 Fitur Utama**

* **Real-time Sync**: Menggunakan Google Sheets sebagai database utama melalui Google Apps Script.  
* **Multi-role Access Control**: Antarmuka berbeda untuk Manager dan Unit Lead.  
* **Divisi Terintegrasi**: Mencakup Marketing, R\&D, Affiliate, Konten, Live Stream, dan CRM.  
* **Risk Assessment System**: Klasifikasi status laporan (Aman, Waspada, Kritis) untuk respon cepat.  
* **Responsive Design**: Tampilan modern menggunakan Tailwind CSS yang nyaman di desktop maupun mobile.

## **🛠️ Arsitektur Teknologi**

* **Frontend**: React.js (via CDN)  
* **Styling**: Tailwind CSS  
* **Database**: Google Sheets  
* **Backend**: Google Apps Script (Web App)  
* **Deployment**: GitHub Pages

## **📋 Panduan Instalasi ke GitHub**

1. **Siapkan File**:  
   * Pastikan Anda memiliki file index.html (isi kodenya adalah aplikasi React yang sudah kita buat).  
   * Pastikan variabel APPS\_SCRIPT\_URL di dalam index.html sudah mengarah ke URL Web App Anda yang baru.  
2. **Buat Repositori GitHub**:  
   * Beri nama repositori, misalnya: brandsync-dashboard.  
   * Unggah file index.html dan README.md ini ke dalamnya.  
3. **Aktifkan GitHub Pages**:  
   * Buka tab **Settings** di repositori GitHub Anda.  
   * Pilih menu **Pages** di kolom kiri.  
   * Pada bagian *Branch*, pilih **main** dan tekan **Save**.  
   * Tunggu beberapa saat hingga link website Anda muncul.

## **⚠️ Catatan Penting**

Aplikasi ini berkomunikasi langsung dengan Google Apps Script. Pastikan Google Apps Script Anda telah di-deploy dengan pengaturan:

* **Execute as**: Me  
* **Who has access**: Anyone

*Dikembangkan untuk optimasi manajemen operasional brand.*