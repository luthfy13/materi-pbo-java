# Abstract Class
## Java Abstraction - Bagian 1

---

## Apa itu Abstract Class?

**Abstract Class** adalah class yang:
- Tidak bisa di-instantiate (tidak bisa dibuat objeknya)
- Berfungsi sebagai **template/blueprint** untuk subclass
- Boleh memiliki method abstract dan concrete

```java
abstract class NamaClass {
    // ...
}
```

---

## Abstract Method

**Abstract Method** adalah method yang:
- Hanya deklarasi, **tanpa implementasi** (tanpa body)
- Subclass **wajib** meng-override method ini

```java
abstract class Hewan {
    // Abstract method - tanpa body
    abstract void bersuara();
    
    // Concrete method - ada body
    void tidur() {
        System.out.println("Zzz...");
    }
}
```

---

## Aturan Abstract Class

| No | Aturan |
|----|--------|
| 1 | Dideklarasikan dengan keyword `abstract` |
| 2 | **Tidak bisa** di-instantiate langsung |
| 3 | Boleh punya **constructor** |
| 4 | Boleh punya method **abstract** dan **concrete** |
| 5 | Boleh punya **instance variable** (field) |
| 6 | Subclass **wajib** implement semua abstract method |

---

## Contoh: Class Hewan

```java
abstract class Hewan {
    String nama;
    
    // Constructor
    Hewan(String nama) {
        this.nama = nama;
    }
    
    // Abstract method
    abstract void bersuara();
    
    // Concrete method
    void info() {
        System.out.println("Nama: " + nama);
    }
}
```

---

## Contoh: Subclass Kucing

```java
class Kucing extends Hewan {
    
    Kucing(String nama) {
        super(nama);
    }
    
    // WAJIB implement abstract method
    @Override
    void bersuara() {
        System.out.println("Meong!");
    }
}
```

---

## Contoh: Subclass Anjing

```java
class Anjing extends Hewan {
    
    Anjing(String nama) {
        super(nama);
    }
    
    // WAJIB implement abstract method
    @Override
    void bersuara() {
        System.out.println("Guk guk!");
    }
}
```

---

## Penggunaan di Main

```java
public class Main {
    public static void main(String[] args) {
        // ERROR: Hewan h = new Hewan("Test");
        
        Hewan kucing = new Kucing("Kitty");
        Hewan anjing = new Anjing("Buddy");
        
        kucing.info();      // Nama: Kitty
        kucing.bersuara();  // Meong!
        
        anjing.info();      // Nama: Buddy
        anjing.bersuara();  // Guk guk!
    }
}
```

---

## Error Jika Tidak Implement

```java
// ERROR! Harus implement bersuara()
class Burung extends Hewan {
    Burung(String nama) {
        super(nama);
    }
    // Lupa implement bersuara() → COMPILE ERROR
}
```

**Error message:**
```
Burung is not abstract and does not override 
abstract method bersuara() in Hewan
```

---

## Kapan Pakai Abstract Class?

✅ Gunakan abstract class ketika:

1. Ada **code yang bisa di-share** antar subclass
2. Subclass punya **kesamaan behavior** (method concrete)
3. Ingin mendefinisikan **field/state** yang diwariskan
4. Ingin **memaksa** subclass implement method tertentu

---

## Rangkuman Abstract Class

```
┌────────────────────────────────────────┐
│           ABSTRACT CLASS               │
├────────────────────────────────────────┤
│ ✓ Keyword: abstract                    │
│ ✓ Tidak bisa di-instantiate            │
│ ✓ Bisa punya constructor               │
│ ✓ Bisa punya field (variable)          │
│ ✓ Bisa punya method abstract & concrete│
│ ✓ Single inheritance (extends 1 class) │
└────────────────────────────────────────┘
```

---