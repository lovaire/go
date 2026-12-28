---
date: 2026-12-28T09:00:00+07:00
title: "Go Operators"
group: "Go"
sorts: 8
terms: "programing"
owner: your name
description: "Penjelasan operator pada bahasa Go, meliputi aritmatika, penugasan, perbandingan, logika, dan bitwise"
---

## General

Operator adalah simbol untuk melakukan operasi pada satu atau lebih nilai. Nilai yang dioperasikan disebut operand. Pada `a + b`, simbol `+` adalah operator, sedangkan `a` dan `b` adalah operand.

Operator Go dapat dikelompokkan menjadi aritmatika, penugasan, perbandingan, logika, dan bitwise. Sebagian besar operasi mengharuskan kedua operand memiliki tipe yang sama.

Go sengaja menjaga jumlah operatornya tetap sederhana. Tidak ada operator ternary `?:`, operator pangkat, maupun operator overloading.

## Attribute

| Kelompok | Operator |
| --- | --- |
| Aritmatika | `+` `-` `*` `/` `%` |
| Penugasan | `=` `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` `&^=` |
| Perbandingan | `==` `!=` `<` `<=` `>` `>=` |
| Logika | `&&` `\|\|` `!` |
| Bitwise | `&` `\|` `^` `&^` `<<` `>>` |
| Pernyataan increment dan decrement | `++` `--` |
| Pointer dan channel | `&` `*` `<-` |

## Example

### code snipet 1

Operator aritmatika.

```go
package main

import "fmt"

func main() {
	a, b := 17, 5
	fmt.Println(a+b, a-b, a*b)     // 22 12 85
	fmt.Println(a/b, a%b)          // 3 2
	fmt.Println(float64(a) / 5)    // 3.4
}
```

### code snipet 2

Operator penugasan.

```go
package main

import "fmt"

func main() {
	x := 10
	x += 5 // 15
	x -= 3 // 12
	x *= 2 // 24
	x /= 4 // 6
	x++    // 7
	fmt.Println(x) // 7
}
```

### code snipet 3

Operator perbandingan.

```go
package main

import "fmt"

func main() {
	nilai, batas := 78, 75
	fmt.Println(nilai >= batas)     // true
	fmt.Println(nilai == batas)     // false
	fmt.Println("apel" < "mangga")  // true
}
```

### code snipet 4

Operator logika dan short-circuit.

```go
package main

import "fmt"

func main() {
	total, jumlah := 100, 0
	// total/jumlah tidak dievaluasi karena kondisi pertama false
	if jumlah != 0 && total/jumlah > 10 {
		fmt.Println("Rata-rata tinggi")
	} else {
		fmt.Println("Data tidak memenuhi syarat")
	}
}
```

### code snipet 5

Operator bitwise.

```go
package main

import "fmt"

func main() {
	a, b := 12, 10 // biner 1100 dan 1010
	fmt.Println(a & b)  // 8
	fmt.Println(a | b)  // 14
	fmt.Println(a ^ b)  // 6
	fmt.Println(a &^ b) // 4
	fmt.Println(a << 1) // 24
}
```

## Security and Privacy

- Pembagian integer dengan nol saat runtime menyebabkan panic. Periksa pembagi yang berasal dari input.
- Operasi `+`, `-`, dan `*` pada integer dapat overflow tanpa error.
- Jangan membandingkan token, signature, atau hash rahasia dengan `==`. Gunakan `hmac.Equal` atau `subtle.ConstantTimeCompare` untuk mengurangi risiko timing attack.
- Letakkan pemeriksaan `nil` di sisi kiri `&&`, misalnya `user != nil && user.Aktif`.

## Technical Summary

Pembagian integer memotong hasil ke arah nol, sehingga `-17 / 5` menghasilkan `-3` dan `-17 % 5` menghasilkan `-2`. Operator `++` dan `--` adalah pernyataan, bukan ekspresi, sehingga `y := x++` tidak valid.

Operator `&&` dan `||` bersifat short-circuit. Operand kanan hanya dievaluasi jika diperlukan.

## Spesifications

Prioritas operator biner dari yang tertinggi:

| Tingkat | Operator |
| --- | --- |
| 5 | `*` `/` `%` `<<` `>>` `&` `&^` |
| 4 | `+` `-` `\|` `^` |
| 3 | `==` `!=` `<` `<=` `>` `>=` |
| 2 | `&&` |
| 1 | `\|\|` |

Operator dengan tingkat yang sama dievaluasi dari kiri ke kanan. Operator unary memiliki prioritas tertinggi.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| C dan Java | Sebagian besar mirip | `++` di Go tidak dapat menjadi bagian dari ekspresi |
| JavaScript | Berbeda | Go tidak memiliki `===` dan operator ternary |
| Python | Berbeda untuk angka negatif | `-17 % 5` bernilai 3 di Python dan -2 di Go |
| Package `math` | Didukung | Gunakan `math.Pow` untuk perpangkatan `float64` |
| Fungsi `min` dan `max` | Go 1.21 ke atas | Tersedia sebagai fungsi bawaan |

## Reference

- The Go Authors. (n.d.). *subtle package*. https://pkg.go.dev/crypto/subtle
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go operators*. https://www.w3schools.com/go/go_operators.php
