# Booksales API - Tugas 4

**Nama:** Fatkur Rohman Irham  
**Kampus:** Politeknik Negeri Banyuwangi  

Repositori ini berisi hasil laporan pengerjaan Tugas 4 untuk Booksales API.
Tugas ini berfokus pada pembuatan fitur utama yaitu mengambil semua data (Read) dan membuat data baru (Create) untuk dua tabel: `Genre` dan `Author`.

## Deskripsi Tugas & Fitur

Sesuai dengan instruksi tugas, fitur-fitur berikut telah dibuat:

1. **Read all data untuk tabel genre dan author**
   - Endpoint API untuk mengambil dan menampilkan seluruh data dari tabel `genres`.
   - Endpoint API untuk mengambil dan menampilkan seluruh data dari tabel `authors`.
2. **Create data untuk table genre dan author**
   - Endpoint API untuk menambahkan (Post) record data baru ke dalam tabel `genres`.
   - Endpoint API untuk menambahkan (Post) record data baru ke dalam tabel `authors`.

---

## 💻 Dokumentasi Kode Controller

Di bawah ini adalah <i>source code</i> dari Controller yang bertanggung jawab memproses permintaan API untuk Genre dan Author.

### 1. Controller Genre (`GenreController.php`)


```php

<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Genre;
use Illuminate\Support\Facades\Validator;

class GenreController extends Controller
{
   public function index()
    {
        $genres = Genre::all();

        if ($genres->isEmpty()) {
            return response()->json([
                "success" => true,
                "message" => "No data found",
            ]);
        }
        return response()->json([
            "success" => true,
            "message" => "get ALL Resource",
            "data" => $genres
        ],200);
    }
    public function store(Request $request)
    {
        // 1. validator
        $validator = Validator::make($request->all(), [
            'name' => 'required|string|max:255',
            'description' => 'nullable|string',
        ]);

        // 2. check validator error
        if ($validator->fails()) {
            return response()->json([
                'success' => false,
                'message' => $validator->errors()
            ], 422);
        }

        // 3. insert data
        $genre = Genre::create([
            'name' => $request->name,
            'description' => $request->description,
        ]);

        // 4. response
        return response()->json([
            'success' => true,
            'message' => 'resource added successfully!',
            'data' => $genre
        ], 201);
    }
}


```

### 2. Controller Author (`AuthorController.php`)

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Author;
use Illuminate\Support\Facades\Validator;

class AuthorController extends Controller
{
   public function index()
    {
        $authors = Author::all();

        if ($authors->isEmpty()) {
            return response()->json([
                "success" => true,
                "message" => "No data found",
            ]);
        }
        return response()->json([
            "success" => true,
            "message" => "get ALL Resource",
            "data" => $authors
        ],200);
    }
    public function store(Request $request)
    {
        // 1. validator
        $validator = Validator::make($request->all(), [
            'name' => 'required|string|max:255',
            'bio' => 'nullable|string',
            'photo' => 'required|image|mimes:jpeg,jpg,png|max:2048', 
        ]);

        // 2. check validator error
        if ($validator->fails()) {
            return response()->json([
                'success' => false,
                'message' => $validator->errors()
            ], 422);
        }

        // 3. upload image (photo)
        $image = $request->file('photo');
        $image->store('authors', 'public');

        // 4. insert data
        $author = Author::create([
            'name' => $request->name,
            'bio' => $request->bio,
            'photo' => $image->hashName(),
        ]);

        // 5. response
        return response()->json([
            'success' => true,
            'message' => 'resource added successfully!',
            'data' => $author
        ], 201);
    }
}

```

---

## Bukti Pengujian (Testing POSTMAN)

Bagian ini digunakan untuk melampirkan screenshot hasil testing atau pengujian API menggunakan POSTMAN.

### 1. Uji Coba: Read All Data (Genre)
*(Deskripsi: Menguji endpoint GET untuk mengambil semua record data pada tabel genre)*.
<img width="1416" height="782" alt="Screenshot 2026-04-27 082330" src="https://github.com/user-attachments/assets/f3df6993-94bf-4b9c-b4ac-501b00d57f35" />




### 2. Uji Coba: Read All Data (Author)
*(Deskripsi: Menguji endpoint GET untuk mengambil semua record data pada tabel author)*.
<img width="1441" height="781" alt="Screenshot 2026-04-27 082316" src="https://github.com/user-attachments/assets/d94a7911-6903-4c8a-8970-39ce46a629d3" />




### 3. Uji Coba: Create Data Baru (Genre)
*(Deskripsi: Menguji endpoint POST dengan Payload JSON untuk menyisipkan data genre baru)*.
<img width="1427" height="710" alt="Screenshot 2026-04-27 082514" src="https://github.com/user-attachments/assets/c3a24a06-47ff-49c9-a92b-ca0c04b1dd3e" />




### 4. Uji Coba: Create Data Baru (Author)
*(Deskripsi: Menguji endpoint POST dengan Payload JSON untuk menyisipkan data author baru)*.
<img width="1291" height="764" alt="Screenshot 2026-04-27 082650" src="https://github.com/user-attachments/assets/fbb00e0a-743d-41fb-9476-9ab609e062b6" />



---

