# Interface
## Java Abstraction - Bagian 2

---

## Apa itu Interface?

**Interface** adalah:
- **Kontrak** yang harus dipenuhi oleh class
- 100% abstract (sebelum Java 8)
- Class yang implement **wajib** mengisi semua method

```java
interface NamaInterface {
    // ...
}
```

---

## Syntax Interface

```java
interface Drawable {
    // Otomatis public abstract
    void draw();
    
    // Otomatis public static final
    int MAX_SIZE = 100;
}
```

**Catatan:**
- Method otomatis `public abstract`
- Variable otomatis `public static final` (konstanta)

---

## Implementasi Interface

```java
class Lingkaran implements Drawable {
    
    @Override
    public void draw() {
        System.out.println("Menggambar lingkaran");
    }
}

class Kotak implements Drawable {
    
    @Override
    public void draw() {
        System.out.println("Menggambar kotak");
    }
}
```

---

## Multiple Interface

**Keunggulan:** Satu class bisa implement **banyak interface**

```java
interface Drawable {
    void draw();
}

interface Resizable {
    void resize(int percent);
}

class Shape implements Drawable, Resizable {
    @Override
    public void draw() {
        System.out.println("Drawing shape");
    }
    
    @Override
    public void resize(int percent) {
        System.out.println("Resize: " + percent + "%");
    }
}
```

---

## Penggunaan di Main

```java
public class Main {
    public static void main(String[] args) {
        Drawable lingkaran = new Lingkaran();
        Drawable kotak = new Kotak();
        
        lingkaran.draw();  // Menggambar lingkaran
        kotak.draw();      // Menggambar kotak
        
        // Multiple interface
        Shape s = new Shape();
        s.draw();
        s.resize(50);
    }
}
```

---

## Default Method (Java 8+)

Interface boleh punya method **dengan implementasi**

```java
interface Printable {
    void print();
    
    // Default method - ada body
    default void printPreview() {
        System.out.println("Preview dokumen...");
    }
}

class Dokumen implements Printable {
    @Override
    public void print() {
        System.out.println("Mencetak dokumen");
    }
    // printPreview() tidak wajib di-override
}
```

---

## Static Method (Java 8+)

Interface boleh punya **static method**

```java
interface Calculator {
    int calculate(int a, int b);
    
    // Static method
    static int add(int a, int b) {
        return a + b;
    }
}

// Pemanggilan
int hasil = Calculator.add(5, 3);  // 8
```

---

## Contoh Real: Sistem Pembayaran

```java
interface Payable {
    void pay(double amount);
    String getPaymentMethod();
}
```

---

## Implementasi Pembayaran

```java
class CreditCard implements Payable {
    @Override
    public void pay(double amount) {
        System.out.println("Bayar Rp" + amount + " via CC");
    }
    
    @Override
    public String getPaymentMethod() {
        return "Credit Card";
    }
}

class EWallet implements Payable {
    @Override
    public void pay(double amount) {
        System.out.println("Bayar Rp" + amount + " via E-Wallet");
    }
    
    @Override
    public String getPaymentMethod() {
        return "E-Wallet";
    }
}
```

---

## Polymorphism dengan Interface

```java
public class Main {
    public static void main(String[] args) {
        Payable[] payments = {
            new CreditCard(),
            new EWallet()
        };
        
        for (Payable p : payments) {
            p.pay(100000);
            System.out.println("Via: " + p.getPaymentMethod());
        }
    }
}
```

---

## Aturan Interface

| No | Aturan |
|----|--------|
| 1 | Dideklarasikan dengan keyword `interface` |
| 2 | **Tidak bisa** di-instantiate |
| 3 | **Tidak punya** constructor |
| 4 | Variable otomatis `public static final` |
| 5 | Method otomatis `public abstract` |
| 6 | Class bisa implement **multiple interface** |
| 7 | Interface bisa **extends** interface lain |

---

## Interface Extends Interface

```java
interface Animal {
    void eat();
}

interface Pet extends Animal {
    void play();
}

class Dog implements Pet {
    @Override
    public void eat() {
        System.out.println("Dog eating");
    }
    
    @Override
    public void play() {
        System.out.println("Dog playing");
    }
}
```

---

## Rangkuman Interface

```
┌────────────────────────────────────────┐
│             INTERFACE                  │
├────────────────────────────────────────┤
│ ✓ Keyword: interface                   │
│ ✓ Tidak bisa di-instantiate            │
│ ✓ TIDAK punya constructor              │
│ ✓ Variable = konstanta (static final)  │
│ ✓ Method default abstract              │
│ ✓ Support default & static method (8+) │
│ ✓ Multiple inheritance (implements)    │
└────────────────────────────────────────┘
```

---