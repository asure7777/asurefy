# Privacy

Last changed: 31 December 2026 · [Türkçe](#türkçe)

Asurefy has no ads and no tracking. It does not sell your data. An account is needed to use it, and this page says what is kept and who receives what.

## Kept on the account server

The account server runs on [Supabase](https://supabase.com/privacy).

- Your email address, used to sign you in. Other users never see it. If you sign in with Discord, also your Discord account number, name and picture address.
- Your username, display name, picture and profile page. Your friends see them; a person you send a request to sees your name and picture.
- Your library: likes, playlists and their covers, followed artists and your own themes. Only your account can read it. It is not end-to-end encrypted, so the developer could technically reach it.
- Your friends, requests and blocks.
- While the program is open: that you are online, the song you are playing and your open room. Only friends see it. Hide it in Settings. Only the latest state is kept, not a history.

## Kept on your computer

Your listening history, settings, downloaded songs and sign-in are in the `data` folder next to the program. The sign-in is encrypted for your Windows user. The list of artists you played most this month is worked out on your computer and is shown to friends on your profile page.

## Other services the program contacts

Like any website, these see your IP address.

| Service | When | What it receives |
|---|---|---|
| YouTube, SoundCloud | Search, covers, playing | What you search for and play |
| Spotify | You paste a Spotify link | The link |
| lrclib.net | You open lyrics | Song and artist name |
| SponsorBlock (sponsor.ajay.app) | A YouTube song is prepared | Two bytes of a scrambled video number, not the song itself |
| radio-browser.info and the station | You use live radio | What you search for and play |
| Public Nostr relays | You are in a listening room | Encrypted room messages they cannot read |
| Cloudflare Turnstile | You ask for an email code | A robot check in your browser |
| Discord | You sign in with Discord; you play a song while the Discord app is open | The sign-in; the song, shown on your Discord profile. This is on by default, hide it in Settings |
| GitHub | Every few hours | A check for a new version |
| Gmail | You ask for an email code | Your email address and the code |

## Deleting your data

**Settings > Delete account** removes your profile, library, covers and friends from the server at once. Deleting the program folder removes everything on your computer. Copies in the hosting provider's own backups or logs may remain for a limited time.

## Questions

Open an [issue](https://github.com/asure7777/asurefy/issues). Issues are public, so do not write personal details there.

---

# Türkçe

Asurefy'de reklam ve izleme yoktur, verilerin satılmaz. Program hesapla kullanılır.

**Hesap sunucusunda (Supabase) duranlar**

- Mail adresin; yalnızca giriş içindir, başka kullanıcılar görmez. Discord ile girersen Discord hesap numaran, adın ve resminin adresi.
- Kullanıcı adın, görünen adın, resmin ve profil sayfan. Arkadaşların görür; istek gönderdiğin kişi adını ve resmini görür.
- Kitaplığın: beğeniler, çalma listeleri ve kapakları, takip ettiklerin, kendi temaların. Yalnızca senin hesabın okur. Uçtan uca şifreli değildir, yani geliştirici teknik olarak erişebilir.
- Arkadaşların, isteklerin ve engellediklerin.
- Program açıkken çevrimiçi olduğun, çaldığın şarkı ve açık odan. Yalnızca arkadaşların görür, Ayarlar'dan gizlenir. Geçmiş tutulmaz, yalnızca son durum durur.

**Bilgisayarında duranlar:** Dinleme geçmişin, ayarların, indirdiğin şarkılar ve girişin programın yanındaki `data` klasöründedir. Bu ay en çok dinlediğin sanatçılar bilgisayarında hesaplanır ve profil sayfanda arkadaşlarına görünür.

**Bağlanılan diğer servisler** yukarıdaki tablodadır: YouTube, SoundCloud, Spotify (yalnızca bağlantı yapıştırınca), lrclib.net (şarkı sözü), SponsorBlock, radio-browser.info ve radyo kanalı, Nostr aktarıcıları (şifreli oda iletileri), Cloudflare Turnstile (robot kontrolü), Discord (Discord uygulaman açıkken çaldığın şarkı profilinde görünür; baştan açıktır, Ayarlar'dan gizlenir), GitHub (güncelleme) ve Gmail (giriş kodu). Hepsi IP adresini görür.

**Silme:** Ayarlar > Hesabı sil, sunucudaki profilini, kitaplığını, kapaklarını ve arkadaşlarını hemen siler. Barındırma firmasının kendi yedek ve kayıtlarında kopyalar sınırlı bir süre kalabilir.
