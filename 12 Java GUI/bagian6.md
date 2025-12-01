# Layout Manager

---

## Apa itu Layout Manager?

### Definisi
- **Layout Manager** mengatur posisi dan ukuran komponen di dalam container
- Menentukan bagaimana komponen ditata secara otomatis
- Membuat GUI responsif terhadap perubahan ukuran window

### Mengapa Perlu Layout Manager?
✓ Otomatis mengatur posisi komponen  
✓ Aplikasi dapat berjalan di berbagai resolusi layar  
✓ Lebih mudah maintain daripada absolute positioning  
✓ Komponen ter-organisir dengan baik

### Layout Manager di Java Swing
- **FlowLayout**: Menyusun komponen secara berurutan (kiri ke kanan)
- **BorderLayout**: Membagi area menjadi 5 region (North, South, East, West, Center)
- **GridLayout**: Menyusun komponen dalam grid (baris x kolom)
- **BoxLayout**: Menyusun komponen vertikal atau horizontal
- **GridBagLayout**: Layout paling fleksibel (kompleks)
- **GroupLayout**: Default di NetBeans (Free Design)

---

## Layout Manager di NetBeans

### Free Design (GroupLayout)
- **Default layout** saat membuat JFrame Form di NetBeans
- Memberikan kebebasan posisi komponen (mirip absolute positioning)
- Otomatis mengatur alignment dan spacing
- **Cara kerja**: Drag komponen ke posisi yang diinginkan
- Guidelines muncul untuk membantu alignment

### Mengubah Layout Manager
**Untuk JFrame:**
1. Klik kanan pada **JFrame** di Design View
2. Pilih **Set Layout**
3. Pilih layout yang diinginkan

**Untuk JPanel:**
1. Drag **JPanel** dari Palette ke Form
2. Klik kanan pada JPanel
3. Pilih **Set Layout** → pilih layout

### Layout yang Sering Digunakan
- **Free Design (GroupLayout)**: untuk form kompleks dengan posisi custom
- **FlowLayout**: untuk button toolbar sederhana
- **BorderLayout**: untuk aplikasi dengan menu, toolbar, content area
- **GridLayout**: untuk kalkulator atau keypad

---

## Contoh Layout Manager

### FlowLayout
Menyusun komponen dari kiri ke kanan, berpindah ke baris baru jika tidak cukup ruang

**Karakteristik:**
- Default layout untuk JPanel
- Komponen berurutan horizontal
- Ukuran komponen sesuai preferred size

**Di NetBeans:**
- Buat JPanel → Set Layout → FlowLayout
- Drag komponen ke panel (otomatis tersusun berurutan)

```java
// Kode manual
JPanel panel = new JPanel(new FlowLayout());
panel.add(new JButton("Button 1"));
panel.add(new JButton("Button 2"));
panel.add(new JButton("Button 3"));
```

---

### BorderLayout
Membagi container menjadi 5 region: NORTH, SOUTH, EAST, WEST, CENTER

**Karakteristik:**
- Default layout untuk JFrame
- Maksimal 1 komponen per region
- CENTER mengambil sisa ruang yang ada

**Di NetBeans:**
- Buat JPanel → Set Layout → BorderLayout
- Drag komponen ke region yang diinginkan (muncul preview region)

```java
// Kode manual
JPanel panel = new JPanel(new BorderLayout());
panel.add(new JButton("North"), BorderLayout.NORTH);
panel.add(new JButton("South"), BorderLayout.SOUTH);
panel.add(new JButton("Center"), BorderLayout.CENTER);
panel.add(new JButton("East"), BorderLayout.EAST);
panel.add(new JButton("West"), BorderLayout.WEST);
```

---

### GridLayout
Menyusun komponen dalam grid dengan baris dan kolom yang sama besar

**Karakteristrik:**
- Semua cell berukuran sama
- Komponen diisi dari kiri ke kanan, atas ke bawah
- Cocok untuk kalkulator, keypad

**Di NetBeans:**
- Buat JPanel → Set Layout → GridLayout
- Set **rows** dan **columns** di Properties
- Drag komponen ke cell yang tersedia

```java
// Kode manual (3 baris, 3 kolom)
JPanel panel = new JPanel(new GridLayout(3, 3));
for (int i = 1; i <= 9; i++) {
    panel.add(new JButton("" + i));
}
```

### Tips Menggunakan Layout
💡 Kombinasikan beberapa layout dengan nested panels  
💡 Gunakan Free Design untuk form yang kompleks  
💡 Gunakan BorderLayout untuk struktur aplikasi utama  
💡 Gunakan GridLayout untuk komponen yang seragam