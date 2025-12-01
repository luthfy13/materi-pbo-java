# Konsep Abstraction
## Fondasi Teori

---

## Apa itu Abstraction?

**Abstraction** adalah proses **mendefinisikan karakteristik esensial** suatu objek tanpa menyertakan detail implementasinya.

> "Tentukan **APA** yang harus dilakukan, biarkan subclass menentukan **BAGAIMANA** melakukannya."

---

## Inti dari Abstraction

```
┌─────────────────────────────────────────────┐
│              ABSTRACTION                    │
├─────────────────────────────────────────────┤
│                                             │
│   Mendefinisikan KONTRAK/BLUEPRINT          │
│                                             │
│   ┌─────────────────────────────────────┐   │
│   │  abstract void bersuara();          │   │
│   │                                     │   │
│   │  → APA: Hewan harus bisa bersuara   │   │
│   │  → BAGAIMANA: Belum ditentukan      │   │
│   └─────────────────────────────────────┘   │
│                                             │
│   Subclass yang WAJIB mengisi caranya!      │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Abstract Method = Kunci Abstraction

**Abstract method** adalah method yang:
- Hanya **deklarasi** (nama + parameter + return type)
- **Tanpa body/implementasi**
- Subclass **WAJIB** mengimplementasikan

```java
// Abstract method - hanya kontrak
abstract void bersuara();

// Bukan abstract - ada implementasi
void tidur() {
    System.out.println("Zzz...");
}
```

---

## Analogi: Formulir Pendaftaran

```
┌─────────────────────────────────────────────┐
│         FORMULIR PENDAFTARAN                │
│         (Abstract Class)                    │
├─────────────────────────────────────────────┤
│                                             │
│   Nama: _______________  ← Wajib diisi      │
│   Alamat: _____________  ← Wajib diisi      │
│   TTL: ________________  ← Wajib diisi      │
│                                             │
│   Template SUDAH ADA, isi DISERAHKAN        │
│   ke masing-masing pendaftar                │
│                                             │
└─────────────────────────────────────────────┘
```

Abstract class = Template dengan "kolom kosong" yang wajib diisi subclass

---

## Analogi: Resep Masakan

| Resep (Abstract) | Implementasi (Concrete) |
|------------------|-------------------------|
| "Tambahkan protein" | Ayam, Daging, Tahu, Tempe |
| "Tambahkan sayuran" | Wortel, Brokoli, Bayam |
| "Tambahkan bumbu pedas" | Cabai, Lada, Sambal |

**Resep mendefinisikan APA**, juru masak menentukan **BAGAIMANA**

---

## Contoh Kode: Tanpa Abstraction

```java
class Kucing {
    void bersuara() {
        System.out.println("Meong!");
    }
}

class Anjing {
    void pipiSound() {  // Nama method beda!
        System.out.println("Guk!");
    }
}
```

**Masalah:** 
- Tidak ada standar/kontrak
- Nama method bisa berbeda-beda
- Tidak ada jaminan semua hewan punya method suara

---

## Contoh Kode: Dengan Abstraction

```java
abstract class Hewan {
    // Kontrak: semua hewan HARUS bisa bersuara
    abstract void bersuara();
}

class Kucing extends Hewan {
    void bersuara() {  // WAJIB implement
        System.out.println("Meong!");
    }
}

class Anjing extends Hewan {
    void bersuara() {  // WAJIB implement
        System.out.println("Guk!");
    }
}
```

**Solusi:** Ada kontrak yang MEMAKSA standarisasi

---

## Mengapa Abstraction Dibutuhkan?

### 1. Standarisasi & Konsistensi

```java
abstract class Pembayaran {
    abstract void bayar(double jumlah);
    abstract String getMetode();
}
```

Semua jenis pembayaran (Transfer, QRIS, Kartu) **PASTI** punya method yang sama!

---

## Mengapa Abstraction Dibutuhkan?

### 2. Memaksa Implementasi

```java
// Jika lupa implement → COMPILE ERROR!
class Burung extends Hewan {
    // Tidak implement bersuara()
}

// Error: Burung is not abstract and does not 
// override abstract method bersuara() in Hewan
```

Compiler **memaksa** programmer untuk mengisi kontrak!

---

## Mengapa Abstraction Dibutuhkan?

### 3. Polymorphism yang Aman

```java
Hewan[] kebunBinatang = {
    new Kucing(),
    new Anjing(),
    new Burung()
};

// AMAN! Semua pasti punya bersuara()
for (Hewan h : kebunBinatang) {
    h.bersuara();
}
```

Tanpa abstraction, kita tidak yakin semua objek punya method yang sama.

---

## Mengapa Abstraction Dibutuhkan?

### 4. Mendukung Kerja Tim

```
┌──────────────────┐      ┌──────────────────┐
│   ARSITEK/LEAD   │      │   DEVELOPER      │
├──────────────────┤      ├──────────────────┤
│ Buat abstract    │ ───► │ Implement detail │
│ class/interface  │      │ sesuai kontrak   │
│                  │      │                  │
│ "Semua repo harus│      │ UserRepo, dll    │
│  punya findById" │      │                  │
└──────────────────┘      └──────────────────┘
```

Lead menentukan **APA**, developer menentukan **BAGAIMANA**

---

## Manfaat Abstraction

| No | Manfaat | Penjelasan |
|----|---------|------------|
| 1 | **Standarisasi** | Memastikan semua subclass punya method yang sama |
| 2 | **Keamanan compile-time** | Error jika tidak implement abstract method |
| 3 | **Polymorphism** | Bisa pakai tipe parent untuk semua child |
| 4 | **Maintainability** | Mudah menambah class baru yang konsisten |
| 5 | **Separation of concern** | Pisahkan "apa" dari "bagaimana" |

---

## Abstraction vs Encapsulation

| Aspek | Abstraction | Encapsulation |
|-------|-------------|---------------|
| **Fokus** | Mendefinisikan **kontrak** | Melindungi **data** |
| **Pertanyaan** | "APA yang harus ada?" | "BAGAIMANA melindungi data?" |
| **Mekanisme** | Abstract class, Interface | Access modifier (private) |
| **Hasil** | Blueprint/template | Data tersembunyi & aman |

```java
// ABSTRACTION              // ENCAPSULATION
abstract void bayar();      private double saldo;
```

---

## Abstraction di OOP Java

Java menyediakan **2 mekanisme** untuk membuat abstraction:

```
┌─────────────────────────────────────────────┐
│              ABSTRACTION                    │
├──────────────────────┬──────────────────────┤
│    ABSTRACT CLASS    │      INTERFACE       │
├──────────────────────┼──────────────────────┤
│ • Partial abstraction│ • Full abstraction   │
│ • Bisa ada method    │ • Semua method       │
│   concrete           │   abstract (default) │
│ • Single inheritance │ • Multiple implement │
└──────────────────────┴──────────────────────┘
```

**Selanjutnya kita bahas keduanya secara detail...**

---

## Rangkuman Teori

```
┌─────────────────────────────────────────────┐
│              ABSTRACTION                    │
├─────────────────────────────────────────────┤
│                                             │
│  APA?     → Mendefinisikan KONTRAK/BLUEPRINT│
│             tanpa detail implementasi       │
│                                             │
│  KUNCI?   → Abstract method                 │
│             (deklarasi tanpa body)          │
│                                             │
│  KENAPA?  → Standarisasi method             │
│           → Paksa implementasi              │
│           → Dukung polymorphism             │
│           → Pisahkan "apa" dari "bagaimana" │
│                                             │
│  CARA?    → Abstract Class & Interface      │
│                                             │
└─────────────────────────────────────────────┘
```

---