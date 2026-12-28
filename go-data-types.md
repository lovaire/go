---
date: 2026-12-28T09:00:00+07:00
title: "Go Data Types"
group: "Go"
sorts: 5
terms: "programing"
owner: your name
description: "Penjelasan tipe data dasar pada bahasa Go, meliputi boolean, numerik, dan string"
---

## General

Tipe data menentukan jenis nilai yang bisa disimpan, ukuran memorinya, dan operasi yang boleh dilakukan. Go bersifat statically typed, sehingga tipe sebuah variabel tidak dapat berubah setelah ditentukan.

Tipe dasar di Go terbagi menjadi tiga kelompok, yaitu boolean, numerik, dan string. Tipe numerik mencakup integer, floating-point, dan complex.

Go tidak mengubah tipe variabel secara otomatis. Nilai `int` dan `float64` harus dikonversi secara eksplisit sebelum dihitung bersama.

## Attribute

| Tipe | Ukuran | Keterangan |
| --- | --- | --- |
| `bool` | - | Bernilai `true` atau `false` |
| `int`, `uint` | 32 atau 64 bit | Mengikuti platform |
| `int8`, `uint8` | 8 bit | -128 sampai 127, atau 0 sampai 255 |
| `int16`, `uint16` | 16 bit | Integer 16 bit |
| `int32`, `uint32` | 32 bit | Integer 32 bit |
| `int64`, `uint64` | 64 bit | Integer 64 bit |
| `float32`, `float64` | 32 dan 64 bit | Bilangan desimal IEEE 754 |
| `complex64`, `complex128` | 64 dan 128 bit | Bilangan kompleks |
| `string` | - | Rangkaian byte yang tidak dapat diubah |
| `byte` | 8 bit | Alias `uint8` |
| `rune` | 32 bit | Alias `int32`, mewakili code point Unicode |

## Example

### code snipet 1

Boolean.

```go
package main

import "fmt"

func main() {
	var aktif bool
	lulus := 80 >= 75
	fmt.Println(aktif, lulus) // false true
}
```

### code snipet 2

Integer dan overflow.

```go
package main

import "fmt"

func main() {
	var n int8 = 127
	n++
	fmt.Println(n) // -128
}
```

### code snipet 3

Presisi floating-point.

```go
package main

import "fmt"

func main() {
	a, b := 0.1, 0.2
	fmt.Println(a + b)        // 0.30000000000000004
	fmt.Println(a+b == 0.3)   // false
	fmt.Printf("%.2f\n", a+b) // 0.30
}
```

### code snipet 4

Jumlah byte dan karakter pada string.

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	teks := "Halo, 世界"
	fmt.Println(len(teks))                    // 12
	fmt.Println(utf8.RuneCountInString(teks)) // 8
}
```

### code snipet 5

Konversi tipe.

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	desimal := 3.99
	fmt.Println(int(desimal)) // 3

	angka, err := strconv.Atoi("123")
	if err != nil {
		fmt.Println("konversi gagal:", err)
		return
	}
	fmt.Println(angka + 1) // 124
}
```

## Security and Privacy

- Overflow integer saat runtime tidak menimbulkan error. Periksa batas nilai untuk ukuran, jumlah, atau harga yang berasal dari pengguna.
- Konversi ke tipe yang lebih kecil, misalnya `int64` ke `int32`, dapat memotong nilai tanpa peringatan.
- Hindari `float64` untuk uang. Simpan dalam satuan terkecil dengan integer atau gunakan library desimal.
- String tidak dapat diubah, sehingga isinya tidak bisa dihapus secara langsung dari memori. Pertimbangkan hal ini untuk data rahasia.

## Technical Summary

Konversi memakai bentuk `T(nilai)`. Konversi float ke integer membuang bagian desimal, bukan membulatkan. Perubahan antara string dan angka memakai package `strconv`, karena `string(65)` menghasilkan `"A"`, bukan `"65"`.

Fungsi `len` pada string menghitung byte, bukan karakter. Gunakan `utf8.RuneCountInString` atau `range` untuk memproses code point.

## Spesifications

- Zero value adalah `false` untuk boolean, `0` untuk numerik, dan `""` untuk string.
- `int` dan `int64` tetap dianggap berbeda walaupun ukurannya sama di platform 64 bit.
- Literal desimal seperti `3.14` menjadi `float64` jika tipenya tidak ditentukan.
- Kode sumber Go menggunakan UTF-8.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| JSON | Perlu perhatian | Angka yang dibaca ke tipe `any` menjadi `float64` secara bawaan |
| JavaScript | Perlu perhatian | Integer di atas 2^53 - 1 dapat kehilangan presisi |
| PostgreSQL | Didukung lewat driver | `BIGINT` cocok dengan `int64`, `BOOLEAN` dengan `bool` |
| C melalui cgo | Perlu konversi | Tipe seperti `C.int` tidak identik dengan tipe Go |
| Platform 32 dan 64 bit | Didukung | Gunakan `int64` bila ukuran harus konsisten |

## Reference

- MITRE. (n.d.). *CWE-190: Integer overflow or wraparound*. https://cwe.mitre.org/data/definitions/190.html
- Pike, R. (2013, October 23). *Strings, bytes, runes and characters in Go*. The Go Blog. https://go.dev/blog/strings
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go data types*. https://www.w3schools.com/go/go_data_types.php
