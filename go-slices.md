---
date: 2026-12-28T09:00:00+07:00
title: "Go Slices"
group: "Go"
sorts: 7
terms: "programing"
owner: your name
description: "Penjelasan slice pada bahasa Go, mencakup panjang, kapasitas, append, copy, dan berbagi array dasar"
---

## General

Slice adalah kumpulan nilai bertipe sama yang panjangnya dapat berubah. Slice lebih sering digunakan daripada array karena lebih fleksibel untuk data yang jumlahnya belum pasti.

Slice tidak menyimpan elemen secara langsung. Slice menunjuk ke sebuah array di belakangnya dan mencatat panjang serta kapasitas. Karena itu, dua slice bisa menunjuk ke data yang sama, dan perubahan melalui satu slice dapat terlihat di slice lain.

Memahami hubungan ini penting karena banyak bug pada slice berasal dari dua slice yang tidak disadari berbagi array.

## Attribute

- **`[]T`**: Tipe slice dengan elemen bertipe `T`.
- **`len()`**: Jumlah elemen yang sedang digunakan.
- **`cap()`**: Kapasitas, dihitung dari elemen pertama slice sampai akhir array dasarnya.
- **`make([]T, len, cap)`**: Membuat slice dengan panjang dan kapasitas tertentu.
- **`append()`**: Menambahkan elemen dan mengembalikan slice hasil.
- **`copy()`**: Menyalin elemen antar slice.
- **`s[a:b]`**: Mengambil elemen dari indeks `a` sampai sebelum `b`.

## Example

### code snipet 1

Membuat slice dengan literal.

```go
package main

import "fmt"

func main() {
	bahasa := []string{"Go", "Python", "Rust"}
	fmt.Println(bahasa, len(bahasa), cap(bahasa)) // [Go Python Rust] 3 3
}
```

### code snipet 2

Membuat slice dari array.

```go
package main

import "fmt"

func main() {
	arr := [6]int{10, 11, 12, 13, 14, 15}
	s := arr[2:4]
	fmt.Println(s, len(s), cap(s)) // [12 13] 2 4
}
```

### code snipet 3

Menggunakan `make` dan `append`.

```go
package main

import "fmt"

func main() {
	nilai := make([]int, 0, 5)
	nilai = append(nilai, 80, 90, 75)
	fmt.Println(nilai, len(nilai), cap(nilai)) // [80 90 75] 3 5
}
```

### code snipet 4

Menyalin slice agar datanya terpisah.

```go
package main

import "fmt"

func main() {
	asli := []int{1, 2, 3}
	salinan := make([]int, len(asli))
	copy(salinan, asli)

	salinan[0] = 100
	fmt.Println(asli, salinan) // [1 2 3] [100 2 3]
}
```

### code snipet 5

Efek berbagi array dan cara membatasi kapasitas.

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3, 4, 5}

	b := a[:2]
	b = append(b, 99)
	fmt.Println(a) // [1 2 99 4 5], isi a ikut berubah

	c := a[:2:2] // kapasitas dibatasi menjadi 2
	c = append(c, 77)
	fmt.Println(a) // [1 2 99 4 5], isi a tidak berubah
	fmt.Println(c) // [1 2 77]
}
```

## Security and Privacy

- Slice yang berbagi array dapat membuka atau mengubah data yang tidak dimaksudkan. Gunakan `copy` atau `slices.Clone` saat meneruskan data ke bagian lain.
- Batasi ukuran dari input pengguna sebelum memanggil `make`. Nilai terlalu besar dapat menghabiskan memori.
- Slice kecil dari data besar menahan seluruh array di memori. Salin bagian yang dibutuhkan bila datanya disimpan lama.
- Penulisan atau `append` bersamaan pada slice yang sama dari beberapa goroutine tidak aman tanpa sinkronisasi.

## Technical Summary

Jika kapasitas masih cukup, `append` memakai array yang sama. Jika tidak cukup, Go mengalokasikan array baru dan menyalin elemen. Karena itu, hasil `append` harus disimpan kembali, misalnya `s = append(s, x)`.

Menentukan kapasitas awal dengan `make` dapat mengurangi alokasi ulang jika jumlah data sudah bisa diperkirakan. Pola pertumbuhan kapasitas adalah detail implementasi dan sebaiknya tidak dijadikan dasar logika program.

## Spesifications

- Zero value slice adalah `nil`, dengan panjang dan kapasitas 0.
- `append` dapat dipakai langsung pada slice `nil`.
- Slice hanya dapat dibandingkan dengan `nil` menggunakan `==`.
- Slice tidak dapat menjadi key pada map.
- Akses indeks di luar panjang slice menyebabkan panic.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| Package `slices` | Go 1.21 ke atas | Menyediakan `Sort`, `Contains`, `Equal`, `Clone`, dan lainnya |
| Fungsi `clear` | Go 1.21 ke atas | Mengubah semua elemen menjadi zero value tanpa mengubah panjang |
| `encoding/json` | Didukung | Slice `nil` menjadi `null`, slice kosong menjadi `[]` |
| `[]byte` pada JSON | Didukung | Dikodekan sebagai string Base64 |
| List di Python | Berbeda | Slicing list Python membuat salinan, sedangkan slice Go berbagi array |

## Reference

- Gerrand, A. (2011, January 5). *Go slices: Usage and internals*. The Go Blog. https://go.dev/blog/slices-intro
- The Go Authors. (n.d.). *slices package*. https://pkg.go.dev/slices
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go slices*. https://www.w3schools.com/go/go_slices.php
