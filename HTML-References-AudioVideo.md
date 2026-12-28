---
date: 2026-12-27
title: "HTML References Audio/Video"
group: "HTML"
sorts: 144
terms: "programing"
owner: Maritza Rafaliandra Yudhistira
description: "A discussion of the methods, properties, and events used to get information about <audio> and <video>."
---

## General
HTML5 DOM menyediakan 3 komponen untuk mengelola elemen audio dan video, yaitu *methods*, *properties*, dan *events* yang dapat digunakan melalui JavaScript.

### HTML Audio/Video Methods
Fungsi yang digunakan untuk menjalankan tindakan tertentu pada elemen audio video.
| Method | Fungsi |
| ------ | ------ |
| `addtextTrack()` | Menambahkan jalur teks baru pada audio atau video |
| `canPlayType()` | Memeriksa apakah browser dapat memutar jenis audio atau video tertentu |
| `load()` | Memuat ulang elemen audio dan video |
| `play()' | Memulai pemutaran audio dan video |
| `pause()` | Menghentikan sementara pemutaran audio atau video |

### HTML Audio/Video Properties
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

### HTML Audio/Video Events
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

## Attribute
### Perbedaan Methods, Properties, dan Events
| Komponen | Kegunaan | Contoh |
| -------- | -------- | ------ |
| Methods | Menjalankan tindakan pada media | `play()`, `pause()`, `load()` |
| Properties | Mendapatkan atau mengubah informasi media | `currentTime`, `volume`, `duration` |
| Events | Mendeteksi perubahan pada media | `play`, `pause`, `ended` |

### Elemen HTML yang digunakan
1. `<sudio>` untuk menambahkan media audio ke halaman web
2. `<video>` untuk menambahkan media video ke halaman web
3. JavaSCript digunakan untuk mengakses *methods, properties, events*

### Catatan Penggunaan
1. Nama *methods, properties, events* diperhatikan kapital dan nonkapitalnya, memiliki fungsi berbeda tapi dapat digunakan bersamaan.
2. `videoTracks` berstatus *deprecated* sehingga tidak disarankan dipakai.

## Example
Bagian Example tidak disertakan karena pada halaman tidak tersedia.

## Security and Privacy
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Technical Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility
Bagian Compayibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). *HTML Audio/Video DOM Reference.* Retrieved December 27, 2026, from https://www.w3schools.com/tags/ref_av_dom.asp 
