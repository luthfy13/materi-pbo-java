# BAGIAN II: EXCEPTION HANDLING

---

## 15: Konsep Exception & Error Handling

### 💡 Apa itu Exception?

**Exception** = Kejadian abnormal yang mengganggu alur normal program saat runtime

### Contoh Situasi Exception:
- Membagi angka dengan 0
- Mengakses array di luar index
- File tidak ditemukan
- Koneksi database gagal
- Input data tidak valid

### ❌ Tanpa Exception Handling:
```java
int result = 10 / 0;  // Program CRASH!
System.out.println("Kode ini tidak dieksekusi");
```

### ✅ Dengan Exception Handling:
```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Error: Pembagian dengan 0");
}
System.out.println("Program tetap berjalan");
```

---

## 16: Hierarchy Exception di Java

### 📊 Exception Hierarchy
```
java.lang.Object
    └── java.lang.Throwable
            ├── java.lang.Error
            │       ├── OutOfMemoryError
            │       ├── StackOverflowError
            │       └── ...
            │
            └── java.lang.Exception
                    ├── IOException (Checked)
                    ├── SQLException (Checked)
                    ├── ClassNotFoundException (Checked)
                    │
                    └── RuntimeException (Unchecked)
                            ├── NullPointerException
                            ├── ArithmeticException
                            ├── ArrayIndexOutOfBoundsException
                            └── ...
```

### Kategori Utama:
- **Error** → Masalah serius (JVM), tidak perlu di-handle
- **Exception** → Harus/bisa di-handle programmer

---

## 17: Checked vs Unchecked Exception

### 📌 Perbedaan Checked dan Unchecked Exception

| Aspek | Checked Exception | Unchecked Exception |
|-------|-------------------|---------------------|
| **Parent Class** | `Exception` (bukan `RuntimeException`) | `RuntimeException` |
| **Waktu Cek** | Compile-time | Runtime |
| **Wajib Handle?** | ✅ Ya (try-catch/throws) | ❌ Tidak |
| **Penyebab** | External factors | Programming error |
| **Contoh** | `IOException`, `SQLException`, `ClassNotFoundException` | `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException` |

### Contoh:
```java
// Checked Exception - HARUS di-handle
public void readFile() throws IOException {  // atau pakai try-catch
    FileReader file = new FileReader("data.txt");
}

// Unchecked Exception - TIDAK wajib di-handle
public void divide(int a, int b) {
    int result = a / b;  // bisa throw ArithmeticException
}
```

---

## 18: Try-Catch Block - Syntax & Contoh

### 📝 Syntax Dasar Try-Catch
```java
try {
    // Kode yang mungkin throw exception
} catch (ExceptionType e) {
    // Penanganan exception
}
```

### Contoh Implementasi:
```java
public class ExceptionDemo {
    public static void main(String[] args) {
        try {
            int[] numbers = {1, 2, 3};
            System.out.println(numbers[5]);  // ArrayIndexOutOfBoundsException
            
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Error: Index array tidak valid!");
            System.out.println("Detail: " + e.getMessage());
        }
        
        System.out.println("Program selesai");
    }
}
```

**Output:**
```
Error: Index array tidak valid!
Detail: Index 5 out of bounds for length 3
Program selesai
```

---

## 19: Multiple Catch & Finally Block

### 📝 Multiple Catch Block
```java
try {
    // kode yang mungkin throw berbagai exception
    
} catch (ArithmeticException e) {
    // handle pembagian dengan 0
} catch (ArrayIndexOutOfBoundsException e) {
    // handle index array invalid
} catch (Exception e) {
    // handle exception lainnya (catch all)
}
```

### 📝 Finally Block

**Finally** = Block yang **SELALU dieksekusi** (ada exception atau tidak)
```java
try {
    int result = 10 / 2;
    System.out.println("Result: " + result);
    
} catch (ArithmeticException e) {
    System.out.println("Error: " + e.getMessage());
    
} finally {
    System.out.println("Finally block selalu dieksekusi");
    // Biasa untuk cleanup: tutup file, koneksi DB, dll
}
```

**Note:** Finally dieksekusi bahkan jika ada `return` di try/catch!

---

## 20: Try-with-Resources

### 📝 Try-with-Resources (Java 7+)

Otomatis menutup resource (file, connection, dll) tanpa perlu `finally`

### Syntax:
```java
try (ResourceType resource = new ResourceType()) {
    // gunakan resource
} catch (Exception e) {
    // handle exception
}
// resource otomatis ditutup
```

### Contoh:
```java
// ❌ Cara Lama (dengan finally)
BufferedReader reader = null;
try {
    reader = new BufferedReader(new FileReader("data.txt"));
    String line = reader.readLine();
} catch (IOException e) {
    e.printStackTrace();
} finally {
    if (reader != null) reader.close();
}

// ✅ Cara Baru (try-with-resources)
try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
    String line = reader.readLine();
} catch (IOException e) {
    e.printStackTrace();
}
// reader otomatis ditutup
```

---

## 21: Throw vs Throws

### 📌 Perbedaan `throw` dan `throws`

| Aspek | throw | throws |
|-------|-------|--------|
| **Fungsi** | Melempar exception secara eksplisit | Mendeklarasikan exception yang mungkin terjadi |
| **Lokasi** | Di dalam method body | Di signature method |
| **Jumlah** | Satu exception | Bisa multiple exception |
| **Diikuti** | Instance exception | Class exception |

### Contoh `throw`:
```java
public void validateAge(int age) {
    if (age < 17) {
        throw new IllegalArgumentException("Umur harus >= 17");
    }
    System.out.println("Umur valid");
}
```

### Contoh `throws`:
```java
public void readFile(String filename) throws IOException, FileNotFoundException {
    FileReader file = new FileReader(filename);
    // ... kode lainnya
}

// Method pemanggil harus handle:
public void processFile() {
    try {
        readFile("data.txt");
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

---

## 22: Custom Exception Class

### 📝 Membuat Custom Exception

Buat class yang extends `Exception` (checked) atau `RuntimeException` (unchecked)
```java
// Custom Checked Exception
public class InvalidNIMException extends Exception {
    public InvalidNIMException(String message) {
        super(message);
    }
}

// Custom Unchecked Exception
public class InsufficientBalanceException extends RuntimeException {
    private double balance;
    private double amount;
    
    public InsufficientBalanceException(double balance, double amount) {
        super("Saldo tidak cukup. Saldo: " + balance + ", Butuh: " + amount);
        this.balance = balance;
        this.amount = amount;
    }
    
    public double getBalance() { return balance; }
    public double getAmount() { return amount; }
}
```

---

## 23: Best Practices Exception Handling

### ✅ DO (Lakukan):

1. **Catch exception spesifik** terlebih dahulu
```java
   catch (FileNotFoundException e) { }
   catch (IOException e) { }  // lebih general
```

2. **Gunakan custom exception** untuk business logic
3. **Log exception** untuk debugging
4. **Jangan menyembunyikan exception**
```java
   } catch (Exception e) {
       logger.error("Error: ", e);  // ✅ LOG
   }
```

5. **Cleanup di finally** atau gunakan try-with-resources

### ❌ DON'T (Hindari):

1. **Empty catch block**
```java
   } catch (Exception e) { }  // ❌ BURUK!
```

2. **Catch Exception terlalu general**
```java
   } catch (Exception e) { }  // ❌ Terlalu luas
```

3. **Return di finally** (override return value)
4. **Throw exception di constructor** tanpa dokumentasi jelas

---

## 24: Common Exceptions & Penanganannya

### 📋 Exception yang Sering Terjadi

| Exception | Penyebab | Penanganan |
|-----------|----------|------------|
| **NullPointerException** | Akses object null | Cek null sebelum akses |
| **ArrayIndexOutOfBoundsException** | Index > array length | Validasi index |
| **ArithmeticException** | Pembagian dengan 0 | Cek denominator |
| **NumberFormatException** | Parse string ke number gagal | Validasi format dulu |
| **IOException** | File/network error | Try-catch, handle error |
| **SQLException** | Database error | Connection pool, retry logic |
| **ClassNotFoundException** | Class tidak ditemukan | Pastikan classpath benar |

### Contoh Penanganan:
```java
// NullPointerException Prevention
if (object != null) {
    object.method();
}

// NumberFormatException Handling
try {
    int number = Integer.parseInt(input);
} catch (NumberFormatException e) {
    System.out.println("Input harus berupa angka");
}
```

---