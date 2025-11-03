# Dokumentasi API Produk

Ini adalah dokumentasi untuk API RESTful sederhana yang mengelola data produk.

## API Endpoints

| Method | Endpoint | Deskripsi | Status |
|---|---|---|---|
| `GET` | `/api/products` | Ambil semua produk | `200` |
| `GET` | `/api/products/:id` | Ambil produk by ID | `200` / `404` |
| `POST` | `/api/products` | Tambah produk baru | `201` / `400` |
| `PUT` | `/api/products/:id` | Update produk | `200` / `404` |
| `DELETE` | `/api/products/:id` | Hapus produk | `200` / `404` |
| `GET` | `/api/health` | Cek status API | `200` |

---

## Penjelasan Singkat

### (1) Apakah sudah menerapkan 7 RESTful Principles?

API ini telah menerapkan **sebagian besar** prinsip dasar REST, namun **belum sepenuhnya**:

**Yang Sudah Diterapkan:**

* **Client-Server:** Ada pemisahan yang jelas antara server (yang mengelola data) dan klien (yang meminta data).
* **Stateless:** Setiap *request* dari klien bersifat independen. Server tidak menyimpan *state* atau sesi klien.
* **Uniform Interface (Sebagian):**
    * **Resource-based:** Ya, menggunakan URI (`/products`) untuk mengidentifikasi *resource*.
    * **Manipulation of resources:** Ya, menggunakan metode HTTP yang standar dan sesuai (GET, POST, PUT, DELETE).
    * **Self-descriptive messages:** Ya, menggunakan status code HTTP (200, 201, 400, 404) dan format JSON yang jelas (`{ status: 'success', data: ... }`).

**Yang Belum Diterapkan:**

* **HATEOAS (Hypermedia as the Engine of Application State):** Ini adalah prinsip yang paling jelas **belum** diterapkan. Respon dari server (misalnya, saat mengambil semua produk) tidak menyertakan *link* (hypermedia) yang bisa digunakan klien untuk navigasi ke *action* lain (seperti link untuk melihat detail, mengedit, atau menghapus produk tersebut).

### (2) Apa kesulitan yang ditemui?

Beberapa kesulitan yang mungkin ditemui saat membangun API ini:

* **Manajemen ID:** Logika untuk ID produk baru di kode awal (`id: products.length + 1`) bisa bermasalah. Jika ada produk yang dihapus (misal ID 2 dihapus dari `[1, 2, 3]`), ID selanjutnya bisa duplikat. (Ini kemudian diperbaiki di kode selanjutnya menggunakan `Date.now()`).
* **Data In-Memory:** Karena data disimpan dalam *array* JavaScript, setiap kali server di-restart (`node server.js`), semua data baru, update, atau data yang dihapus akan kembali ke awal. Ini cukup merepotkan saat pengujian berulang kali.
* **Validasi Input:** Memastikan semua *edge case* tervalidasi. Misalnya, di kode awal, validasi `POST` hanya mengecek `name`, `price`, dan `stock`. Jika klien mengirim properti tambahan yang tidak diinginkan, properti itu akan diabaikan begitu saja tanpa notifikasi.

---

## Uji Coba Akhir (Checklist)

* [/] Semua endpoint jalan dan sesuai metode HTTP
* [/] Status code sesuai
* [/] Validasi input berjalan
* [/] Format response konsisten
* [/] Error tampil rapi
* [/] Ada dokumentasi endpoint