<p align="center"><img src="docs/davet/logo.png" width="96" alt=""></p>
<h1 align="center">Asurefy</h1>
<p align="center">YouTube Music and SoundCloud in one light Windows player.<br>
<a href="https://github.com/asure7777/asurefy/releases/latest/download/Asurefy.zip"><b>Download for Windows</b></a> · <a href="PRIVACY.md">Privacy</a> · <a href="#türkçe">Türkçe</a></p>

![Home page](images/home.png)

Asurefy is a native program written in Rust. There is no built-in browser, so it stays light on memory and processor.

## What it does

- **One library.** Search YouTube Music and SoundCloud together, and keep songs from both in the same playlists and queue. Local files and live radio work too.
- **Bring your playlists.** Paste a Spotify, YouTube Music or SoundCloud playlist link. Spotify songs are matched and played from the other two; Asurefy does not play from Spotify itself.
- **Sound modes.** Slowed, Slowed + Reverb, Nightcore, Lo-Fi, Sped Up, 8D audio, Bass Boost and an equalizer.
- **Listen together.** Open a room, share the code, hear the same song at the same moment.
- **Friends and profiles.** See what your friends are playing, if they allow it.
- **Discover.** Weekly mixes and a daily radar of new songs, based on what you play.
- **Themes.** Seven built in, or make your own with your own photo.
- **And:** synced lyrics, mini player, sleep timer, song downloads, optional Discord status.
- **Languages:** English, Turkish, German, Italian, Chinese, Japanese, Russian.

| | |
|---|---|
| ![Search](images/search.png) | ![Sound modes](images/sound.png) |
| ![Lyrics](images/lyrics.png) | ![Listen together](images/together.png) |

## Install

1. Download [Asurefy.zip](https://github.com/asure7777/asurefy/releases/latest/download/Asurefy.zip).
2. Right-click it, choose **Extract All**, and pick a folder you will keep. Do not run it from inside the zip.
3. Open `asurefy.exe`. Keep `yt-dlp.exe` next to it; YouTube songs need it.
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

**Kurulum**

1. [Asurefy.zip](https://github.com/asure7777/asurefy/releases/latest/download/Asurefy.zip) dosyasını indir.
2. Sağ tıkla, **Tümünü ayıkla** de, kalıcı bir klasör seç. Zip'in içinden açma.
3. `asurefy.exe` dosyasını aç. `yt-dlp.exe` yanında kalmalı, YouTube şarkıları onunla çalar.
4. Mail adresinle (şifre yok, kod gelir) ya da Discord ile giriş yap. Dili giriş ekranının altından seçebilirsin.

**"Windows bilgisayarınızı korudu" yazısı:** Program ücretli bir Microsoft sertifikası taşımadığı için çıkar. Dosyayı bu sayfadan indirdiysen **Ek bilgi**, sonra **Yine de çalıştır** de. Başka yerden geldiyse sil ve buradan indir.

**Güncelleme:** Kendiliğinden gelir; yalnızca geliştiricinin imzasını taşıyan sürüm kabul edilir.

**Sorun olursa:** Ekran görüntüsü ve `data/sorun.txt` içindeki yazıyla [buradan](https://github.com/asure7777/asurefy/issues) bildir. `data` klasörünün geri kalanını kimseyle paylaşma, içinde hesap girişin var.

Asurefy bağımsız bir projedir; YouTube, SoundCloud, Spotify ve Discord ile bağlantısı yoktur. Gizlilik metni: [PRIVACY.md](PRIVACY.md#türkçe)
