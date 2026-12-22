<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Cuacaku: cuaca di lokasimu saat ini

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![BLoC](https://img.shields.io/badge/BLoC-1E88E5?style=flat-square)](#tech-stack)

Cuacaku membaca lokasi ponsel dan menampilkan cuaca saat ini dari OpenWeatherMap, dengan suhu, kondisi, matahari terbit, matahari terbenam, serta suhu terendah dan tertinggi hari itu.

**Bentuk produk:** aplikasi seluler Android dan iOS yang memakai lokasi dan API publik. Ini proyek belajar.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Cuaca adalah aplikasi kecil dengan dua ketergantungan luar, izin lokasi dan panggilan jaringan. Proyek ini menyambungkan keduanya lewat satu BLoC dengan status memuat, berhasil, dan gagal.

## Fitur

**Cuaca**
- Lokasi saat ini lewat geolocator.
- Suhu dan kondisi dengan ilustrasi yang sesuai.
- Matahari terbit, terbenam, serta suhu terendah dan tertinggi.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Beranda"]
    S --> B["WeatherBloc"]
    B --> G["geolocator"]
    B --> A["API OpenWeatherMap"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| Manajemen state | flutter_bloc (BLoC/Cubit) |
| Jaringan | weather (OpenWeatherMap) |
| Model data | Equatable |
| Antarmuka | intl |
| Fitur perangkat | geolocator |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar. Kunci API OpenWeatherMap tertulis di kode sumber; pindahkan ke konfigurasi build dan ganti kuncinya sebelum dipakai ulang.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.0 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/cuacaku.git
cd cuacaku
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
