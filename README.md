<p align="center">
  <img src="images/cover.jpg" alt="Police MDT for Unturned" width="100%">
</p>

<h1 align="center">Police MDT for Unturned</h1>

<p align="center">
  A Mobile Data Terminal for police on <b>RocketMod</b> roleplay servers.<br>
  Free · English &amp; Turkish · No database required
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the plugin</b></a> &nbsp;·&nbsp; <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3849046021"><b>🧩 UI mod on the Steam Workshop</b></a>
</p>

---

## Features

- **Live character portraits:** the officer's own character is shown live in the tablet, rendered by the player's own game. Nearby people you look up are shown live too.
- **Citizens & criminal records:** everyone who has joined the server, with filters and a detail panel showing balance, unpaid debt, total fines, warrant status, licenses and criminal record.
- **Citations & fines:** pick offenses, the fine is taken from the balance right away, unpaid fines are paid later with `/payfine`. Works with Uconomy or Unturned experience.
- **Warrants & wanted list:** officers are notified when a wanted person joins the city.
- **Backup calls:** one button sends your location to every officer on duty and marks it on their map.
- **Vehicle lookup, incident reports, notes, licenses** and a **ranked roster** with badges.
- **Discord webhooks for every action:** 18 events, each to its own channel or all to one.
- **Rocket permissions:** police, ranks and supervisors from Rocket groups, or managed in game with `/pd`.
- **Your choice of storage:** a single data file by default, MySQL / MariaDB if you want it.
- **English & Turkish, 3 UI sizes:** every player picks their own in the tablet's settings.

## Screenshots

| Dashboard | Citizens |
|---|---|
| ![Dashboard](images/dashboard.jpg) | ![Citizens](images/citizens.jpg) |

| Criminal record | Writing a citation |
|---|---|
| ![Record](images/record_tr.jpg) | ![Citation](images/citation_tr.jpg) |

| Vehicle lookup | Units |
|---|---|
| ![Vehicle](images/vehicle_tr.jpg) | ![Units](images/units_tr.jpg) |

## Quick install

1. Download `miavw_MDT_v1.0.zip` from [Releases](../../releases/latest).
2. Copy `Rocket/Plugins/miavw.Mdt.dll` to your server's `Rocket/Plugins/` folder.
3. Add the MDT UI Workshop mod **[3849046021](https://steamcommunity.com/sharedfiles/filedetails/?id=3849046021)** to `File_IDs` in your server's `WorkshopDownloadConfig.json`. Players download it automatically.
4. Start the server. Give officers the `mdt.police` permission or add them with `/pd add <player>`.

The full guide (configuration, MySQL setup, webhooks, permissions, commands) is in the `README.md` inside the download.

## Commands

| Command | What |
|---|---|
| `/mdt` | Open the tablet |
| `/pd add · remove · rank · list` | Roster management |
| `/backup` | Call for backup |
| `/payfine` | Pay your unpaid fines |

## License

Free to use on your own servers. Do not modify, decompile, reupload, redistribute or sell the plugin or its UI mod. See [LICENSE.txt](LICENSE.txt).

---

<details>
<summary><b>Türkçe</b></summary>

### Unturned için Polis MDT

RocketMod roleplay sunucuları için polis tableti. Ücretsiz, Türkçe ve İngilizce, veritabanı gerektirmez.

- **Canlı karakter portreleri:** polisin kendi karakteri tablette canlı görünür, görüntüyü oyuncunun kendi oyunu çizer.
- **Vatandaşlar ve sabıka kaydı:** şehre girmiş herkes; bakiye, borç, cezalar, aranma, ruhsatlar ve sabıka kaydıyla.
- **Tutanak ve para cezası** (Uconomy ya da deneyim puanı), **aranma emirleri**, **tek tuşla destek çağrısı**.
- **Araç sorgu, olay raporları, notlar, ruhsatlar** ve rütbeli **kadro**.
- **Her eylem için Discord webhook'u**, **Rocket izinleriyle polis**, dosya ya da MySQL ile kayıt.

**Kurulum:** [Releases](../../releases/latest) kısmından zip'i indir, `miavw.Mdt.dll` dosyasını `Rocket/Plugins/` klasörüne koy, Workshop modunu (**[3849046021](https://steamcommunity.com/sharedfiles/filedetails/?id=3849046021)**) `WorkshopDownloadConfig.json` içindeki `File_IDs` listesine ekle, sunucuyu aç. Ayrıntılı kurulum zip'in içindeki README'de.

**Lisans:** kendi sunucularında ücretsiz kullanabilirsin. Değiştirmek, açmak, yeniden yüklemek, dağıtmak ve satmak yasaktır. Bkz. [LICENSE.txt](LICENSE.txt).

</details>

<p align="center"><sub>Created by miavw</sub></p>
