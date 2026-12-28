---
date: 2026-12-28T09:00:00+07:00
title: "Go Variables"
group: "Go"
sorts: 2
terms: "programing"
owner: your name
description: "Penjelasan variabel pada bahasa Go, mencakup cara deklarasi, zero value, dan ruang lingkup"
---

## General

Variabel adalah tempat menyimpan nilai yang dapat berubah selama program berjalan. Setiap variabel di Go memiliki tipe tetap. Variabel bertipe `int` tidak bisa diisi `string` di kemudian hari.

Ada dua cara utama membuat variabel. Kata kunci `var` dapat dipakai di dalam maupun di luar fungsi. Bentuk singkat `:=` hanya dapat dipakai di dalam fungsi dan wajib disertai nilai awal.

Variabel yang tidak diberi nilai awal otomatis berisi zero value sesuai tipenya, misalnya `0` untuk angka, `""` untuk string, dan `false` untuk boolean.

## Attribute

- **`var`**: Kata kunci deklarasi variabel.
- **`:=`**: Deklarasi singkat dengan tipe yang disimpulkan dari nilainya.
- **Tipe**: Jenis data yang boleh disimpan, misalnya `int` atau `string`.
- **Zero value**: Nilai bawaan ketika variabel tidak diinisialisasi.
- **`_`**: Blank identifier untuk mengabaikan nilai yang tidak dibutuhkan.
- **Scope**: Wilayah kode tempat variabel dapat diakses.

## Example

### code snipet 1

Deklarasi dengan `var` dan tipe eksplisit.

```go
package main

import "fmt"

func main() {
	var nama string = "Budi"
	var umur int = 21
	fmt.Println(nama, umur) // Budi 21
}
```

### code snipet 2

Tipe disimpulkan dari nilai.

```go
package main

import "fmt"

func main() {
	var kota = "Bandung"
	suhu := 24.5
	fmt.Printf("%T %T\n", kota, suhu) // string float64
}
```

### code snipet 3

Beberapa variabel sekaligus dan penukaran nilai.

```go
package main

import "fmt"

func main() {
	a, b := 1, 2
	a, b = b, a
	fmt.Println(a, b) // 2 1

	var (
		judul   = "Go Dasar"
		halaman = 120
	)
	fmt.Println(judul, halaman) // Go Dasar 120
}
```

### code snipet 4

Zero value.

```go
package main

import "fmt"

func main() {
	var teks string
	var angka int
	var aktif bool
	fmt.Printf("%q %d %t\n", teks, angka, aktif) // "" 0 false
}
```

### code snipet 5

Ruang lingkup dan shadowing.

```go
package main

import "fmt"

func main() {
	x := 10
	if true {
		x := 20 // variabel baru, bukan mengubah x di luar
		fmt.Println("di dalam blok:", x) // 20
	}
	fmt.Println("di luar blok:", x) // 10
}
```

## Security and Privacy

- Jangan menyimpan kredensial langsung sebagai nilai variabel di kode. Ambil dari environment variable atau secret manager.
- Variabel yang diakses beberapa goroutine secara bersamaan dapat menimbulkan data race. Gunakan `sync.Mutex` atau channel, lalu uji dengan `go test -race`.
- Shadowing pada variabel `err` dapat membuat kesalahan tidak tertangani.
- Zero value mencegah pembacaan memori yang belum diinisialisasi. Namun nilai bawaan seperti `0` atau `false` tetap perlu divalidasi bila bermakna khusus.

## Technical Summary

Go bersifat statically typed, sehingga ketidakcocokan tipe ditemukan saat kompilasi. Variabel lokal yang dideklarasikan tetapi tidak dipakai menyebabkan error kompilasi. Penempatan variabel di stack atau heap ditentukan compiler melalui escape analysis, bukan oleh programmer.

## Spesifications

- Nama variabel diawali huruf atau garis bawah, lalu dapat diikuti huruf, angka, atau garis bawah.
- Nama bersifat case-sensitive dan tidak boleh memakai kata kunci Go.
- Nama tingkat package yang diawali huruf kapital dapat diakses dari package lain.
- Operator `:=` harus memperkenalkan minimal satu variabel baru di sisi kiri, tidak termasuk `_`.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| Go 1.22 ke atas | Perilaku loop berubah | Variabel loop `for` dibuat baru di setiap iterasi, sesuai versi pada `go.mod` |
| `encoding/json` | Didukung | Hanya field struct yang diawali huruf kapital yang diproses |
| Environment variable | Didukung | `os.Getenv` selalu mengembalikan `string` |
| C melalui cgo | Perlu konversi | `C.int` dan `int` adalah tipe berbeda |
| JavaScript dan Python | Berbeda konsep | Tipe variabel di kedua bahasa dapat berubah saat runtime |

## Reference

- The Go Authors. (n.d.). *Effective Go*. https://go.dev/doc/effective_go
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go variables*. https://www.w3schools.com/go/go_variables.php
