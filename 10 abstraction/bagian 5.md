# Abstract Class vs Interface
## Java Abstraction - Bagian 3

---

## Tabel Perbandingan

| Aspek | Abstract Class | Interface |
|-------|----------------|-----------|
| Keyword | `abstract class` | `interface` |
| Inheritance | `extends` (1 class) | `implements` (banyak) |
| Constructor | ✅ Ada | ❌ Tidak ada |
| Instance Variable | ✅ Bisa | ❌ Hanya konstanta |
| Method Concrete | ✅ Bisa | ✅ via `default` (Java 8+) |
| Access Modifier | Bebas | Otomatis `public` |

---

## Kapan Pakai Abstract Class?

✅ Gunakan **Abstract Class** ketika:

1. Subclass punya **hubungan "IS-A"** yang kuat
2. Ingin **share code** antar subclass
3. Butuh **field/state** yang diwariskan
4. Butuh **constructor** untuk inisialisasi

```java
// Kucing IS-A Hewan
abstract class Hewan { }
class Kucing extends Hewan { }
```

---

## Kapan Pakai Interface?

✅ Gunakan **Interface** ketika:

1. Mendefinisikan **kemampuan/behavior**
2. Class yang tidak related perlu behavior sama
3. Butuh **multiple inheritance**
4. Membuat **kontrak/API**

```java
// Kucing CAN-DO Drawable (bisa digambar)
interface Drawable { }
class Kucing implements Drawable { }
```

---

## Analogi: IS-A vs CAN-DO

```
┌─────────────────────────────────────────────┐
│            ABSTRACT CLASS                   │
│           (Hubungan IS-A)                   │
│                                             │
│   Hewan ◄─── Kucing    (Kucing IS-A Hewan) │
│         ◄─── Anjing    (Anjing IS-A Hewan) │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│              INTERFACE                      │
│           (Kemampuan CAN-DO)                │
│                                             │
│   Drawable ◄─── Kucing  (Kucing CAN draw)  │
│            ◄─── Mobil   (Mobil CAN draw)   │
└─────────────────────────────────────────────┘
```

---

## Kombinasi Keduanya

```java
abstract class Hewan {
    String nama;
    
    Hewan(String nama) {
        this.nama = nama;
    }
    
    abstract void bersuara();
}

interface Drawable {
    void draw();
}

interface Playable {
    void play();
}
```

---

## Implementasi Kombinasi

```java
class Kucing extends Hewan implements Drawable, Playable {
    
    Kucing(String nama) {
        super(nama);
    }
    
    @Override
    void bersuara() {
        System.out.println("Meong!");
    }
    
    @Override
    public void draw() {
        System.out.println("Menggambar kucing: " + nama);
    }
    
    @Override
    public void play() {
        System.out.println(nama + " bermain bola");
    }
}
```

---

## Penggunaan Kombinasi

```java
public class Main {
    public static void main(String[] args) {
        Kucing k = new Kucing("Kitty");
        
        // Sebagai Hewan
        k.bersuara();    // Meong!
        
        // Sebagai Drawable
        k.draw();        // Menggambar kucing: Kitty
        
        // Sebagai Playable
        k.play();        // Kitty bermain bola
    }
}
```

---

## Diagram Kombinasi

```
        ┌─────────────┐
        │   Hewan     │ (abstract class)
        │  - nama     │
        │  + bersuara │
        └──────┬──────┘
               │ extends
               ▼
        ┌─────────────┐
        │   Kucing    │───implements──► Drawable
        │             │───implements──► Playable
        └─────────────┘
```

---

## Tips Memilih

```
┌─────────────────────────────────────────────┐
│              DECISION GUIDE                 │
├─────────────────────────────────────────────┤
│                                             │
│  Butuh share code/state?                    │
│      YES → Abstract Class                   │
│                                             │
│  Class tidak related tapi butuh behavior?   │
│      YES → Interface                        │
│                                             │
│  Butuh multiple inheritance?                │
│      YES → Interface                        │
│                                             │
│  Butuh keduanya?                            │
│      YES → Kombinasi!                       │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Rangkuman Perbandingan

| Pertanyaan | Abstract Class | Interface |
|------------|----------------|-----------|
| Hubungan? | IS-A | CAN-DO |
| Share code? | ✅ Ya | ⚠️ Terbatas |
| Multiple? | ❌ Tidak | ✅ Ya |
| Field? | ✅ Ya | ❌ Konstanta saja |
| Constructor? | ✅ Ya | ❌ Tidak |

**Best Practice:** Kombinasikan keduanya sesuai kebutuhan!

---