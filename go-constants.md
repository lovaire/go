---
date: 2026-12-28T09:00:00+07:00
title: "Go Constants"
group: "Go"
sorts: 3
terms: "programing"
owner: your name
description: "Penjelasan konstanta pada bahasa Go, termasuk konstanta bertipe, tanpa tipe, dan iota"
---

## General

Konstanta adalah nilai tetap yang tidak dapat diubah setelah dideklarasikan. Konstanta cocok untuk nilai yang memang tidak berubah selama program berjalan, seperti nilai pi, batas percobaan login, atau kode status.

Konstanta dibuat dengan kata kunci `const` dan nilainya harus sudah dapat ditentukan saat kompilasi. Hasil pemanggilan fungsi biasa, seperti `time.Now()`, tidak dapat dijadikan konstanta.

Go membedakan konstanta bertipe dan tanpa tipe. Konstanta tanpa tipe lebih fleksibel karena menyesuaikan tipe pada tempat ia digunakan.

## Attribute

- **`const`**: Kata kunci deklarasi konstanta.
- **Typed constant**: Konstanta dengan tipe yang disebutkan, misalnya `const Maks int = 5`.
- **Untyped constant**: Konstanta tanpa tipe eksplisit, misalnya `const Pi = 3.14`.
- **`iota`**: Penghitung bawaan dalam blok `const`, dimulai dari 0.
- **Blok `const ( )`**: Pengelompokan beberapa konstanta.

## Example

### code snipet 1

Konstanta tanpa tipe.

```go
package main

import "fmt"

const Pi = 3.14

func main() {
	jariJari := 10.0
	fmt.Printf("%.2f\n", Pi*jariJari*jariJari) // 314.00
}
```

### code snipet 2

Konstanta bertipe.

```go
package main

import (
	"fmt"
	"time"
)

const BatasWaktu time.Duration = 5 * time.Second

func main() {
	fmt.Println(BatasWaktu) // 5s
}
```

### code snipet 3

Mengelompokkan konstanta.

```go
package main

import "fmt"

const (
	NamaAplikasi = "Katalog"
	Versi        = "1.0.0"
	MaksLogin    = 3
)

func main() {
	fmt.Println(NamaAplikasi, Versi, MaksLogin) // Katalog 1.0.0 3
}
```

### code snipet 4

Nilai berurutan dengan `iota`.

```go
package main

import "fmt"

type Status int

const (
	Draf Status = iota
	Ditinjau
	Terbit
)

func main() {
	fmt.Println(Draf, Ditinjau, Terbit) // 0 1 2
}
```

### code snipet 5

Konstanta tanpa tipe dapat melampaui ukuran `int` selama hasil akhirnya muat.

```go
package main

import "fmt"

const Besar = 1 << 100

func main() {
	fmt.Println(Besar >> 98) // 4
}
```

## Security and Privacy

- Jangan menyimpan password atau API key sebagai konstanta. Nilai string yang dipakai program dapat diekstrak dari file binary.
- Konstanta aman dibaca banyak goroutine karena nilainya tidak bisa berubah.
- Menyimpan batas keamanan, misalnya jumlah maksimal percobaan login, sebagai konstanta mencegah perubahan tidak sengaja saat runtime.

## Technical Summary

Konstanta dievaluasi saat kompilasi. Karena bukan variabel, konstanta tidak memiliki alamat memori yang bisa diambil dengan `&`. Berbeda dari variabel lokal, konstanta yang tidak dipakai tidak menyebabkan error kompilasi.

Urutan `iota` bergantung pada posisi baris. Jika nilainya disimpan ke database, menyisipkan konstanta di tengah blok akan menggeser arti data lama.

## Spesifications

- Tipe yang diizinkan adalah boolean, rune, integer, floating-point, complex, dan string.
- Array, slice, map, dan struct tidak dapat menjadi konstanta.
- Konstanta wajib diberi nilai saat dideklarasikan, kecuali baris lanjutan dalam blok `const` yang mengulang ekspresi sebelumnya.
- Operator `:=` tidak dapat dipakai untuk konstanta.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| Package `math` | Didukung | Menyediakan konstanta seperti `math.Pi` dan `math.MaxInt64` |
| Package `time` | Didukung | Konstanta tanpa tipe dapat langsung dikalikan `time.Second` |
| Tool `stringer` | Didukung | Membuat method `String()` untuk konstanta bertipe integer |
| Java `enum` | Tidak setara | `iota` hanya menghasilkan angka dan tidak membatasi nilai yang sah |
| JavaScript `const` | Berbeda konsep | Di JavaScript, isi objek `const` masih dapat diubah |

## Reference

- MITRE. (n.d.). *CWE-798: Use of hard-coded credentials*. https://cwe.mitre.org/data/definitions/798.html
- Pike, R. (2014, August 25). *Constants*. The Go Blog. https://go.dev/blog/constants
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go constants*. https://www.w3schools.com/go/go_constants.php
