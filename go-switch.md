---
date: 2026-12-28T09:00:00+07:00
title: "Go Switch"
group: "Go"
sorts: 10
terms: "programing"
owner: your name
description: "Penjelasan percabangan switch pada bahasa Go, termasuk multi-case, fallthrough, dan type switch"
---

## General

`switch` digunakan untuk memilih satu blok kode dari beberapa kemungkinan. Penulisannya sering lebih mudah dibaca daripada rangkaian `if else` yang panjang, terutama ketika semua kondisi memeriksa nilai yang sama.

Di Go, program otomatis keluar dari `switch` setelah menjalankan case yang cocok. Karena itu, `break` tidak perlu ditulis di setiap case seperti pada C atau Java.

Go memiliki dua jenis switch. Expression switch membandingkan nilai, sedangkan type switch memeriksa tipe dari nilai interface.

## Attribute

- **`switch`**: Memulai percabangan.
- **`case`**: Nilai atau kondisi yang dicocokkan.
- **`default`**: Dijalankan jika tidak ada case yang cocok. Bersifat opsional.
- **`fallthrough`**: Melanjutkan ke isi case berikutnya tanpa memeriksa kondisinya.
- **`break`**: Keluar dari switch lebih awal.
- **`.(type)`**: Digunakan khusus pada type switch.

## Example

### code snipet 1

Single-case.

```go
package main

import "fmt"

func main() {
	hari := 3
	switch hari {
	case 1:
		fmt.Println("Senin")
	case 2:
		fmt.Println("Selasa")
	case 3:
		fmt.Println("Rabu") // dijalankan
	default:
		fmt.Println("Hari lain")
	}
}
```

### code snipet 2

Multi-case.

```go
package main

import "fmt"

func main() {
	hari := "Sabtu"
	switch hari {
	case "Sabtu", "Minggu":
		fmt.Println("Akhir pekan") // dijalankan
	default:
		fmt.Println("Hari kerja")
	}
}
```

### code snipet 3

Switch tanpa ekspresi.

```go
package main

import "fmt"

func main() {
	suhu := 31
	switch {
	case suhu < 20:
		fmt.Println("Dingin")
	case suhu < 30:
		fmt.Println("Normal")
	default:
		fmt.Println("Panas") // dijalankan
	}
}
```

### code snipet 4

Menggunakan `fallthrough`.

```go
package main

import "fmt"

func main() {
	level := 2
	switch level {
	case 3:
		fmt.Println("Akses hapus")
		fallthrough
	case 2:
		fmt.Println("Akses ubah")
		fallthrough
	case 1:
		fmt.Println("Akses baca")
	}
}
```

Output:

```text
Akses ubah
Akses baca
```

### code snipet 5

Type switch.

```go
package main

import "fmt"

func jelaskan(nilai any) {
	switch v := nilai.(type) {
	case int:
		fmt.Println("integer:", v)
	case string:
		fmt.Println("string:", v)
	default:
		fmt.Printf("tipe lain: %T\n", v)
	}
}

func main() {
	jelaskan(10)   // integer: 10
	jelaskan("Go") // string: Go
	jelaskan(true) // tipe lain: bool
}
```

## Security and Privacy

- Gunakan `default` untuk menangani nilai yang tidak dikenal. Pada pemeriksaan hak akses, `default` sebaiknya menolak permintaan.
- Hati-hati memakai `fallthrough` pada logika izin karena case berikutnya dijalankan tanpa pemeriksaan.
- Saat menambah status atau peran baru, periksa semua `switch` terkait. Compiler Go tidak mewajibkan semua kemungkinan ditangani.
- Jangan menampilkan nilai mentah dari pengguna pada pesan `default` jika nilainya bisa bersifat sensitif.

## Technical Summary

Case dievaluasi dari atas ke bawah dan dari kiri ke kanan, lalu berhenti pada kecocokan pertama. Posisi `default` tidak memengaruhi hasil karena hanya dijalankan jika tidak ada case yang cocok.

Jika `switch` berada di dalam loop, `break` hanya keluar dari `switch`. Gunakan label untuk keluar dari loop di luarnya.

## Spesifications

- Nilai case harus dapat dibandingkan dengan nilai pada `switch`.
- Case tidak harus berupa konstanta.
- Switch tanpa ekspresi setara dengan `switch true`.
- `fallthrough` tidak dapat dipakai pada case terakhir dan tidak diizinkan dalam type switch.
- Hanya boleh ada satu `default` dalam satu switch.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| `any` | Go 1.18 ke atas | Alias `interface{}`, sering dipakai pada type switch |
| Konstanta `iota` | Didukung | Cocok untuk memeriksa status atau peran |
| Linter `exhaustive` | Alat pihak ketiga | Memeriksa kelengkapan case pada konstanta mirip enum |
| C, Java, dan JavaScript | Berbeda | Switch klasik di sana memerlukan `break`, sedangkan Go berhenti otomatis |
| `match` di Python | Tidak setara | Go tidak mendukung structural pattern matching |

## Reference

- MITRE. (n.d.). *CWE-478: Missing default case in multiple condition expression*. https://cwe.mitre.org/data/definitions/478.html
- The Go Authors. (n.d.). *Effective Go*. https://go.dev/doc/effective_go
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go switch*. https://www.w3schools.com/go/go_switch.php
- W3Schools. (n.d.). *Go multi-case switch*. https://www.w3schools.com/go/go_switch_multi.php
