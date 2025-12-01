# Studi Kasus: Aplikasi Form Login

---

## Design Form Login

### Komponen yang Dibutuhkan
**Di NetBeans Design View, tambahkan komponen:**

1. **JLabel** → text: "Form Login", font: Bold 18pt
2. **JLabel** → text: "Username:"
3. **JTextField** → variable: `txtUsername`
4. **JLabel** → text: "Password:"
5. **JPasswordField** → variable: `txtPassword`
6. **JButton** → variable: `btnLogin`, text: "Login"
7. **JButton** → variable: `btnReset`, text: "Reset"
8. **JLabel** → variable: `lblPesan`, text: "", foreground: Red

### Layout Tampilan
```
┌─────────────────────────────┐
│       Form Login            │
│                             │
│  Username:  [__________]    │
│  Password:  [__________]    │
│                             │
│     [Login]  [Reset]        │
│                             │
│  (pesan hasil login)        │
└─────────────────────────────┘
```

### Properties Komponen
- **JFrame**: 
  - Title: "Aplikasi Login"
  - Size: 400 x 300
  - defaultCloseOperation: EXIT_ON_CLOSE
  
- **txtUsername**: columns: 15
- **txtPassword**: columns: 15
- **lblPesan**: text: "" (kosong), foreground: red

---

## Implementasi Event Handling

### Event 1: Button Login (ActionPerformed)
```java
private void btnLoginActionPerformed(java.awt.event.ActionEvent evt) {
    // Ambil input dari text field
    String username = txtUsername.getText();
    String password = new String(txtPassword.getPassword());
    
    // Validasi input tidak boleh kosong
    if (username.isEmpty() || password.isEmpty()) {
        lblPesan.setText("Username dan Password tidak boleh kosong!");
        lblPesan.setForeground(Color.RED);
        return;
    }
    
    // Validasi login (hardcoded untuk demo)
    if (username.equals("admin") && password.equals("12345")) {
        lblPesan.setText("Login berhasil! Selamat datang, " + username);
        lblPesan.setForeground(Color.GREEN);
        
        // Disable form setelah login berhasil
        txtUsername.setEnabled(false);
        txtPassword.setEnabled(false);
        btnLogin.setEnabled(false);
        
    } else {
        lblPesan.setText("Login gagal! Username atau Password salah.");
        lblPesan.setForeground(Color.RED);
        
        // Kosongkan password
        txtPassword.setText("");
        txtPassword.requestFocus();
    }
}
```

### Event 2: Button Reset (ActionPerformed)
```java
private void btnResetActionPerformed(java.awt.event.ActionEvent evt) {
    // Kosongkan semua input
    txtUsername.setText("");
    txtPassword.setText("");
    lblPesan.setText("");
    
    // Enable kembali komponen
    txtUsername.setEnabled(true);
    txtPassword.setEnabled(true);
    btnLogin.setEnabled(true);
    
    // Focus ke username
    txtUsername.requestFocus();
}
```

### Event 3: Text Field Enter Key (Optional)
Agar user bisa login dengan menekan Enter di password field:

```java
private void txtPasswordActionPerformed(java.awt.event.ActionEvent evt) {
    // Trigger login saat tekan Enter
    btnLoginActionPerformed(evt);
}
```

### Penjelasan Kode
1. **txtPassword.getPassword()**: return char[], bukan String (lebih aman)
2. **setForeground(Color)**: mengubah warna text
3. **setEnabled(false)**: menonaktifkan komponen
4. **requestFocus()**: memberikan fokus ke komponen
5. **Validasi input**: cek apakah kosong sebelum proses
6. **Hardcoded credentials**: untuk demo, di real app gunakan database

### Pengembangan Lebih Lanjut
💡 Simpan data user di database  
💡 Enkripsi password  
💡 Tambahkan fitur "Lupa Password"  
💡 Batasi percobaan login (max 3x)  
💡 Pindah ke form utama setelah login berhasil  
💡 Tambahkan fitur "Remember Me"