# Hal penting dalam implementasi Java GUI

---

## Best Practices dalam Pengembangan GUI

### 1. Penamaan Komponen (Naming Convention)
✓ Gunakan nama yang **deskriptif** dan **konsisten**  
✓ Gunakan prefix sesuai jenis komponen:
- `btn` untuk JButton → `btnLogin`, `btnSubmit`
- `txt` untuk JTextField → `txtNama`, `txtEmail`
- `lbl` untuk JLabel → `lblJudul`, `lblPesan`
- `cmb` untuk JComboBox → `cmbKota`, `cmbProvinsi`
- `chk` untuk JCheckBox → `chkSetuju`, `chkAktif`

✗ Hindari nama default: `jButton1`, `jTextField1`, `jLabel1`

### 2. Validasi Input
✓ **Selalu validasi** input dari user sebelum diproses  
✓ Cek apakah field kosong  
✓ Cek format data (email, nomor, tanggal)  
✓ Gunakan **try-catch** untuk input numerik  
✓ Berikan **pesan error yang jelas**

```java
if (txtNama.getText().isEmpty()) {
    JOptionPane.showMessageDialog(this, "Nama tidak boleh kosong!");
    return;
}
```

### 3. User Experience (UX)
✓ Gunakan **layout yang konsisten**  
✓ Berikan **feedback** kepada user (pesan sukses/error)  
✓ Gunakan **setEnabled()** untuk disable komponen yang tidak perlu  
✓ Gunakan **requestFocus()** untuk mengarahkan input  
✓ Tambahkan **keyboard shortcut** (Alt+Key)  
✓ Set **tab order** yang logis

### 4. Kode yang Rapi
✓ **Jangan edit** blok `initComponents()` secara manual  
✓ Pisahkan **logic** dari UI (gunakan method terpisah)  
✓ Buat **method reusable** untuk operasi yang sering dipakai  
✓ Tambahkan **komentar** untuk kode yang kompleks  
✓ Gunakan **konstanta** untuk nilai tetap

```java
// Method terpisah untuk validasi
private boolean validasiInput() {
    if (txtNama.getText().isEmpty()) {
        showError("Nama tidak boleh kosong!");
        return false;
    }
    return true;
}
```

### 5. Resource Management
✓ Gunakan `dispose()` untuk menutup form dan free memory  
✓ Tutup koneksi database setelah digunakan  
✓ Gunakan **try-with-resources** untuk file dan stream  
✓ Jangan buat objek form berulang kali (reuse jika perlu)

### 6. Error Handling
✓ Gunakan **try-catch** untuk operasi yang berisiko  
✓ Tangani exception dengan tepat  
✓ Jangan biarkan aplikasi crash  
✓ Log error untuk debugging

```java
try {
    int angka = Integer.parseInt(txtAngka.getText());
} catch (NumberFormatException e) {
    JOptionPane.showMessageDialog(this, 
        "Input harus berupa angka!", 
        "Error", 
        JOptionPane.ERROR_MESSAGE);
}
```

### 7. Look and Feel
✓ Gunakan **Nimbus** atau Look and Feel yang konsisten  
✓ Set di awal aplikasi (main method)  
✓ Pertimbangkan **dark mode** untuk UX modern

### 8. Security
✓ Jangan **hardcode** password di kode  
✓ Gunakan **JPasswordField** untuk input password  
✓ Enkripsi data sensitif  
✓ Validasi input untuk mencegah **SQL Injection**
