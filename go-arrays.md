---
date: 2026-12-28T09:00:00+07:00
title: "Go Arrays"
group: "Go"
sorts: 6
terms: "programing"
owner: your name
description: "Penjelasan array pada bahasa Go, mencakup deklarasi, akses elemen, penyalinan, dan perbandingan"
---

## General

Array adalah kumpulan nilai bertipe sama dengan jumlah elemen tetap. Array cocok digunakan ketika jumlah data sudah pasti, misalnya 7 hari dalam seminggu atau 32 byte hasil hash SHA-256.

Panjang array adalah bagian dari tipenya. Karena itu, `[3]int` dan `[5]int` adalah dua tipe berbeda dan tidak dapat saling diisi.

Array di Go bersifat value type. Saat array disalin ke variabel lain atau dikirim ke fungsi, seluruh elemennya ikut disalin. Untuk data yang jumlahnya berubah, slice lebih sesuai.

## Attribute

- **`[n]T`**: Tipe array dengan `n` elemen bertipe `T`.
- **`[...]T{}`**: Panjang array dihitung compiler dari nilai yang diberikan.
- **Indeks**: Posisi elemen, dimulai dari 0.
- **`len()`**: Mengembalikan jumlah elemen.
- **`range`**: Digunakan untuk menelusuri elemen.

## Example

### code snipet 1

Deklarasi array.

```go
package main

import "fmt"

func main() {
	var angka [3]int
	buah := [3]string{"apel", "jeruk", "mangga"}
	fmt.Println(angka) // [0 0 0]
	fmt.Println(buah)  // [apel jeruk mangga]
}
```

### code snipet 2

Panjang otomatis dan pengisian indeks tertentu.

```go
package main

import "fmt"

func main() {
	a := [...]int{4, 5, 6, 7}
	b := [5]int{1: 10, 2: 40}
	fmt.Println(len(a)) // 4
	fmt.Println(b)      // [0 10 40 0 0]
}
```

### code snipet 3

Membaca dan mengubah elemen.

```go
package main

import "fmt"

func main() {
	harga := [3]int{10000, 20000, 30000}
	harga[2] = 35000
	fmt.Println(harga[0], harga[2]) // 10000 35000
}
```

### code snipet 4

Array disalin sebagai nilai dan dapat dibandingkan.

```go
package main

import "fmt"

func main() {
	asli := [3]int{1, 2, 3}
	salinan := asli
	fmt.Println(asli == salinan) // true

	salinan[0] = 99
	fmt.Println(asli, salinan)   // [1 2 3] [99 2 3]
	fmt.Println(asli == salinan) // false
}
```

### code snipet 5

Menelusuri array dua dimensi.

```go
package main

import "fmt"

func main() {
	matriks := [2][3]int{
		{1, 2, 3},
		{4, 5, 6},
	}
	for i, baris := range matriks {
		fmt.Println("baris", i, baris)
	}
}
```

Output:

```text
baris 0 [1 2 3]
baris 1 [4 5 6]
```

## Security and Privacy

- Go memeriksa batas indeks. Akses di luar batas saat runtime menyebabkan panic, bukan pembacaan memori sembarang.
- Validasi indeks dari input pengguna karena panic yang tidak ditangani dapat menghentikan program.
- Untuk membandingkan token atau hash rahasia, gunakan `subtle.ConstantTimeCompare` dari package `crypto/subtle`, bukan `==`.
- Karena array disalin sebagai nilai, data sensitif di dalamnya dapat memiliki beberapa salinan di memori.

## Technical Summary

Elemen array tersimpan berurutan di memori. Akses melalui indeks memiliki kompleksitas O(1), sedangkan penyalinan seluruh array O(n). Untuk array besar, mengirim pointer seperti `*[1000]int` atau slice dapat menghindari penyalinan.

## Spesifications

- Panjang harus berupa konstanta non-negatif yang dapat dinyatakan sebagai `int`.
- Elemen yang tidak diisi memakai zero value.
- Indeks konstan di luar batas menghasilkan error kompilasi.
- Array dapat dibandingkan dengan `==` jika tipe elemennya dapat dibandingkan.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| Slice Go | Didukung | `arr[:]` membuat slice yang menunjuk ke array yang sama |
| Konversi slice ke array | Go 1.20 ke atas | Contohnya `[3]int(s)`, panic jika panjang slice kurang |
| Map Go | Didukung | Array dapat menjadi key bila elemennya dapat dibandingkan |
| JSON | Didukung | Diubah menjadi JSON array |
| `crypto/sha256` | Didukung | `Sum256` mengembalikan `[32]byte` |
| Array di C | Berbeda | Array C tidak memeriksa batas indeks secara otomatis |

## Reference

- MITRE. (n.d.). *CWE-129: Improper validation of array index*. https://cwe.mitre.org/data/definitions/129.html
- The Go Authors. (n.d.). *Effective Go*. https://go.dev/doc/effective_go
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go arrays*. https://www.w3schools.com/go/go_arrays.php
