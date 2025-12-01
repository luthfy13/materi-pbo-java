# Komponen Dasar Swing

---

## JFrame - Window Utama

### Apa itu JFrame?
- **JFrame** adalah window/frame utama dalam aplikasi Swing
- Berfungsi sebagai container tingkat atas untuk komponen GUI lainnya
- Memiliki title bar, border, dan tombol minimize/maximize/close

### Karakteristik JFrame
- Extends dari `java.awt.Frame`
- Package: `javax.swing.JFrame`
- Dapat menampung komponen lain (JPanel, JButton, dll)

### Di NetBeans
- Buat JFrame: **File → New File → Swing GUI Forms → JFrame Form**
- Otomatis membuat file `.java` dengan Design View dan Source View
- Design View untuk drag & drop komponen secara visual

### Method Penting JFrame
```java
setTitle(String)        // Set judul window
setSize(int, int)       // Set ukuran window (width, height)
setVisible(boolean)     // Menampilkan/menyembunyikan window
setDefaultCloseOperation() // Aksi saat window ditutup
setLocationRelativeTo(null) // Posisi window (null = center)
```

---

## JPanel - Container

### Apa itu JPanel?
- **JPanel** adalah container untuk mengelompokkan komponen GUI
- Berfungsi sebagai area untuk menempatkan komponen lain
- Dapat memiliki layout manager sendiri

### Karakteristik JPanel
- Extends dari `javax.swing.JComponent`
- Lightweight component
- Dapat di-nested (JPanel di dalam JPanel)
- Tidak memiliki title bar atau border (kecuali ditambahkan)

### Kegunaan JPanel
✓ Mengorganisir komponen dalam grup  
✓ Memudahkan pengaturan layout  
✓ Membuat tampilan lebih terstruktur  
✓ Dapat memiliki background color berbeda

```java
JPanel panel = new JPanel();
panel.setBackground(Color.LIGHT_GRAY);
panel.add(button); // Menambahkan komponen
```

---

## Komponen Input/Output Dasar

### NetBeans Palette
Di NetBeans, komponen tersedia di **Palette Window** (sebelah kanan Design View):
- **Swing Controls**: JLabel, JButton, JTextField, JTextArea, dll
- **Swing Containers**: JPanel, JScrollPane, JTabbedPane, dll
- **Swing Menus**: JMenuBar, JMenu, JMenuItem, dll
- **Swing Windows**: JDialog, JInternalFrame, dll

Cara menggunakan: **Drag & drop** komponen dari Palette ke Form

---

### JLabel
- Menampilkan **teks** atau **gambar** yang tidak dapat diedit
- Biasanya untuk label/keterangan
- **Di Palette**: Swing Controls → Label

```java
JLabel label = new JLabel("Nama:");
JLabel labelGambar = new JLabel(new ImageIcon("logo.png"));
```

### JButton
- Tombol yang dapat diklik pengguna
- Dapat memicu event/aksi
- **Di Palette**: Swing Controls → Button

```java
JButton button = new JButton("Klik Saya");
```

### JTextField
- Field untuk input teks **satu baris**
- Pengguna dapat mengetik dan mengedit teks
- **Di Palette**: Swing Controls → Text Field

```java
JTextField textField = new JTextField(20); // 20 kolom
String input = textField.getText(); // Ambil teks
textField.setText("Teks Baru"); // Set teks
```

### Komponen Lainnya
- **JTextArea**: Input teks multi-baris (Swing Controls → Text Area)
- **JCheckBox**: Checkbox untuk pilihan (Swing Controls → Check Box)
- **JRadioButton**: Radio button (Swing Controls → Radio Button)
- **JComboBox**: Dropdown list (Swing Controls → Combo Box)