# Requirements Document

## Introduction

Website interaktif bertema panjat tebing (*climbing wall*) yang memungkinkan pengguna memilih karakter, lalu mengendalikan karakter tersebut memanjat dinding virtual dengan cara mengklik atau menekan *holds* (pegangan) yang tersedia. Website ini dirancang untuk menjadi pengalaman visual yang menarik dan responsif di browser.

---

## Glossary

- **Game**: Keseluruhan aplikasi website interaktif panjat tebing ini.
- **Player**: Pengguna yang sedang menjalankan Game.
- **Character**: Karakter visual (avatar) yang dikendalikan Player untuk memanjat Climbing_Wall.
- **Character_Selector**: Antarmuka yang menampilkan daftar Character yang tersedia untuk dipilih Player sebelum sesi bermain dimulai.
- **Climbing_Wall**: Dinding vertikal virtual tempat Character memanjat, berisi sekumpulan Holds.
- **Hold**: Pegangan individual pada Climbing_Wall yang dapat diklik atau ditekan oleh Player untuk menggerakkan Character.
- **Route**: Urutan Holds yang membentuk jalur dari bawah ke puncak Climbing_Wall.
- **Session**: Satu sesi bermain yang dimulai setelah Player memilih Character hingga Character mencapai puncak atau Player mengulang permainan.
- **Renderer**: Komponen yang menggambar ulang state visual Game di layar.
- **Input_Handler**: Komponen yang mendeteksi dan memproses klik atau sentuhan Player pada Hold.
- **Animator**: Komponen yang menjalankan animasi perpindahan Character dari satu Hold ke Hold berikutnya.

---

## Requirements

### Requirement 1: Pemilihan Karakter

**User Story:** Sebagai Player, saya ingin memilih karakter sebelum bermain, sehingga saya bisa bermain dengan karakter yang saya sukai.

#### Acceptance Criteria

1. THE Character_Selector SHALL menampilkan minimal 3 pilihan Character yang berbeda secara visual — masing-masing dengan nama unik dan ilustrasi yang berbeda — saat halaman pertama kali dimuat.
2. WHEN Player mengklik salah satu Character di Character_Selector, THE Character_Selector SHALL menandai hanya Character tersebut sebagai karakter yang dipilih dengan perubahan state visual yang dapat dibedakan (misalnya border aktif, warna latar berbeda, atau ikon centang), dan SHALL membatalkan pilihan Character lain yang sebelumnya dipilih.
3. WHEN Player telah memilih Character dan mengklik tombol mulai, THE Game SHALL memulai Session dengan Character yang dipilih dan menampilkan Climbing_Wall.
4. IF Player mengklik tombol mulai tanpa memilih Character, THEN THE Character_Selector SHALL menampilkan pesan error yang terlihat di viewport saat ini yang meminta Player untuk memilih Character terlebih dahulu, dan SHALL tidak memulai Session.
5. THE Character_Selector SHALL menampilkan nama teks dan ilustrasi gambar untuk setiap Character sehingga setiap pilihan dapat dibedakan satu sama lain tanpa bergantung pada warna saja.

---

### Requirement 2: Tampilan Climbing Wall

**User Story:** Sebagai Player, saya ingin melihat dinding panjat yang menarik secara visual, sehingga saya merasa terlibat dalam pengalaman bermain.

#### Acceptance Criteria

1. THE Renderer SHALL menampilkan Climbing_Wall secara vertikal dengan tinggi minimal tiga kali tinggi viewport sehingga Player perlu melakukan scroll ke atas untuk melihat seluruh dinding.
2. THE Renderer SHALL menempatkan minimal 15 Hold pada Climbing_Wall dengan posisi yang tidak saling tumpang tindih, di mana setiap Hold memiliki setidaknya satu Hold lain yang dapat dijangkau dari posisinya.
3. WHEN Character berpindah ke sebuah Hold, THE Renderer SHALL menampilkan Hold yang sudah dikunjungi dengan warna isian (fill) yang berbeda dari Hold yang belum dikunjungi, sehingga kedua status dapat dibedakan tanpa bergantung pada warna saja.
4. WHILE Session berlangsung, THE Renderer SHALL menampilkan Character tepat di atas Hold terakhir yang diklik Player; pada awal Session, Character SHALL ditempatkan di Hold paling bawah.
5. WHEN posisi Character berubah, THE Renderer SHALL memperbarui indikator ketinggian (progress) sebagai persentase dari tinggi total Climbing_Wall yang telah dicapai Character, dibulatkan ke bilangan bulat terdekat.

---

### Requirement 3: Mekanisme Memanjat (Klik Hold)

**User Story:** Sebagai Player, saya ingin menggerakkan karakter dengan mengklik holds di dinding, sehingga saya bisa mengendalikan jalur panjatan karakter secara interaktif.

#### Acceptance Criteria

1. WHEN Player mengklik atau menekan sebuah Hold yang dapat dijangkau, THE Input_Handler SHALL meneruskan perintah perpindahan ke Animator dalam satu siklus event loop.
2. WHEN Input_Handler meneruskan perintah perpindahan, THE Animator SHALL menggerakkan Character dari Hold saat ini ke Hold tujuan dalam durasi yang dihitung secara linear antara 300 milidetik (jarak minimum antar Hold) hingga 600 milidetik (jarak maksimum antar Hold yang masih dapat dijangkau).
3. THE Game SHALL mendefinisikan Hold sebagai "dapat dijangkau" apabila Hold tersebut berjarak tidak lebih dari dua Hold tetangga (langkah) dari posisi Character saat ini, di mana satu langkah adalah Hold yang bersebelahan langsung.
4. IF Player mengklik Hold yang tidak dapat dijangkau, THEN THE Input_Handler SHALL memicu efek visual pada Hold tersebut selama 200–400 milidetik dan SHALL tidak mengubah posisi Character.
5. WHILE Animator sedang menjalankan animasi perpindahan, THE Input_Handler SHALL mengabaikan semua klik dan sentuhan dari Player hingga animasi selesai sepenuhnya.
6. WHEN Character tiba di Hold teratas Climbing_Wall (Hold dengan koordinat Y paling tinggi), THE Game SHALL menampilkan pesan kemenangan kepada Player.

---

### Requirement 4: Umpan Balik Visual dan Animasi

**User Story:** Sebagai Player, saya ingin mendapatkan umpan balik visual yang jelas saat berinteraksi dengan holds, sehingga pengalaman bermain terasa responsif dan menyenangkan.

#### Acceptance Criteria

1. WHEN Player mengarahkan kursor ke sebuah Hold yang dapat dijangkau, THE Renderer SHALL menampilkan perubahan opacity atau ukuran yang dapat dibedakan secara visual pada Hold tersebut; WHEN kursor meninggalkan Hold, THE Renderer SHALL mengembalikan Hold ke tampilan semula.
2. WHEN Character berhasil berpindah ke Hold baru, THE Animator SHALL memainkan animasi gerakan memanjat pada sprite Character yang berlangsung selama durasi perpindahan yang ditetapkan.
3. WHEN Character mendarat di Hold baru setelah animasi perpindahan selesai, THE Renderer SHALL menampilkan efek partikel atau debu pada posisi Hold selama 300–600 milidetik.
4. WHEN Character secara fisik tiba di Hold puncak Climbing_Wall dan animasi perpindahan selesai, THE Renderer SHALL menampilkan animasi kemenangan pada Character dan overlay pesan kemenangan dalam satu siklus render yang sama.
5. IF Player mengklik Hold yang tidak dapat dijangkau, THEN THE Renderer SHALL memainkan animasi *shake* selama 200–400 milidetik pada Hold tersebut sebagai umpan balik negatif.

---

### Requirement 5: Kontrol Sesi dan Pengulangan

**User Story:** Sebagai Player, saya ingin dapat mengulang permainan atau kembali memilih karakter, sehingga saya bisa mencoba lagi dengan cara yang mudah.

#### Acceptance Criteria

1. WHILE Session berlangsung, THE Game SHALL menampilkan tombol "Restart" yang dapat diklik Player kapan saja.
2. WHEN Player mengklik tombol "Restart", THE Game SHALL memindahkan Character kembali ke Hold awal (Hold paling bawah) dan mengatur ulang semua Hold ke status belum dikunjungi tanpa memuat ulang halaman browser.
3. WHILE Session berlangsung, THE Game SHALL menampilkan tombol "Ganti Karakter" yang dapat diklik Player kapan saja.
4. WHEN Player mengklik tombol "Ganti Karakter", THE Game SHALL menghentikan Session saat ini dan menampilkan Character_Selector; THEN THE Character_Selector SHALL memungkinkan Player memilih Character baru.
5. WHEN Character secara fisik mencapai Hold puncak Climbing_Wall, THE Game SHALL menampilkan overlay kemenangan yang menampilkan dua tombol: "Main Lagi" dan "Ganti Karakter"; overlay ini SHALL memblokir interaksi dengan Hold di bawahnya selama ditampilkan.

---

### Requirement 6: Responsivitas dan Aksesibilitas

**User Story:** Sebagai Player, saya ingin memainkan website ini di berbagai ukuran layar dan perangkat, sehingga pengalaman bermain tetap nyaman di desktop maupun perangkat mobile.

#### Acceptance Criteria

1. THE Renderer SHALL menyesuaikan ukuran Climbing_Wall dan Hold secara proporsional terhadap lebar viewport sehingga setiap Hold memiliki area sentuh minimal 44×44 CSS piksel pada layar dengan lebar minimal 320px.
2. WHEN Player menyentuh sebuah Hold pada perangkat mobile, THE Input_Handler SHALL memproses peristiwa sentuhan tersebut dan memicu aksi game yang identik dengan aksi yang dipicu oleh klik mouse pada desktop.
3. WHEN navigasi halaman dimulai, THE Game SHALL menyelesaikan pemuatan seluruh aset (gambar karakter dan elemen dinding) dalam waktu tidak lebih dari 3 detik pada koneksi broadband standar (10 Mbps).
4. WHILE Session berlangsung pada perangkat dengan RAM ≥ 2 GB dan prosesor quad-core, THE Renderer SHALL menjaga laju *frame rate* animasi minimal 30 FPS.
5. WHERE elemen Hold dan tombol interaktif dirender ke DOM, THE Game SHALL menyediakan atribut `aria-label` yang mendeskripsikan fungsi atau posisi elemen tersebut sehingga dapat diidentifikasi oleh screen reader.
