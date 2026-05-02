Berikut adalah dokumen spesifikasi teknis dan implementasi kode Flutter untuk aplikasi monitoring sensor dan kontrol LED menggunakan Firebase Realtime Database.

---

## Dokumen Spesifikasi Teknis: ESIOT Monitor

### 1. Ringkasan Proyek
Aplikasi **ESIOT Monitor** adalah aplikasi Android berbasis Flutter yang dirancang untuk memantau data lingkungan (suhu dan kelembapan) secara *real-time* dan mengontrol perangkat keras (LED) melalui Firebase Realtime Database.

### 2. Fitur Utama
*   **Autentikasi Otomatis:** Melakukan login di latar belakang menggunakan kredensial yang tersimpan di variabel sistem.
*   **Monitoring Real-time:** Menampilkan data suhu dan kelembapan yang diperbarui secara otomatis saat ada perubahan pada database.
*   **Kontrol Toggle LED:** Tombol interaktif untuk mengubah status LED antara menyala (1) dan mati (0).

### 3. Skema Database (Firebase Realtime Database)
Struktur data diatur dalam node utama `esiot-db` sebagai berikut:

| Path | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `/esiot-db/sensor/suhu` | `float` | Data temperatur dalam Celsius. |
| `/esiot-db/sensor/kelembapan` | `float` | Data kelembapan dalam persentase. |
| `/esiot-db/kontrol/led` | `integer` | Status LED (0: Mati, 1: Hidup). |

### 4. Alur Pengguna (User Flow)
1.  **Inisialisasi:** Aplikasi terbuka dan menjalankan fungsi `signInAnonymously` atau `signInWithEmailAndPassword` secara internal.
2.  **Dashboard:** Setelah berhasil login, pengguna diarahkan ke layar utama.
3.  **Sinkronisasi:** Aplikasi mendengarkan (*listen*) perubahan pada path `/sensor`. UI akan diperbarui secara otomatis tanpa *refresh*.
4.  **Aksi:** Pengguna menekan tombol "Toggle LED". Aplikasi membaca nilai saat ini, membalikkan nilainya, dan menulis kembali ke path `/kontrol/led`.

---

## Implementasi Kode Flutter

Pastikan Anda telah menambahkan dependensi berikut pada `pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^latest_version
  firebase_auth: ^latest_version
  firebase_database: ^latest_version
```

### Script Aplikasi (`main.dart`)

```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:firebase_database/firebase_database.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  runApp(const ESIOTApp());
}

class ESIOTApp extends StatelessWidget {
  const ESIOTApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(primarySwatch: Colors.blue, useMaterial3: true),
      home: const DashboardScreen(),
    );
  }
}

class DashboardScreen extends StatefulWidget {
  const DashboardScreen({super.key});

  @override
  State<DashboardScreen> createState() => _DashboardScreenState();
}

class _DashboardScreenState extends State<DashboardScreen> {
  // Variabel Kredensial
  final String _email = "user@example.com"; 
  final String _password = "password123";

  final DatabaseReference _dbRef = FirebaseDatabase.instance.ref("esiot-db");
  bool _isLoggedIn = false;
  int _ledStatus = 0;

  @override
  void initState() {
    super.initState();
    _loginAndSync();
  }

  // Proses Autentikasi Internal
  Future<void> _loginAndSync() async {
    try {
      await FirebaseAuth.instance.signInWithEmailAndPassword(
        email: _email,
        password: _password,
      );
      setState(() {
        _isLoggedIn = true;
      });
    } catch (e) {
      debugPrint("Login Error: $e");
    }
  }

  // Fungsi Toggle LED
  void _toggleLed() async {
    final newStatus = _ledStatus == 0 ? 1 : 0;
    await _dbRef.child("kontrol/led").set(newStatus);
  }

  @override
  Widget build(BuildContext context) {
    if (!_isLoggedIn) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }

    return Scaffold(
      appBar: AppBar(title: const Text("ESIOT Dashboard"), centerTitle: true),
      body: Padding(
        padding: const EdgeInsets.all(20.0),
        child: Column(
          children: [
            // Stream Builder untuk Monitoring Sensor
            StreamBuilder(
              stream: _dbRef.child("sensor").onValue,
              builder: (context, snapshot) {
                if (snapshot.hasData && snapshot.data!.snapshot.value != null) {
                  Map<dynamic, dynamic> data = snapshot.data!.snapshot.value as Map<dynamic, dynamic>;
                  return Row(
                    mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                    children: [
                      _buildSensorCard("Suhu", "${data['suhu']}°C", Icons.thermostat),
                      _buildSensorCard("Lembap", "${data['kelembapan']}%", Icons.water_drop),
                    ],
                  );
                }
                return const CircularProgressIndicator();
              },
            ),
            const SizedBox(height: 40),
            // Stream Builder untuk Kontrol LED
            StreamBuilder(
              stream: _dbRef.child("kontrol/led").onValue,
              builder: (context, snapshot) {
                if (snapshot.hasData && snapshot.data!.snapshot.value != null) {
                  _ledStatus = snapshot.data!.snapshot.value as int;
                  return Column(
                    children: [
                      Icon(
                        Icons.lightbulb,
                        size: 100,
                        color: _ledStatus == 1 ? Colors.yellow : Colors.grey,
                      ),
                      const SizedBox(height: 20),
                      ElevatedButton(
                        onPressed: _toggleLed,
                        style: ElevatedButton.styleFrom(
                          backgroundColor: _ledStatus == 1 ? Colors.redAccent : Colors.green,
                          foregroundColor: Colors.white,
                          padding: const EdgeInsets.symmetric(horizontal: 40, vertical: 15),
                        ),
                        child: Text(_ledStatus == 1 ? "MATIKAN LED" : "HIDUPKAN LED"),
                      ),
                    ],
                  );
                }
                return const Text("Memuat status LED...");
              },
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildSensorCard(String label, String value, IconData icon) {
    return Card(
      elevation: 4,
      child: Container(
        width: 140,
        padding: const EdgeInsets.all(20),
        child: Column(
          children: [
            Icon(icon, size: 40, color: Colors.blue),
            const SizedBox(height: 10),
            Text(label, style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
            Text(value, style: const TextStyle(fontSize: 20)),
          ],
        ),
      ),
    );
  }
}
```

### Catatan Penting:
1.  **Keamanan:** Meskipun email dan password diletakkan di variabel, pastikan akun tersebut sudah terdaftar di **Firebase Authentication Console** agar aturan `.read` dan `.write` mengizinkan akses.
2.  **Struktur Data:** Kode di atas mengasumsikan data di Firebase mengikuti hierarki yang Anda berikan. Jika node `esiot-db` belum ada, aplikasi akan menunggu data tersebut tersedia.
3.  **UI:** Desain menggunakan `Card` untuk sensor dan `Icon` dinamis yang berubah warna berdasarkan status database untuk memberikan *feedback* visual yang jelas kepada pengguna.