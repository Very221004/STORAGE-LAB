## **Tugas & Eksperimen**

Eksperimen 1: Persistence Test
1.Cookies:masih ada
LocalStorage:masih ada
SessionStorage:hilang

Eksperimen 2: Tab Isolation
Nilai counter di tab baru: 0
Nilai counter di tab lama: 5
Kesimpulan:
SessionStorage adalah tab-isolated

Eksperimen 3: Storage Size Comparison
Cookies: ~4 KB
LocalStorage: ~5–10 MB
SessionStorage: ~5–10 MB

Eksperimen 4: Decision Quiz
Alasan untuk 4 skenario:
1. Harus persist dan Tidak perlu dikirim ke server
2. Data hilang jika user tutup tab atau Data hanya berlaku di tab itu
3. Token harus dikirim ke server & aman dari XSS
4. Cart tetap ada walaupun browser ditutup karena tidak perlu dikirim ke server setiap request

JAWABAN PERTANYAAN REFLEKSI:
1. Karena LocalStorage bisa diakses oleh JavaScript. Jika terjadi serangan XSS, attacker bisa mencuri session token tersebut.

2. SessionStorage hanya berlaku untuk satu tab dan akan hilang saat tab ditutup.

3. Menggunakan LocalStorage.
Karena:
- Data harus tetap ada meskipun browser ditutup
- Tidak perlu dikirim ke server
- Cocok untuk menyimpan data lokal seperti daftar tugas

(Untuk menjawab pertanyaan kapan menggunakan masing-masing storage type)
Cookies digunakan ketika data perlu dikirim ke server, seperti authentication token, terutama jika menggunakan HttpOnly untuk keamanan. LocalStorage digunakan untuk menyimpan data yang harus persisten dalam jangka panjang dan tidak perlu dikirim ke server, seperti preferensi tema atau data aplikasi offline. SessionStorage digunakan untuk data sementara yang hanya berlaku dalam satu tab dan akan hilang saat tab ditutup, seperti data multi-step form atau state sementara.