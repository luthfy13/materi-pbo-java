# Membuat JFrame

---

## Membuat JFrame di NetBeans

### Langkah-langkah di NetBeans
1. **File → New File** (atau Ctrl+N)
2. Pilih **Categories**: Swing GUI Forms
3. Pilih **File Types**: JFrame Form
4. Klik **Next**
5. Isi **Class Name** (contoh: FormUtama)
6. Pilih **Package**
7. Klik **Finish**

### Hasil yang Dibuat NetBeans
- File `.java` dengan class yang extends JFrame
- **Design View**: tampilan visual untuk drag & drop
- **Source View**: kode Java yang auto-generated
- Method `initComponents()`: berisi kode untuk membuat komponen

### Tampilan NetBeans IDE
- **Sebelah kiri**: Projects/Files explorer
- **Tengah**: Design View / Source View (toggle dengan button)
- **Sebelah kanan**: Palette (komponen) dan Properties (properti komponen)
- **Bawah**: Inspector (hierarki komponen)

---

## Bekerja dengan Design View

### Menambahkan Komponen (Drag & Drop)
1. Pastikan dalam **Design View**
2. Buka **Palette** window (sebelah kanan)
3. **Drag** komponen dari Palette ke Form
4. **Drop** di posisi yang diinginkan
5. Atur properti di **Properties** window

### Mengatur Properti Komponen
**Cara 1: Melalui Properties Window**
- Klik komponen di Design View
- Lihat Properties window (sebelah kanan bawah)
- Edit properti: text, font, foreground, background, dll

**Cara 2: Klik kanan pada komponen**
- **Change Variable Name**: ubah nama variabel komponen
- **Edit Text**: edit teks (untuk JLabel, JButton, dll)
- **Events**: tambahkan event handler

### Contoh: Membuat Form Sederhana
**Komponen yang dibutuhkan:**
1. Drag **JLabel** → set text: "Nama:"
2. Drag **JTextField** → change variable name: txtNama
3. Drag **JButton** → set text: "Submit", variable name: btnSubmit

### Kode yang Di-Generate NetBeans
```java
public class FormUtama extends JFrame {
    
    public FormUtama() {
        initComponents(); // Method auto-generated
    }
    
    // Method ini di-generate otomatis oleh NetBeans
    // JANGAN EDIT MANUAL di area ini!
    private void initComponents() {
        jLabel1 = new javax.swing.JLabel();
        txtNama = new javax.swing.JTextField();
        btnSubmit = new javax.swing.JButton();
        
        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        setTitle("Form Utama");
        
        jLabel1.setText("Nama:");
        btnSubmit.setText("Submit");
        
        // ... kode layout (auto-generated)
    }
    
    // Variabel komponen (auto-generated)
    private javax.swing.JButton btnSubmit;
    private javax.swing.JLabel jLabel1;
    private javax.swing.JTextField txtNama;
}
```

### ⚠️ Penting!
- **JANGAN edit** kode di dalam blok `initComponents()` secara manual
- NetBeans akan overwrite perubahan manual Anda
- Gunakan Design View untuk perubahan layout dan properti
- Kode custom (event handler, method sendiri) ditulis **di luar** `initComponents()`