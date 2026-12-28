---
date: 2026-12-28T09:00:00+07:00
title: "Go Comments"
group: "Go"
sorts: 1
terms: "programing"
owner: your name
description: "Penjelasan komentar pada bahasa Go, mulai dari komentar satu baris, multi baris, doc comment, sampai directive"
---

## General

Komentar adalah teks di dalam kode sumber yang tidak dijalankan sebagai instruksi program. Komentar dipakai untuk menjelaskan maksud kode, mencatat alasan sebuah keputusan, atau menonaktifkan baris kode sementara saat pengujian.

Go memiliki dua bentuk komentar. Komentar satu baris diawali `//` dan berakhir di ujung baris. Komentar umum diawali `/*` dan ditutup `*/`, sehingga bisa mencakup beberapa baris.

Komentar di Go juga punya fungsi lebih dari sekadar catatan. Komentar yang ditulis tepat di atas deklarasi package, fungsi, tipe, variabel, atau konstanta dibaca oleh `go doc` sebagai dokumentasi.

## Attribute

- **`//`**: Komentar satu baris.
- **`/* */`**: Komentar yang dapat mencakup beberapa baris.
- **Doc comment**: Komentar tepat di atas deklarasi, tanpa baris kosong di antaranya.
- **`//go:`**: Awalan directive untuk toolchain Go, ditulis tanpa spasi setelah `//`.
- **`Deprecated:`**: Awalan paragraf dalam doc comment untuk menandai bagian yang tidak lagi disarankan.

## Example

### code snipet 1

Komentar satu baris.

```go
package main

import "fmt"

func main() {
	// Menampilkan sapaan ke layar
	fmt.Println("Hello World!")
}
```

### code snipet 2

Komentar multi baris.

```go
package main

import "fmt"

func main() {
	/* Kode di bawah ini menampilkan
	   sapaan ke layar sebagai contoh
	   penggunaan komentar multi baris */
	fmt.Println("Belajar Go")
}
```

### code snipet 3

Komentar di akhir baris dan komentar untuk menonaktifkan kode.

```go
package main

import "fmt"

func main() {
	fmt.Println("Baris ini dijalankan") // komentar di akhir baris
	// fmt.Println("Baris ini tidak dijalankan")
}
```

### code snipet 4

Doc comment yang dapat dibaca oleh `go doc`.

```go
package main

import "fmt"

// Tambah mengembalikan hasil penjumlahan a dan b.
func Tambah(a, b int) int {
	return a + b
}

func main() {
	fmt.Println(Tambah(3, 4)) // 7
}
```

### code snipet 5

Komentar sebagai build constraint. File ini tidak ikut dikompilasi jika build memakai `-tags production`.

```go
//go:build !production

package main

import "fmt"

func main() {
	fmt.Println("Mode non-production")
}
```

## Security and Privacy

- Jangan menulis password, token, API key, atau data pribadi di komentar. Isinya tetap terbaca oleh siapa pun yang memiliki akses ke repository.
- Menghapus rahasia dari komentar pada commit terbaru tidak menghapusnya dari riwayat Git. Rahasia yang telanjur masuk perlu diganti.
- Hindari mencatat detail celah keamanan yang belum diperbaiki di kode yang bersifat publik.

## Technical Summary

Komentar tidak menghasilkan instruksi program, sehingga tidak memengaruhi performa saat dijalankan. Pengecualiannya adalah directive seperti `//go:build` dan `//go:embed`, yang memengaruhi proses build. Komentar umum tidak bisa ditulis bersarang karena komentar berakhir pada `*/` pertama yang ditemukan.

## Spesifications

- Komentar tidak dapat dimulai di dalam literal string, literal rune, atau komentar lain.
- Komentar umum tanpa baris baru diperlakukan seperti spasi.
- Komentar lainnya diperlakukan seperti baris baru.
- Doc comment lazimnya diawali nama elemen yang dijelaskan.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| `go doc` dan pkg.go.dev | Didukung | Membaca doc comment sebagai dokumentasi |
| `gofmt` | Didukung | Merapikan format doc comment sejak Go 1.19 |
| `//go:build` | Go 1.17 ke atas | Menggantikan format lama `// +build` |
| C, Java, JavaScript | Sintaks serupa | Sama-sama memakai `//` dan `/* */` |
| Python | Berbeda | Python memakai `#` |

## Reference

- MITRE. (n.d.). *CWE-615: Inclusion of sensitive information in source code comments*. https://cwe.mitre.org/data/definitions/615.html
- The Go Authors. (n.d.). *Go doc comments*. https://go.dev/doc/comment
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go comments*. https://www.w3schools.com/go/go_comments.php
