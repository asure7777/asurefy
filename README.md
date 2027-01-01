<p align="center"><img src="docs/invite/logo.png" width="96" alt=""></p>
<h1 align="center">Asurefy</h1>
<p align="center">YouTube Music and SoundCloud in one light Windows player.<br>
<a href="https://github.com/asure7777/asurefy/releases/latest/download/Asurefy.zip"><b>Download for Windows</b></a> · <a href="PRIVACY.md">Privacy</a> · <a href="#türkçe">Türkçe</a></p>

https://github.com/user-attachments/assets/c10ed0b9-0378-4319-9531-42dd76dd53f7

Asurefy is a native program written in Rust. There is no built-in browser, so it stays light on memory and processor.

![Home page](images/home.png)

## Everything it does

**Music sources**
- Search YouTube Music and SoundCloud together, with results as you type
- Keep songs from both in the same playlists, likes and queue
- Songs, artists, albums and playlists; paste a link to open it directly
- Local files: mp3, m4a, flac, ogg, wav
- Live radio stations from around the world, by country and genre, with favourites
- No ads: only the audio stream is played
- Skips talking and sponsor parts in music videos (SponsorBlock)

**Playlists and library**
- Import playlists from Spotify, YouTube Music, YouTube and SoundCloud by link
- Bring in Spotify lists longer than 100 songs, and your Spotify likes, from the clipboard or a file. Spotify songs are matched and played from the other sources, not from Spotify itself
- Liked songs with search, sorting and shuffle play
- Your own playlists with cover pictures and suggestions that fit the list
- Reorder songs and playlists by dragging
- Undo for anything you remove
- Follow artists; artist pages with popular songs, albums, dates and similar artists
- Recently played

**Discover**
- New Song Radar, updated every day
- Weekly Discovery, new every Monday
- Weekly mixes based on the artists you listen to
- Song and artist radio, and similar songs when a list ends

**Sound**
- Slowed, Slowed + Reverb, Nightcore, Lo-Fi and Sped Up
- 8D audio, for headphones
- Bass Boost and a 10-band equalizer
- Even loudness between songs
- Choose the audio output
- Gapless playback, with the next songs prepared in advance
- Sleep timer that fades the music out

**Lyrics and downloads**
- Synced lyrics that follow the song
- Download one song, a whole playlist or all your liked songs, with name, album and cover inside the file

**Friends**
- Listen together: open a room, share the code, hear the same song at the same moment (up to 20 people)
- Add friends by username, invite link or from a room
- See what friends are playing, listen to the same song or join their room
- A profile with your picture, banner, playlists and top artists of the month
- Hide that you are online, or only what you are listening to
- Remove or block people

**Look**
- Seven themes: Graphite, Night, Ocean, Forest, Sunset, Purple Night, Silver
- Make your own themes, with your own background photo
- Colours that follow the cover of the song, or a locked theme

**Window and control**
- Mini player that stays on top
- Full screen
- Keeps playing in the tray, can start with Windows
- Continues from the same song and second when you reopen it
- Keyboard shortcuts and media keys (press `?` for the list)
- Discord status with the song and cover, can be hidden

**Account**
- Sign in with an email code or Discord, no password
- Likes, playlists, follows and themes are the same on every computer you use
- Sign out or delete your account at any time
- Updates itself, and accepts only signed versions

**Languages:** English, Turkish, German, Italian, Chinese, Japanese, Russian

| | |
|---|---|
| ![Search](images/search.png) | ![Sound modes](images/sound.png) |
| ![Lyrics](images/lyrics.png) | ![Listen together](images/together.png) |

## Install

1. Download [Asurefy.zip](https://github.com/asure7777/asurefy/releases/latest/download/Asurefy.zip).
2. Right-click it, choose **Extract All**, and pick a folder you will keep. Do not run it from inside the zip.
3. Open `Asurefy.exe`. Keep `yt-dlp.exe` next to it; YouTube songs need it.
4. Sign in with your email (you get a code, there is no password) or with Discord.

Needs 64-bit Windows 10 or 11.

### "Windows protected your PC"

Windows shows this for new programs that do not have a paid Microsoft-recognised certificate. If you downloaded Asurefy from this page, choose **More info**, then **Run anyway**. If you got the file from somewhere else, delete it and download it here.

## Updates

Asurefy updates itself. It accepts a new version only if the file carries the developer's signature.

## Uninstall

Turn off "Start with Windows" in Settings if you use it, close the program and delete its folder. To remove your data from the server as well, first use **Settings > Delete account**.

## Problems

Open an [issue](https://github.com/asure7777/asurefy/issues) with a screenshot and the text of `data/sorun.txt`. Never share the rest of the `data` folder: it contains your sign-in. If YouTube songs stop playing, use **Settings > Update yt-dlp** first.

## Please note

Asurefy is an independent project. It is not made, approved or supported by YouTube, SoundCloud, Spotify or Discord, and their names belong to them. Music stays the property of its owners. You are responsible for following the terms of the services you use and the law where you live. The songs and people in the pictures are made up.

---

## Türkçe

Asurefy, YouTube Music ve SoundCloud'u tek pencerede toplayan hafif bir Windows müzik çalardır. Rust ile yazıldı, içinde tarayıcı yoktur.

**Özellikler**

- **Kaynaklar:** YouTube Music ve SoundCloud'da birlikte arama, yerel dosyalar, canlı radyo. Reklam yok, konuşma ve sponsor bölümleri atlanır.
- **Kitaplık:** Beğeniler, kapaklı çalma listeleri, sürükleyerek sıralama, silineni geri alma, sanatçı takibi. Spotify, YouTube Music ve SoundCloud listelerini aktarma.
- **Keşif:** Her gün yenilenen Yeni Şarkı Radarı, her pazartesi Haftalık Keşif, haftalık sanatçı mixleri, şarkı ve sanatçı radyosu.
- **Ses:** Slowed, Slowed + Reverb, Nightcore, Lo-Fi, Sped Up, 8D ses, Bass Boost, 10 bantlı ekolayzer, eşit ses düzeyi, ses çıkışı seçimi, uyku zamanlayıcısı.
- **Sözler ve indirme:** Şarkıyla birlikte ilerleyen sözler; tek şarkıyı, çalma listesinin tamamını ya da bütün beğenileri indirme.
- **Arkadaşlar:** 20 kişiye kadar beraber dinleme, arkadaşların ne dinlediğini görme, davet bağlantısı, profil sayfası, gizlilik ayarları.
- **Görünüm:** Yedi hazır tema, kendi fotoğrafınla kendi teman, kapağa göre değişen renkler.
- **Pencere:** Mini oynatıcı, tam ekran, saat yanında çalmaya devam etme, Windows ile açılma, kaldığın yerden sürme, klavye kısayolları, Discord durumu.
- **Hesap:** Mail kodu ya da Discord ile giriş, her bilgisayarda aynı kitaplık, imzalı otomatik güncelleme.
- **Diller:** Türkçe, İngilizce, Almanca, İtalyanca, Çince, Japonca, Rusça.

**Kurulum**

1. [Asurefy.zip](https://github.com/asure7777/asurefy/releases/latest/download/Asurefy.zip) dosyasını indir.
2. Sağ tıkla, **Tümünü ayıkla** de, kalıcı bir klasör seç. Zip'in içinden açma.
3. `Asurefy.exe` dosyasını aç. `yt-dlp.exe` yanında kalmalı, YouTube şarkıları onunla çalar.
4. Mail adresinle (şifre yok, kod gelir) ya da Discord ile giriş yap. Dili giriş ekranının altından seçebilirsin.

**"Windows bilgisayarınızı korudu" yazısı:** Program ücretli bir Microsoft sertifikası taşımadığı için çıkar. Dosyayı bu sayfadan indirdiysen **Ek bilgi**, sonra **Yine de çalıştır** de. Başka yerden geldiyse sil ve buradan indir.

**Güncelleme:** Kendiliğinden gelir; yalnızca geliştiricinin imzasını taşıyan sürüm kabul edilir.

**Sorun olursa:** Ekran görüntüsü ve `data/sorun.txt` içindeki yazıyla [buradan](https://github.com/asure7777/asurefy/issues) bildir. `data` klasörünün geri kalanını kimseyle paylaşma, içinde hesap girişin var.

Asurefy bağımsız bir projedir; YouTube, SoundCloud, Spotify ve Discord ile bağlantısı yoktur. Gizlilik metni: [PRIVACY.md](PRIVACY.md#türkçe)
