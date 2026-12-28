---
date: 2026-12-28T09:00:00+07:00
title: "Go Conditions"
group: "Go"
sorts: 9
terms: "programing"
owner: your name
description: "Penjelasan percabangan if, else if, dan else pada bahasa Go"
---

## General

Kondisi digunakan agar program dapat mengambil tindakan berbeda sesuai keadaan. Misalnya, program menampilkan "Lulus" jika nilai mencapai batas tertentu dan "Tidak lulus" jika sebaliknya.

Go menyediakan `if`, `else if`, dan `else`. Kondisinya harus menghasilkan nilai boolean. Angka atau string tidak otomatis dianggap benar atau salah seperti di beberapa bahasa lain.

Go juga mendukung pernyataan singkat sebelum kondisi. Bentuk ini sering dipakai untuk memeriksa error sekaligus membatasi ruang lingkup variabel.

## Attribute

- **`if`**: Menjalankan blok ketika kondisi bernilai `true`.
- **`else if`**: Memeriksa kondisi lain jika kondisi sebelumnya `false`.
- **`else`**: Dijalankan jika semua kondisi sebelumnya `false`.
- **Init statement**: Pernyataan singkat sebelum kondisi, dipisahkan dengan titik koma.
- **Operator kondisi**: Operator perbandingan dan logika seperti `==`, `>=`, `&&`, `||`, dan `!`.

## Example

### code snipet 1

Pernyataan `if`.

```go
package main

import "fmt"

func main() {
	stok := 3
	if stok < 5 {
		fmt.Println("Stok hampir habis")
	}
}
```

### code snipet 2

Pernyataan `if else`.

```go
package main

import "fmt"

func main() {
	umur := 16
	if umur >= 17 {
		fmt.Println("Boleh mendaftar")
	} else {
		fmt.Println("Belum cukup umur") // dijalankan
	}
}
```

### code snipet 3

Pernyataan `else if`.

```go
package main

import "fmt"

func main() {
	nilai := 82
	if nilai >= 85 {
		fmt.Println("A")
	} else if nilai >= 70 {
		fmt.Println("B") // dijalankan
	} else {
		fmt.Println("C")
	}
}
```

### code snipet 4

Nested `if`.

```go
package main

import "fmt"

func main() {
	login, admin := true, false
	if login {
		fmt.Println("Pengguna sudah login")
		if admin {
			fmt.Println("Akses panel admin")
		} else {
			fmt.Println("Akses halaman pengguna")
		}
	}
}
```

### code snipet 5

Init statement untuk memeriksa error.

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	if angka, err := strconv.Atoi("25"); err != nil {
		fmt.Println("Input tidak valid:", err)
	} else {
		fmt.Println("Hasil:", angka*2) // Hasil: 50
	}
}
```

## Security and Privacy

- Terapkan prinsip tolak secara bawaan. Berikan akses hanya jika syaratnya terpenuhi, lalu tolak semua kondisi lainnya.
- Periksa `err` sebelum memakai hasil fungsi. Mengabaikan error dapat membuat data yang tidak valid ikut diproses.
- Jangan menampilkan alasan penolakan terlalu rinci. Pesan "email atau password salah" lebih aman daripada menyebutkan bagian mana yang keliru.
- Uji nilai batas, misalnya tepat 17 pada `umur >= 17`, karena kesalahan `>` dan `>=` mudah terlewat.

## Technical Summary

Kondisi diperiksa dari atas ke bawah dan hanya blok pertama yang cocok yang dijalankan. Karena itu, urutan kondisi pada rentang nilai berpengaruh terhadap hasil.

Nested `if` yang terlalu dalam sulit dibaca. Kode Go umumnya menangani kasus gagal lebih dulu dengan `return`, sehingga alur utama tetap berada di tingkat indentasi terluar. Untuk banyak kemungkinan dari satu nilai, `switch` biasanya lebih rapi.

## Spesifications

- Kondisi wajib berupa ekspresi boolean.
- Tanda kurung biasa di sekitar kondisi tidak diperlukan.
- Kurung kurawal wajib ditulis walaupun isi blok hanya satu baris.
- `else` harus berada di baris yang sama dengan kurung kurawal penutup sebelumnya.
- Variabel dari init statement hanya berlaku di dalam rangkaian `if` dan `else` tersebut.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| Package `errors` | Didukung | `errors.Is` dan `errors.As` sering dipakai sebagai kondisi |
| Map Go | Didukung | Pola `if v, ok := m[key]; ok` memeriksa keberadaan key |
| JavaScript dan Python | Berbeda | Go tidak mengenal nilai truthy dan falsy |
| C dan Java | Sintaks mirip | Go tidak memerlukan tanda kurung, tetapi mewajibkan kurung kurawal |
| Operator ternary | Tidak tersedia | Gunakan `if else` |

## Reference

- The Go Authors. (n.d.). *Effective Go*. https://go.dev/doc/effective_go
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go conditions*. https://www.w3schools.com/go/go_conditions.php
- W3Schools. (n.d.). *Go if statement*. https://www.w3schools.com/go/go_if_statement.php
