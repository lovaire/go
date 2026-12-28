---
date: 2026-12-28T09:00:00+07:00
title: "Go Comments"
group: "Go"
sorts: 1
terms: "programing"
owner: your name
description: "Cara menulis komentar di Go"
---

## General

Komentar itu tulisan di dalam kode yang dilewati saat program dijalankan. Jadi mau ditulis sepanjang apa pun, hasil programnya tetap sama. Biasanya dipakai buat kasih penjelasan supaya kodenya gampang dibaca lagi nanti, baik oleh kita sendiri maupun orang lain.

Go punya dua cara menulis komentar. Kalau cuma satu baris, pakai `//`. Semua tulisan setelah tanda itu sampai ujung baris tidak akan dijalankan. Kalau penjelasannya panjang, bisa pakai `/*` di awal dan `*/` di akhir.

Komentar juga sering dipakai waktu mencoba kode. Baris yang belum mau dijalankan tinggal diberi `//` di depannya, jadi tidak perlu dihapus.

## Attribute

- `//` untuk komentar satu baris
- `/* */` untuk komentar lebih dari satu baris

## Example

### code snipet 1

Contoh dari W3Schools, komentar di ujung baris kode.

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello World!") // This is a comment
}
```

### code snipet 2

Komentar ditaruh di atas kode.

```go
package main

import "fmt"

func main() {
	// menampilkan nama kampus
	fmt.Println("Kampus Merdeka")
}
```

### code snipet 3

Komentar lebih dari satu baris.

```go
package main

import "fmt"

func main() {
	/* Program ini cuma menampilkan
	   ucapan selamat datang
	   ke layar */
	fmt.Println("Selamat datang")
}
```

### code snipet 4

Mematikan satu baris kode dengan komentar.

```go
package main

import "fmt"

func main() {
	fmt.Println("Baris ini muncul")
	// fmt.Println("Baris ini tidak muncul")
}
```

### code snipet 5

Komentar untuk menjelaskan fungsi.

```go
package main

import "fmt"

// tambah menjumlahkan dua angka
func tambah(a, b int) int {
	return a + b
}

func main() {
	fmt.Println(tambah(3, 4)) // 7
}
```

## Security and Privacy

Halaman W3Schools tidak membahas keamanan komentar. Yang perlu diingat, komentar tetap bisa dibaca siapa saja yang membuka file kodenya. Jadi jangan menaruh password, token, atau data pribadi di situ.

## Technical Summary

Komentar diabaikan oleh compiler, jadi tidak membuat program lebih lambat. Untuk catatan pendek biasanya dipakai `//`, sedangkan `/* */` untuk catatan yang panjang.

## Spesifications

- Komentar `//` selesai di akhir baris
- Komentar `/* */` selesai saat bertemu `*/` yang pertama
- Komentar tidak bisa dimulai dari dalam string

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Java, C, JavaScript | Tanda komentarnya sama, `//` dan `/* */` |
| Python | Berbeda, Python memakai `#` |
| HTML | Berbeda, HTML memakai `<!-- -->` |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go comments*. https://www.w3schools.com/go/go_comments.php
