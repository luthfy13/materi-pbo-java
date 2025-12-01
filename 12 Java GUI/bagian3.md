# Pengenalan GUI

---

## Apa itu GUI?

### GUI (Graphical User Interface)
- Interface berbasis grafis yang memungkinkan interaksi pengguna dengan program melalui elemen visual
- Menggunakan komponen seperti: window, button, menu, icon, textbox, dll

### CLI (Command Line Interface)
- Interface berbasis teks
- Interaksi melalui perintah keyboard
- Contoh: Command Prompt, Terminal

### Perbandingan
| GUI | CLI |
|-----|-----|
| User-friendly | Membutuhkan pengetahuan command |
| Visual & intuitif | Berbasis teks |
| Contoh: Word, Browser | Contoh: CMD, Terminal |

---

## Java Swing vs AWT

### AWT (Abstract Window Toolkit)
- Library GUI pertama di Java
- Komponen **heavyweight** (bergantung pada OS)
- Tampilan berbeda di setiap platform
- Komponen terbatas

### Swing
- Library GUI modern (bagian dari JFC - Java Foundation Classes)
- Komponen **lightweight** (ditulis sepenuhnya dalam Java)
- Tampilan konsisten di semua platform
- Lebih banyak komponen dan fleksibel
- Semua class Swing dimulai dengan huruf **J** (JFrame, JButton, JLabel, dll)

### Kenapa menggunakan Swing?
✓ Platform independent  
✓ Lebih banyak fitur  
✓ Customizable  
✓ MVC architecture