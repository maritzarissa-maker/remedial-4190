---
title: "HTML Audio or Video"
desc: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis elit erat, bibendum quis eleifend id."
thumbnail: "asset/thumbnail.webp"
author: 
  - name: "Maritza Rafaliandra Yudhistira"
    role: "writer"
  - name: "John Doe"
    role: "tester"
published: "2026-12-08"
modified: "2026-12-08"
category:
  - "linux"
  - "package"
  - "tech"
tags:
  - "noctalia"
  - "wayland"
  - "linux desktop"
---

## A. HTML Audi dan Video DOM Reference
HTML5 DOM menyediakan 3 komponen utama untuk mengelola audio dan video, yaitu:
1. **Methods**: Fungsi yang digunakan untuk menjalankan tindakan tertentu pada audio atau video
2. **Properties**: atribut digunakan untuk mendapatkan atau mengubah informasi dari audio dan video
3. **Events**: peristiwa yang terjadi saat audio dan video mengalami perubahan tertentu
Ketiganya dapat digunakan melalui JavaScript untuk mengatur `<audio>` dan `<video>`.

## B. HTML Audio atau Video Methods
Fungsi yang digunakan untuk menjalankan tindakan tertentu pada elemen audio video.
| Method | Fungsi |
| ------ | ------ |
| `addtextTrack()` | Menambahkan jalur teks baru pada audio atau video |
| `canPlayType()` | Memeriksa apakah browser dapat memutar jenis audio atau video tertentu |
| `load()` | Memuat ulang elemen audio dan video |
| `play()' | Memulai pemutaran audio dan video |
| `pause()` | Menghentikan sementara pemutaran audio atau video |

## C. HTML Audio/Video Properties
Bagian yang digunakan untuk mendapatkan informasi dari audio atau video.
| Property | Fungsi |
| -------- | ------ |
| `audioTracks` | Mengembalikan daftar jalur audio yang tersedia |
| `autoplay` | Menentukan apakah media diputar otomatis setelah dimuat |
| `buffered` | Menampilkan bagian media yang sudah dimuat ke buffer |
| `controller` | Mengembalikkan objek pengontrol media |
| `controls` | Mengatur apakah kontrol media play dan pause ditampilkan |
| `crossOrigin` | Mengatur konfigurasi CORS pada media |
| `currentSrc` | Mengembalikan alamat UR: media yang sedang digunakan |
| `currentTime` | Mengatur posisi pemutaran media dalam detik |
| `defaultMuted` | Mengatur apakah media dalam kondisi mute secara default |
| `defaultPlaybackRate` | Mengatur kecepatan pemutaran default |
| `duration` | Mengembalikan durasi dalam detik |
| `ended` | Mengetahui apakah pemutaran media sudah selesai |
| `error` | Mengembalikkan informasi kesalahan pada media |
| `loop` | Mengatur apakah media diputar kembali setelah selesai |
| `mediaGroup` | Mengatur kelompok media yang saling berhubungan |
| `muted` | Mengatur apakah suara dimatikan |
| `networkState` | Mengetahui kondisi jaringan media |
| `paused` | Mengatahui apakah media sedang dijeda |
| `playbackrate` | Mengatur kecepatan pemutaran media |
| `played` | Mengembalikkan bagian media yang sudah pernah diputar |
| `preload` | Mengatur apakah media perlu dimuat ketika halaman dibuka |
| `readyState` | Mengetahui kondisi kesiapan media untuk diputar |
| `seekable` | Mengembalikan bagian media yang dapat dipilih atau dituju |
| `seeking` | Mengetahui apakah pengguna sedang berpindah posisi pemutaran |
| `src` | Mengatur sumber file media |
| `startDate` | Mengembalikan objek Date yang menunjukkan pergeseran waktu media |
| `textTracks` | Mengembalikkan daftar jalur teks yang tersedia |
| `videoTracks` | Property untuk jalur video yang sudah tidak disarankan untuk digunakan |
| `volume` | Mengatur tingkat volume media |

## D. HTML Audio/Video Events
Peristiwa yang terjadi ketika audio atau video melakukan tindakan tertentu.
| Event | Fungsi |
| ----- | ------ | 
| `abort` | Terjadi ketika proses pemuatan video atau audio dibatalkan |
| `canplay` | Terjadi ketika browser sudah dapat mulai memutar media |
| `canplaythrough` | Terjadi ketika browser memperkirakan media dapat diputar sampai selesai tanpa berhenti |
| `durationchange` | Terjadi ketika durasi media berubah |
| `emptied` | Terjadi ketika daftar putar media menjadi kosong |
| `ended` | Terjadi ketika pemutaran media selesai |
| `error` | Terjadi ketika muncul kesalahan saat memutar media |
| `loadeddata` | Terjadi ketika browser sudah memuat frame media saat ini |
| `loadedmetadata` | Terjadi ketika metadata media sudah dimuat |
| `loadstart` | Terjadi ketika browser mulai mencari media |
| `pause` | Terjadi ketika audio atau video dijeda |
| `play` | Terjadi ketika pemutaran media dimulai atau tidak sedang dijeda |
| `playing` | Terjadi ketika media mulai diputar kembali setelah sebelumnya dijeda karena buffering |
| `progress` | Terjadi ketika browser sedang mengunduh data media |
| `ratechange` | Terjadi ketika kecepatan pemutaran berubah |
| `seeked` | Terjadi ketika pengguna selesai berpindah ke posisi pemutaran yang baru |
| `seeking` | Terjadi ketika pengguna mulai berpindah ke posisi pemutaran yang baru |
| `stalled` | Terjadi ketika browser membutuhkan data media, tetapi data tersebut belum tersedia |
| `suspend` | Terjadi ketika browser sengaja menghentikan sementara proses pengambilan data media |
| `timeupdate` | Terjadi ketika posisi waktu pemutaran berubah |
| `volumechange` | Terjadi ketika volume media berubah |
| `waiting` | Terjadi ketika video berhenti sementara karena membutuhkan data untuk memutar frame berikutnya |
