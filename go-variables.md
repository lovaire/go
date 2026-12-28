---
date: 2026-12-28T09:00:00+07:00
title: "Go Variables"
group: "Go"
sorts: 2
terms: "programing"
owner: your name
description: "Cara membuat dan memakai variabel di Go"
---

## General

Variabel gampangnya adalah wadah buat menyimpan data. Isinya bisa macam-macam, misalnya angka bulat (`int`), angka desimal (`float32`), teks (`string`), atau nilai benar dan salah (`bool`).

Ada dua cara membuat variabel di Go. Yang pertama pakai kata `var`, lalu diikuti nama dan tipenya. Yang kedua pakai tanda `:=`, dan ini lebih singkat karena tipenya ditentukan sendiri oleh Go dari nilai yang kita isi.

Bedanya, `var` bisa dipakai di dalam atau di luar fungsi, dan nilainya boleh diisi belakangan. Kalau `:=` cuma bisa dipakai di dalam fungsi dan harus langsung ada nilainya.

Variabel yang belum diisi juga tidak benar-benar kosong. Go memberi nilai bawaan sesuai tipenya, contohnya `0` untuk `int` dan `false` untuk `bool`.

## Attribute

- `var` untuk membuat variabel
- `:=` untuk membuat variabel dengan cara singkat
- `int`, `float32`, `string`, `bool` sebagai contoh tipe data

## Example

### code snipet 1

Contoh dari W3Schools, variabel dibuat dulu baru diisi.

```go
package main

import "fmt"

func main() {
	var student1 string
	student1 = "John"
	fmt.Println(student1)
}
```

### code snipet 2

Membuat variabel dengan `var` dan `:=`.

```go
package main

import "fmt"

func main() {
	var nama string = "Rani"
	var jurusan = "Informatika"
	semester := 3

	fmt.Println(nama)
	fmt.Println(jurusan)
	fmt.Println(semester)
}
```

### code snipet 3

Melihat nilai bawaan variabel.

```go
package main

import "fmt"

func main() {
	var nilai int
	var lulus bool

	fmt.Println(nilai) // 0
	fmt.Println(lulus) // false
}
```

### code snipet 4

Variabel di luar fungsi.

```go
package main

import "fmt"

var kampus = "Kampus A"

func main() {
	fmt.Println(kampus)
}
```

### code snipet 5

Membuat dua variabel sekaligus.

```go
package main

import "fmt"

func main() {
	var panjang, lebar int = 8, 5
	luas := panjang * lebar

	fmt.Println("Luas:", luas) // Luas: 40
}
```

## Security and Privacy

Bagian ini tidak ada di halaman W3Schools. Secara umum, data rahasia seperti password sebaiknya tidak ditulis langsung sebagai isi variabel, karena akan ikut tersimpan di file kode.

## Technical Summary

Tipe variabel tidak bisa berubah setelah dibuat. Variabel yang awalnya `int` tidak bisa diisi teks. Selain itu, variabel di dalam fungsi yang sudah dibuat tapi tidak dipakai akan membuat program gagal dikompilasi.

## Spesifications

- Pada `var`, tipe atau nilainya harus ditulis, boleh juga dua-duanya
- Tanda `:=` wajib langsung diberi nilai
- Nama variabel tidak boleh diawali angka
- Huruf besar dan kecil dianggap berbeda

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Java | Sama-sama punya tipe tetap, tapi di Java tipenya ditulis sebelum nama |
| Python | Tidak perlu `var`, dan isi variabelnya boleh ganti tipe |
| JavaScript | Memakai `let`, `const`, atau `var` |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go variables*. https://www.w3schools.com/go/go_variables.php
- W3Schools. (n.d.). *Go variable naming rules*. https://www.w3schools.com/go/go_variable_naming_rules.php
