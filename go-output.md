---
date: 2026-12-28T09:00:00+07:00
title: "Go Output"
group: "Go"
sorts: 4
terms: "programing"
owner: your name
description: "Penjelasan cara menampilkan output pada bahasa Go menggunakan package fmt"
---

## General

Output adalah cara program menampilkan informasi kepada pengguna atau sistem lain. Di Go, kebutuhan ini umumnya ditangani package `fmt` dari standard library.

Tiga fungsi yang paling sering dipakai adalah `Print`, `Println`, dan `Printf`. `Print` menampilkan nilai apa adanya, `Println` menambahkan spasi antar argumen dan baris baru, sedangkan `Printf` menampilkan nilai sesuai format yang ditentukan.

Package `fmt` juga menyediakan `Sprintf` untuk menghasilkan string dan `Fprintf` untuk menulis ke tujuan lain, misalnya file atau standard error.

## Attribute

- **`Print`**: Menampilkan argumen tanpa baris baru otomatis.
- **`Println`**: Menambahkan spasi antar argumen dan baris baru di akhir.
- **`Printf`**: Menampilkan output memakai formatting verb.
- **`Sprintf`**: Mengembalikan hasil format sebagai string.
- **`Fprint`, `Fprintln`, `Fprintf`**: Menulis ke sebuah `io.Writer`.

Formatting verb yang umum:

| Verb | Fungsi |
| --- | --- |
| `%v` | Nilai dalam format bawaan |
| `%T` | Tipe nilai |
| `%d` | Integer basis 10 |
| `%f` | Bilangan desimal |
| `%s` | String |
| `%q` | String dalam tanda kutip |
| `%t` | Boolean |

## Example

### code snipet 1

Menggunakan `Print`.

```go
package main

import "fmt"

func main() {
	fmt.Print("Halo ", "Go", "\n") // Halo Go
	fmt.Print(10, 20, "\n")        // 10 20
}
```

### code snipet 2

Menggunakan `Println`.

```go
package main

import "fmt"

func main() {
	nama, umur := "Sari", 22
	fmt.Println("Nama:", nama, "Umur:", umur) // Nama: Sari Umur: 22
}
```

### code snipet 3

Menggunakan `Printf` dengan beberapa verb.

```go
package main

import "fmt"

func main() {
	produk, harga, tersedia := "Buku", 45000, true
	fmt.Printf("%s seharga Rp%d, tersedia: %t\n", produk, harga, tersedia)
	fmt.Printf("Tipe harga: %T\n", harga)
}
```

Output:

```text
Buku seharga Rp45000, tersedia: true
Tipe harga: int
```

### code snipet 4

Mengatur lebar dan presisi.

```go
package main

import "fmt"

func main() {
	fmt.Printf("|%6d|\n", 42)        // |    42|
	fmt.Printf("|%-6d|\n", 42)       // |42    |
	fmt.Printf("|%06d|\n", 42)       // |000042|
	fmt.Printf("|%8.2f|\n", 3.14159) // |    3.14|
}
```

### code snipet 5

Menyimpan hasil format dan menulis ke standard error.

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	pesan := fmt.Sprintf("Pesanan #%d diproses", 17)
	fmt.Println(pesan) // Pesanan #17 diproses
	fmt.Fprintln(os.Stderr, "Peringatan: stok menipis")
}
```

## Security and Privacy

- Jangan menampilkan password, token, atau data pribadi. Output program sering tersimpan di sistem log.
- Hati-hati mencetak seluruh struct dengan `%v` atau `%+v` karena field sensitif bisa ikut tampil.
- Gunakan `fmt.Printf("%s", input)`, bukan `fmt.Printf(input)`. Karakter `%` dari input dapat merusak hasil output.
- Untuk input pengguna di log, `%q` membantu mencegah baris log palsu karena karakter baris baru ikut di-escape.
- Gunakan `html/template` untuk halaman web. Package `fmt` tidak melakukan escaping HTML.

## Technical Summary

`Print`, `Println`, dan `Printf` menulis ke standard output dan mengembalikan jumlah byte serta error. `Print` hanya menambahkan spasi di antara dua argumen jika keduanya bukan string, sedangkan `Println` selalu menambahkannya.

Standard output di Go tidak memakai buffer secara bawaan. Untuk output berjumlah besar, `bufio.Writer` dapat mengurangi banyaknya operasi tulis.

## Spesifications

- Package: `fmt`, bagian dari standard library.
- Tanda tangan fungsi: `func Printf(format string, a ...any) (n int, err error)`.
- Verb yang tidak cocok dengan tipe menghasilkan teks seperti `%!d(string=halo)`, bukan panic.
- `go vet` memeriksa kesesuaian verb dan argumen.
- Fungsi bawaan `print` dan `println` tidak dijamin tetap ada, sehingga `fmt` lebih disarankan.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| `io.Writer` | Didukung | `Fprintf` dapat menulis ke file, buffer, atau respons HTTP |
| `net/http` | Didukung | `http.ResponseWriter` memenuhi `io.Writer` |
| `log/slog` | Alternatif, Go 1.21 ke atas | Lebih cocok untuk log terstruktur |
| `printf` di C | Mirip | Go memiliki `%v` dan `%T`, sedangkan `%n` tidak didukung |
| Docker dan Kubernetes | Didukung | Standard output dan standard error dapat dibaca sebagai log container |

## Reference

- MITRE. (n.d.). *CWE-532: Insertion of sensitive information into log file*. https://cwe.mitre.org/data/definitions/532.html
- The Go Authors. (n.d.). *fmt package*. https://pkg.go.dev/fmt
- W3Schools. (n.d.). *Go output functions*. https://www.w3schools.com/go/go_output.php
- W3Schools. (n.d.). *Go formatting verbs*. https://www.w3schools.com/go/go_formatting_verbs.php
