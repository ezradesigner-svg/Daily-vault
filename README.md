# Sandi Harian (Devvit Web)

Game puzzle harian: bobol brankas 4 simbol dalam 8 percobaan. Semua pemain mendapat sandi yang sama tiap hari (UTC).

## Menjalankan
```
npm install
npm run login
npx devvit init        # hubungkan ke app Devvit-mu (isi nama app jika diminta)
npm run dev            # playtest di subreddit uji
npm run deploy         # upload; lalu: npx devvit publish
```
Setelah terpasang, scheduler membuat postingan baru tiap tengah malam UTC. Moderator juga bisa membuat manual lewat menu subreddit.

## Catatan
- Sandi dihitung di server dan baru dikirim ke klien setelah game selesai.
- Seed sandi ada di kode. Jika repo dipublikasikan, pindahkan ke Devvit settings (secret) agar tidak bisa ditebak.
- Tema harian: Klasik, Hewan, Makanan, Antariksa bergantian tiap hari (ubah di `THEMES`).
- Flair streak (3, 7, 14, 30 hari) diberikan otomatis lewat `setUserFlair`; jika subreddit/izin belum mendukung, game tetap jalan tanpa flair.
- Fitur Reddit: nama pengguna, streak (Redis), papan peringkat harian (Redis sorted set), bagikan hasil tanpa spoiler sebagai komentar, postingan harian otomatis.
