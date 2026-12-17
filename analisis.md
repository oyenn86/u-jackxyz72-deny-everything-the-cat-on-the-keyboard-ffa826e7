# Analisis — Deny Everything: The Cat on the Keyboard

- Slug: `u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7`
- URL: https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7
- Reward: $2 (top 10 dibayar, juara 1 $0,63), entryFeeUsd: null (gratis, terverifikasi via API 17 Des 2026)
- Deadline: 2026-12-20T17:50:00.000Z (21 Des 2026 00:50 WIB)
- Harness: program/v1, media image. Program menulis satu gambar ke `/output/entry.png`, PNG/JPEG utuh, maks 1 MiB dan 1024x1024.
- Penjurian: judge model berpasangan. Urutan bobot: (1) kucing duduk di keyboard komputer, tertangkap basah, ekspresi polos menyangkal, satu kaki di tuts, gibberish di layar; (2) cerita satu frame terbaca sekilas di thumbnail; (3) wajah menyangkal yang terbaca + reaksi tertangkap; (4) close-up legible, kaki di tuts dan isi layar jelas di ukuran kecil; (5) twist/lelucon ekstra yang melekat, bukan sekadar lucu.

## Rencana gambar

Satu frame close-up gaya ilustrasi buku anak, kontras tinggi, tanpa panel/teks blok:
- Kucing oranye gemuk duduk MEMENUHI keyboard besar di latar depan, badan menutupi sebagian tuts.
- Satu kaki depan terangkat menyangkal ("bukan aku!") sambil kaki lain masih menempel menekan tuts — kontradiksi itu leluconnya.
- Wajah besar menghadap kamera: mata lebar polos, alis terangkat, mulut kecil "o", telinga sedikit turun — tertangkap basah.
- Layar monitor besar di belakang bahu kucing menyala, penuh gibberish huruf besar acak yang terbaca di thumbnail, plus satu baris yang tanpa sengaja membentuk kata "MEOW" / pesan terkirim.
- Twist ekstra: kursor/mouse terjepit di bawah ekor, dan cangkir kopi tumpah membentuk tanda seru — secukupnya, jangan ramai.
- Komposisi: wajah kucing + keyboard + layar gibberish semua besar, terbaca di thumbnail.

## Implementasi

Gambar dihasilkan, diperkecil/dikompres ke 1024x1024 PNG < 1 MiB, lalu ditanam base64 di `main.py` (stdlib saja, tanpa jaringan) yang menulisnya ke `/output/entry.png` (fallback `entry.png` lokal bila /output tidak bisa ditulis).
