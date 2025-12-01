# BAGIAN I: INNER CLASS

---

## 4: Konsep Inner Class & Motivasi Penggunaan

### 💡 Apa itu Inner Class?

**Inner Class** = Class yang didefinisikan di dalam class lain
```java
class Outer {
    // Inner class
    class Inner {
        // ...
    }
}
```

### 🎯 Mengapa Menggunakan Inner Class?

1. **Logical Grouping** - Mengelompokkan class yang hanya digunakan di satu tempat
2. **Encapsulation** - Meningkatkan enkapsulasi kode
3. **Readability** - Kode lebih mudah dibaca dan dimaintain
4. **Access to Outer Members** - Dapat mengakses semua member outer class (termasuk private)

---

## 5: Jenis-jenis Inner Class (Overview)

### 📌 4 Jenis Inner Class di Java

| Jenis | Lokasi | Keyword Static | Akses Outer Member |
|-------|--------|----------------|-------------------|
| **Member Inner Class** | Di dalam class | ❌ | ✅ Semua member |
| **Static Nested Class** | Di dalam class | ✅ | ⚠️ Hanya static member |
| **Local Inner Class** | Di dalam method | ❌ | ✅ Semua member |
| **Anonymous Inner Class** | Inline expression | ❌ | ✅ Semua member |

---

## 6: Member Inner Class - Konsep & Syntax

### 📝 Member Inner Class

Class yang didefinisikan sebagai **member dari outer class** (seperti variable/method)

### Karakteristik:
- Dapat mengakses **semua member** outer class (termasuk private)
- Harus membuat **instance outer class** terlebih dahulu
- Tidak boleh memiliki static member (kecuali constant)

### Syntax:
```java
class OuterClass {
    private int outerVar = 10;
    
    // Member Inner Class
    class InnerClass {
        void display() {
            System.out.println("Outer variable: " + outerVar);
        }
    }
}
```

---

## 7: Member Inner Class - Contoh Kode
```java
class University {
    private String universityName = "UMI";
    
    // Member Inner Class
    class Student {
        private String studentName;
        
        Student(String name) {
            this.studentName = name;
        }
        
        void showInfo() {
            // Akses member outer class
            System.out.println(studentName + " kuliah di " + universityName);
        }
    }
}

// Cara penggunaan:
public class Main {
    public static void main(String[] args) {
        University umi = new University();
        University.Student mhs = umi.new Student("Ahmad");
        mhs.showInfo();  // Output: Ahmad kuliah di UMI
    }
}
```

---

## 8: Static Nested Class - Konsep & Perbedaan

### 📝 Static Nested Class

Class yang didefinisikan dengan keyword **static** di dalam outer class

### Karakteristik:
- **Tidak** dapat mengakses non-static member outer class secara langsung
- Dapat memiliki static dan non-static member
- **Tidak** memerlukan instance outer class untuk diinstansiasi

### Perbedaan dengan Member Inner Class:

| Aspek | Member Inner | Static Nested |
|-------|--------------|---------------|
| Keyword static | ❌ | ✅ |
| Akses non-static outer | ✅ | ❌ |
| Instance outer diperlukan | ✅ | ❌ |
| Static member | ❌ | ✅ |

---

## 9: Static Nested Class - Contoh Kode
```java
class University {
    private static String country = "Indonesia";
    private String city = "Makassar";
    
    // Static Nested Class
    static class Campus {
        private String campusName;
        
        Campus(String name) {
            this.campusName = name;
        }
        
        void showInfo() {
            System.out.println(campusName + " - " + country);
            // System.out.println(city); // ERROR! tidak bisa akses non-static
        }
    }
}

// Cara penggunaan:
public class Main {
    public static void main(String[] args) {
        // Tidak perlu instance University
        University.Campus kampus = new University.Campus("Kampus 1");
        kampus.showInfo();  // Output: Kampus 1 - Indonesia
    }
}
```

---

## 10: Local Inner Class - Konsep & Contoh

### 📝 Local Inner Class

Class yang didefinisikan **di dalam method atau block**

### Karakteristik:
- Scope terbatas hanya dalam method/block tersebut
- Dapat mengakses local variable yang **final** atau **effectively final**
- Tidak dapat memiliki access modifier
```java
class Calculator {
    void calculate(int x, int y) {
        // Local Inner Class
        class Adder {
            int add() {
                return x + y;  // akses parameter method
            }
        }
        
        Adder adder = new Adder();
        System.out.println("Result: " + adder.add());
    }
}

// Penggunaan:
Calculator calc = new Calculator();
calc.calculate(10, 20);  // Output: Result: 30
```

---

## 11: Anonymous Inner Class - Konsep

### 📝 Anonymous Inner Class

Class **tanpa nama** yang didefinisikan dan diinstansiasi **sekaligus**

### Kapan Digunakan?
- Implementasi interface/abstract class yang **hanya digunakan sekali**
- Event handling, callback, thread

### Karakteristik:
- Tidak memiliki constructor (gunakan instance initializer)
- Tidak dapat di-reuse
- Lebih ringkas untuk implementasi sederhana

### Syntax Umum:
```java
InterfaceName obj = new InterfaceName() {
    // implementasi method
};
```

---

## 12: Anonymous Inner Class - Contoh Implementasi
```java
// Interface
interface Greeting {
    void sayHello(String name);
}

public class Main {
    public static void main(String[] args) {
        // Anonymous Inner Class
        Greeting greet = new Greeting() {
            @Override
            public void sayHello(String name) {
                System.out.println("Hello, " + name + "!");
            }
        };
        
        greet.sayHello("Mahasiswa");  // Output: Hello, Mahasiswa!
        
        // Contoh dengan Thread
        Thread thread = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("Thread berjalan...");
            }
        });
        thread.start();
    }
}
```

**Note:** Di Java 8+, bisa diganti dengan **Lambda Expression**

---

## 13: Perbandingan 4 Jenis Inner Class

| Aspek | Member Inner | Static Nested | Local Inner | Anonymous Inner |
|-------|--------------|---------------|-------------|-----------------|
| **Lokasi** | Di dalam class | Di dalam class | Di dalam method | Inline |
| **Static keyword** | ❌ | ✅ | ❌ | ❌ |
| **Punya nama** | ✅ | ✅ | ✅ | ❌ |
| **Akses outer non-static** | ✅ | ❌ | ✅ | ✅ |
| **Akses modifier** | ✅ | ✅ | ❌ | ❌ |
| **Instance outer perlu** | ✅ | ❌ | ✅ | ✅ |
| **Static member** | ❌ | ✅ | ❌ | ❌ |
| **Reusable** | ✅ | ✅ | Terbatas | ❌ |

---

## 14: Kapan Menggunakan Inner Class?

### ✅ Gunakan Inner Class Jika:

1. **Member Inner Class**
   - Class hanya relevan untuk satu outer class
   - Butuh akses penuh ke instance outer class
   - Contoh: `LinkedList.Node`, `HashMap.Entry`

2. **Static Nested Class**
   - Class terkait dengan outer, tapi tidak butuh instance outer
   - Untuk grouping/organization
   - Contoh: `Map.Entry`, Builder pattern

3. **Local Inner Class**
   - Implementasi helper class dalam method
   - Logic kompleks yang butuh class terpisah

4. **Anonymous Inner Class**
   - Implementasi interface/abstract class sekali pakai
   - Event handler, callback sederhana

### ❌ Hindari Jika:
- Class akan digunakan di banyak tempat → Buat **top-level class**
- Terlalu kompleks → Mengurangi readability

---