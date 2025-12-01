# Event Handling

---

## Konsep Event dan Listener

### Apa itu Event?
- **Event** adalah kejadian yang terjadi saat pengguna berinteraksi dengan komponen GUI
- Contoh event:
  - Klik button
  - Ketik di text field
  - Pilih item di combo box
  - Klik menu

### Apa itu Event Listener?
- **Event Listener** adalah objek yang "mendengarkan" dan merespons event
- Mengimplementasikan interface tertentu sesuai jenis event
- Berisi method yang akan dijalankan saat event terjadi

### Event Handling Model
```
User Action → Event Generated → Event Listener → Execute Code
```

### Jenis-jenis Event Listener
- **ActionListener**: untuk button click, menu select, text field enter
- **MouseListener**: untuk mouse click, press, release, enter, exit
- **KeyListener**: untuk keyboard input
- **WindowListener**: untuk window open, close, minimize, maximize
- **ItemListener**: untuk checkbox, radio button, combo box

---

## Menambahkan Event di NetBeans

### Cara Menambahkan Event Handler
**Metode 1: Melalui Design View (Paling Mudah)**
1. Klik **kanan** pada komponen (misal: button)
2. Pilih **Events** → pilih jenis event
3. Pilih event yang diinginkan (misal: actionPerformed)
4. NetBeans otomatis membuat method dan pindah ke Source View

**Metode 2: Double Click**
1. **Double click** pada komponen (misal: button)
2. NetBeans otomatis membuat event handler untuk default event
3. Default event untuk JButton adalah `actionPerformed`

**Metode 3: Properties Window**
1. Klik komponen di Design View
2. Klik tab **Events** di Properties window (icon petir ⚡)
3. Klik dropdown pada event yang diinginkan
4. Pilih method name atau buat baru

### Kode yang Di-Generate
```java
private void btnSubmitActionPerformed(java.awt.event.ActionEvent evt) {
    // TODO: tulis kode Anda di sini
    
}
```

---

## Contoh Event Handling

### Contoh 1: Button Click Event
**Komponen yang dibuat di Design View:**
- JLabel → variable: lblHasil, text: "Hasil akan muncul di sini"
- JButton → variable: btnKlik, text: "Klik Saya"

**Event Handler (ActionListener):**
```java
private void btnKlikActionPerformed(java.awt.event.ActionEvent evt) {
    // Ubah text label saat button diklik
    lblHasil.setText("Button telah diklik!");
}
```

---

### Contoh 2: Aplikasi Sapaan Sederhana
**Komponen di Design View:**
- JLabel → text: "Masukkan Nama:"
- JTextField → variable: txtNama
- JButton → variable: btnSapa, text: "Sapa"
- JLabel → variable: lblSapaan, text: ""

**Event Handler:**
```java
private void btnSapaActionPerformed(java.awt.event.ActionEvent evt) {
    // Ambil input dari text field
    String nama = txtNama.getText();
    
    // Validasi input
    if (nama.isEmpty()) {
        lblSapaan.setText("Nama tidak boleh kosong!");
    } else {
        // Tampilkan sapaan
        lblSapaan.setText("Halo, " + nama + "! Selamat datang.");
    }
}
```

---

### Contoh 3: Kalkulator Sederhana
**Komponen di Design View:**
- JTextField → variable: txtAngka1
- JTextField → variable: txtAngka2
- JButton → variable: btnTambah, text: "+"
- JLabel → variable: lblHasil, text: "Hasil: "

**Event Handler:**
```java
private void btnTambahActionPerformed(java.awt.event.ActionEvent evt) {
    try {
        // Ambil input dari text field
        double angka1 = Double.parseDouble(txtAngka1.getText());
        double angka2 = Double.parseDouble(txtAngka2.getText());
        
        // Hitung hasil
        double hasil = angka1 + angka2;
        
        // Tampilkan hasil
        lblHasil.setText("Hasil: " + hasil);
        
    } catch (NumberFormatException e) {
        // Tangani error jika input bukan angka
        lblHasil.setText("Error: Input harus berupa angka!");
    }
}
```

### Tips Event Handling
💡 Gunakan variable name yang jelas (btnSubmit, txtNama, dll)  
💡 Selalu validasi input dari user  
💡 Gunakan try-catch untuk input numerik  
💡 Berikan feedback yang jelas kepada user  
💡 Satu event handler bisa mengakses semua komponen di form

### Event Listener Lainnya
```java
// Mouse Click Event
private void btnKlikMouseClicked(java.awt.event.MouseEvent evt) {
    // Kode saat mouse diklik
}

// Key Press Event
private void txtNamaKeyPressed(java.awt.event.KeyEvent evt) {
    // Kode saat tombol keyboard ditekan
}

// Item State Changed (untuk ComboBox, CheckBox)
private void cmbPilihanItemStateChanged(java.awt.event.ItemEvent evt) {
    // Kode saat item berubah
}
```