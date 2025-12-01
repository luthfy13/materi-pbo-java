# Navigasi Antar Form

---

## Konsep Multi-Form Application

### Kenapa Butuh Banyak Form?
Aplikasi desktop biasanya memiliki beberapa window/form:
- **Form Login** → verifikasi user
- **Form Utama/Dashboard** → menu dan fitur utama
- **Form Input Data** → entry data
- **Form Laporan** → menampilkan report

### Cara Kerja Navigasi
```
Form Login (berhasil) → Tutup Form Login → Buka Form Utama
```

### Langkah-langkah di NetBeans
1. Buat **JFrame Form** untuk Login (misal: `FormLogin.java`)
2. Buat **JFrame Form** untuk Main (misal: `FormUtama.java`)
3. Tambahkan kode untuk:
   - Buka form baru
   - Tutup form lama
   - Kirim data antar form (optional)

---

## Implementasi Navigasi Form

### Langkah 1: Buat Form Utama
**Di NetBeans:**
1. **File → New File → Swing GUI Forms → JFrame Form**
2. Class Name: `FormUtama`
3. Tambahkan komponen sesuai kebutuhan (JLabel welcome, JButton, dll)

**Contoh isi FormUtama:**
```java
public class FormUtama extends javax.swing.JFrame {
    
    private String namaUser; // Untuk menyimpan nama user yang login
    
    // Konstruktor dengan parameter
    public FormUtama(String username) {
        initComponents();
        this.namaUser = username;
        
        // Tampilkan welcome message
        lblWelcome.setText("Selamat datang, " + username + "!");
        
        // Posisi di tengah
        setLocationRelativeTo(null);
    }
    
    // Komponen design (auto-generated)
    // ...
}
```

---

### Langkah 2: Modifikasi Event Login
**Di FormLogin, edit event btnLogin:**

```java
private void btnLoginActionPerformed(java.awt.event.ActionEvent evt) {
    String username = txtUsername.getText();
    String password = new String(txtPassword.getPassword());
    
    // Validasi input
    if (username.isEmpty() || password.isEmpty()) {
        lblPesan.setText("Username dan Password tidak boleh kosong!");
        lblPesan.setForeground(Color.RED);
        return;
    }
    
    // Validasi login
    if (username.equals("admin") && password.equals("12345")) {
        // Login BERHASIL
        
        // 1. Buat dan tampilkan Form Utama
        FormUtama formUtama = new FormUtama(username);
        formUtama.setVisible(true);
        
        // 2. Tutup Form Login
        this.dispose(); // atau this.setVisible(false);
        
    } else {
        // Login GAGAL
        lblPesan.setText("Login gagal! Username atau Password salah.");
        lblPesan.setForeground(Color.RED);
        txtPassword.setText("");
        txtPassword.requestFocus();
    }
}
```

---

### Langkah 3: Ubah Main Method
**Di FormLogin.java, ubah method main:**

```java
public static void main(String args[]) {
    /* Set look and feel */
    try {
        for (javax.swing.UIManager.LookAndFeelInfo info : 
             javax.swing.UIManager.getInstalledLookAndFeels()) {
            if ("Nimbus".equals(info.getName())) {
                javax.swing.UIManager.setLookAndFeel(info.getClassName());
                break;
            }
        }
    } catch (Exception ex) {
        java.util.logging.Logger.getLogger(FormLogin.class.getName())
            .log(java.util.logging.Level.SEVERE, null, ex);
    }

    /* Jalankan Form Login sebagai form pertama */
    java.awt.EventQueue.invokeLater(new Runnable() {
        public void run() {
            new FormLogin().setVisible(true);
        }
    });
}
```

---

## Teknik Navigasi Lainnya

### 1. Hide/Show Form (Tidak Menutup)
```java
// Di Form Login setelah login berhasil
FormUtama formUtama = new FormUtama(username);
formUtama.setVisible(true);
this.setVisible(false); // Sembunyikan, tidak tutup

// Di Form Utama, tombol Logout
private void btnLogoutActionPerformed(java.awt.event.ActionEvent evt) {
    this.dispose(); // Tutup form utama
    FormLogin formLogin = new FormLogin();
    formLogin.setVisible(true);
}
```

### 2. Passing Data Antar Form
**Kirim data melalui konstruktor:**
```java
// Form A → Form B
FormB formB = new FormB(data1, data2, data3);
formB.setVisible(true);

// Konstruktor Form B
public FormB(String data1, int data2, boolean data3) {
    initComponents();
    // Gunakan data yang diterima
}
```

### 3. Dialog vs Frame
- **JFrame**: Window independen
- **JDialog**: Window yang tergantung pada parent frame (modal/non-modal)

```java
// Membuat dialog modal
JDialog dialog = new JDialog(this, "Judul Dialog", true);
dialog.setSize(300, 200);
dialog.setVisible(true); // Blokir parent sampai dialog ditutup
```

### Tips Navigasi Form
💡 Gunakan `dispose()` untuk menutup dan membebaskan resource  
💡 Gunakan `setVisible(false)` jika ingin hide sementara  
💡 Set `setLocationRelativeTo(null)` agar form di tengah  
💡 Validasi data sebelum pindah form  
💡 Tutup form lama saat buka form baru untuk hemat memory