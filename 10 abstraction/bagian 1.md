# Java Abstraction
## Pemrograman Berorientasi Objek

---

## Tujuan Pembelajaran

Setelah perkuliahan ini, mahasiswa mampu:

1. Memahami konsep abstraction dalam OOP
2. Membuat dan menggunakan **abstract class**
3. Membuat dan mengimplementasi **interface**
4. Membedakan kapan menggunakan abstract class vs interface

---

## Review: 4 Pilar OOP

| Pilar | Deskripsi |
|-------|-----------|
| **Encapsulation** | Menyembunyikan detail implementasi |
| **Inheritance** | Mewariskan properti & method ke subclass |
| **Polymorphism** | Satu method, banyak bentuk implementasi |
| **Abstraction** | Menyembunyikan kompleksitas, tampilkan yang penting ✅ |

---

## Review: Inheritance

```java
class Hewan {
    String nama;
    
    void makan() {
        System.out.println("Hewan makan");
    }
}

class Kucing extends Hewan {
    void makan() {
        System.out.println("Kucing makan ikan");
    }
}
```

**Masalah:** Apakah `Hewan` perlu di-instantiate langsung?

---

## Mengapa Butuh Abstraction?

**Situasi:**
- Class `Hewan` terlalu umum untuk dibuat objeknya
- Method `bersuara()` pasti berbeda tiap hewan
- Kita ingin **memaksa** subclass mengimplementasi method tertentu

**Solusi:**
- **Abstract Class** → Template dengan method yang belum lengkap
- **Interface** → Kontrak yang wajib dipenuhi

---

## Analogi Sederhana

| Konsep | Analogi |
|--------|---------|
| **Abstract Class** | Blueprint rumah (ada yang fix, ada yang bisa diubah) |
| **Interface** | Kontrak kerja (wajib dipenuhi semua poinnya) |

---

## Apa yang Akan Dipelajari?

```
┌─────────────────────────────────────┐
│           ABSTRACTION               │
├──────────────────┬──────────────────┤
│  Abstract Class  │    Interface     │
│  (20 menit)      │    (20 menit)    │
├──────────────────┴──────────────────┤
│   Perbandingan & Kapan Digunakan    │
│            (10 menit)               │
└─────────────────────────────────────┘
```

---