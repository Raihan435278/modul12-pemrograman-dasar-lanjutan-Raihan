# Modul 12 - Pewarisan Berganda pada Python

Project ini berisi contoh dan latihan tentang **inheritance** (pewarisan) dalam pemrograman berorientasi objek menggunakan Python. Materi utamanya adalah pewarisan dari beberapa class sekaligus (*multiple inheritance*), pewarisan bertingkat (*multilevel inheritance*), dan urutan pencarian method yang disebut **MRO**.

README ini ditujukan untuk pemula. Tidak perlu memasang library tambahan untuk menjalankan contoh-contohnya.

## Persiapan

Pastikan Python sudah terpasang. Untuk memeriksanya, buka terminal lalu jalankan:

```bash
python --version
```

Jika perintah `python` tidak dikenali di Windows, coba:

```powershell
py --version
```

## Cara menjalankan contoh

Buka terminal di folder project, lalu jalankan salah satu file. Contohnya:

```powershell
python .\KonsepMultipleInheritance.py
```

Di Windows, jika perintah `python` tidak tersedia, gunakan `py`:

```powershell
py .\KonsepMultipleInheritance.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh yang lain.

## Isi project

| File | Yang dipelajari |
|---|---|
| `KonsepMultipleInheritance.py` | Class `C` mewarisi method dari dua class, yaitu `A` dan `B`. |
| `MultiLevelInheritancePadaPython.py` | Pewarisan bertingkat: `C` mewarisi `B`, lalu `B` mewarisi `A`. |
| `MethodResolutionOrder.py` | Cara Python menentukan method mana yang dipakai ketika beberapa class memiliki method dengan nama sama. |
| `Latihan.py` | Contoh hubungan class `Animal`, `Bird`, `Fish`, dan `Penguin`. |
| `StudiKasus.py` | Contoh class aplikasi yang menggunakan kemampuan logging dan autentikasi dari class lain. |
| `Tugas.py` | Contoh class `Smartphone` yang mewarisi kemampuan dari `Phone` dan `Computer`. |

## Konsep penting

### Class, object, dan method

- **Class** adalah cetak biru yang menjelaskan perilaku suatu jenis objek.
- **Object** adalah sesuatu yang dibuat dari sebuah class.
- **Method** adalah fungsi yang dimiliki oleh class.

Misalnya, `class A:` membuat class bernama `A`. Baris `obj = C()` membuat object dari class `C`, lalu `obj.show()` memanggil method `show` melalui object tersebut.

### Pewarisan (inheritance)

Pewarisan membuat sebuah class dapat menggunakan method dari class lain. Class yang mewariskan disebut **parent** (induk), sedangkan class yang menerima pewarisan disebut **child** (anak).

```python
class Anak(Induk):
    pass
```

Artinya, `Anak` mewarisi kemampuan dari `Induk`. Kata `pass` berarti class tersebut tidak menambahkan isi baru pada contoh itu.

### Multiple inheritance

Satu class dapat mewarisi lebih dari satu class dengan menuliskan nama-nama parent di dalam tanda kurung:

```python
class Anak(IndukPertama, IndukKedua):
    pass
```

Object dari `Anak` dapat menggunakan method dari kedua parent tersebut. Contohnya, `Penguin` di `Latihan.py` mewarisi kemampuan dari `Bird` dan `Fish`.

### Multilevel inheritance

Pewarisan juga dapat disusun bertingkat. Di `MultiLevelInheritancePadaPython.py`, urutannya adalah:

```text
A <- B <- C
```

`B` mewarisi `A`, lalu `C` mewarisi `B`. Karena itu, object `C` dapat menggunakan method yang didefinisikan di `C`, `B`, maupun `A`.

### Method Resolution Order (MRO)

MRO adalah urutan yang diikuti Python untuk mencari method. Ini penting jika beberapa parent memiliki method dengan nama yang sama. Python memeriksa class anak terlebih dahulu, lalu parent sesuai urutan pewarisan dan aturan MRO.

Untuk melihat urutannya, panggil:

```python
print(NamaClass.mro())
```

Contohnya, `D.mro()` di `MethodResolutionOrder.py` menampilkan urutan class yang diperiksa untuk object `D`. Karena `D` ditulis sebagai `class D(B, C)`, method yang sama pada `B` akan ditemukan sebelum method pada `C`.

## Catatan

Contoh autentikasi di `StudiKasus.py` hanya untuk pembelajaran dan menggunakan data contoh yang ditulis langsung di dalam kode. Aplikasi sungguhan tidak boleh menyimpan atau memeriksa password dengan cara sederhana seperti itu.
