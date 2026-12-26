<div align="center">

<table width="100%">
<tr>
<td align="center"><a href="https://github.com/losogudok/freemanvpn-geoip">FreemanVPN GeoIP</a></td>
<td align="center"><a href="https://github.com/losogudok/freemanvpn-geosite"><b>🌐 FreemanVPN Geosite</b></a></td>
<td align="center"><a href="https://github.com/losogudok/freemanvpn-routing">FreemanVPN Routing</a></td>
</tr>
<tr>
<td align="center"><img src="https://img.shields.io/github/downloads/losogudok/freemanvpn-geoip/total.svg" alt="Downloads"> <img src="https://data.jsdelivr.com/v1/package/gh/losogudok/freemanvpn-geoip/badge" alt="jsDelivr"></td>
<td align="center"><img src="https://img.shields.io/github/downloads/losogudok/freemanvpn-geosite/total.svg" alt="Downloads"> <img src="https://data.jsdelivr.com/v1/package/gh/losogudok/freemanvpn-geosite/badge" alt="jsDelivr"></td>
<td align="center"><img src="https://img.shields.io/github/stars/losogudok/freemanvpn-routing.svg" alt="Stars"> <img src="https://img.shields.io/badge/Happ-blue.svg" alt="Happ"> <img src="https://img.shields.io/badge/Mihomo-grey.svg" alt="Mihomo"> <img src="https://img.shields.io/badge/Incy-darkgreen.svg" alt="Incy"></td>
</tr>
</table>

# 🌐 FreemanVPN Geosite

**Генерирует `geosite.dat` и рулсеты для Mihomo/sing-box**
**с категоризированными списками доменов для маршрутизации трафика РФ/РБ**

</div>

---

## 📥 Форматы и скачивание

<details open>
<summary><b>geosite.dat (V2Ray/Xray)</b></summary>

<table width="100%">
<thead><tr><th align="left">Источник</th><th align="left">Ссылка</th></tr></thead>
<tbody>
<tr><td>🔗 GitHub Releases</td><td><a href="https://github.com/losogudok/freemanvpn-geosite/releases/latest/download/geosite.dat">https://github.com/losogudok/freemanvpn-geosite/releases/latest/download/geosite.dat</a></td></tr>
<tr><td>⚡ jsDelivr CDN</td><td><a href="https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/geosite.dat">https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/geosite.dat</a></td></tr>
</tbody>
</table>

</details>

<details>
<summary><b>🔶 Mihomo (.list / .mrs) и 🟣 sing-box (.srs)</b></summary>

<table width="100%">
<thead><tr><th align="left">Формат</th><th align="left">Шаблон ссылки</th></tr></thead>
<tbody>
<tr><td>🔶 Mihomo (.list, полная категория)</td><td><a href="https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/mihomo/">https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/mihomo/{категория}.list</a></td></tr>
<tr><td>🔶 Mihomo (.mrs, только domain/full)</td><td><a href="https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/mihomo/">https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/mihomo/{категория}.mrs</a></td></tr>
<tr><td>🟣 sing-box (.srs)</td><td><a href="https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/sing-box/">https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite/release/sing-box/{категория}.srs</a></td></tr>
</tbody>
</table>

Для полной категории Mihomo используйте `.list` с `behavior: classical` и `format: text`.
Формат MRS поддерживает только доменные правила: `.mrs` содержит `domain:` и `full:`,
а `keyword:` и `regexp:` сохраняются в полной `.list`. Это важно для `spotify`,
`github`, `private` и `category-geoblock-ru`; для них замените провайдер `.mrs` на `.list`.
Правила без префикса считаются доменными суффиксами в обоих клиентах.

```yaml
rule-providers:
  spotify:
    type: http
    behavior: classical
    format: text
    url: https://cdn.jsdelivr.net/gh/losogudok/freemanvpn-geosite@release/mihomo/spotify.list
    path: ./ruleset/spotify.list
    interval: 86400
rules:
  - RULE-SET,spotify,DIRECT
```

</details>

---

## 📋 Категории

### 🇷🇺 Россия

<table width="100%">
<thead><tr><th align="left">Категория</th><th align="left">Описание</th><th align="left">Назначение</th></tr></thead>
<tbody>
<tr><td><code>whitelist</code></td><td>Белый список доменов</td><td>Обязательный список в любом случае, direct</td></tr>
<tr><td><code>category-ru</code></td><td>Российские домены и сервисы</td><td>Расширение для whitelist, используется для не-БС хостов, direct</td></tr>
<tr><td><code>category-geoblock-ru</code></td><td>Геоблокированный RU контент</td><td>Серверная маршрутизация РУ сервер->Зарубеж</td></tr>
</tbody>
</table>

### 🌍 Сервисы

<table width="100%">
<thead><tr><th align="left">Категория</th><th align="left">Описание</th><th align="left">Назначение</th></tr></thead>
<tbody>
<tr><td><code>apple</code></td><td>Apple сервисы</td><td>В direct, фикс пуш-уведомлений</td></tr>
<tr><td><code>google-play</code></td><td>Google Play</td><td>В proxy, ТСПУ</td></tr>
<tr><td><code>google-deepmind</code></td><td>Google DeepMind / AI</td><td>Серверная маршрутизация РУ сервер->Зарубеж</td></tr>
<tr><td><code>microsoft</code></td><td>Microsoft сервисы</td><td>В direct, экономия трафика, фикс пушей</td></tr>
<tr><td><code>github</code></td><td>GitHub</td><td>Proxy, Борьба с ТСПУ и банами РКН</td></tr>
<tr><td><code>telegram</code></td><td>Telegram</td><td>Proxy, Борьба с ТСПУ и банами РКН</td></tr>
<tr><td><code>youtube</code></td><td>YouTube</td><td>Proxy, Борьба с ТСПУ и банами РКН</td></tr>
<tr><td><code>twitch</code></td><td>Twitch</td><td>Все домены twitch, если есть twitch-ads - в direct</td></tr>
<tr><td><code>twitch-ads</code></td><td>Twitch</td><td>Отключает рекламу, поднимает качество до 1080p+ - только в proxy</td></tr>
<tr><td><code>pinterest</code></td><td>Pinterest</td><td>Убираем рекламу на сервисе, direct</td></tr>
<tr><td><code>spotify</code></td><td>Spotify</td><td>Все домены Spotify, direct</td></tr>
<tr><td><code>spotify-auth</code></td><td>Сайт и авторизация Spotify</td><td>Proxy, правило выше spotify</td></tr>
<tr><td><code>proxy</code></td><td>Кастомные домены через VPN</td><td>Proxy, правило выше direct и geoip:direct</td></tr>
</tbody>
</table>

### 🎮 Игры

<table width="100%">
<thead><tr><th align="left">Категория</th><th align="left">Описание</th><th align="left">Назначение</th></tr></thead>
<tbody>
<tr><td><code>steam</code></td><td>Steam</td><td>В direct, экономия трафика, снижение пинга</td></tr>
<tr><td><code>epic-games</code></td><td>Epic Games Store</td><td>В direct, экономия трафика, снижение пинга</td></tr>
<tr><td><code>riot</code></td><td>Riot Games (LoL, Valorant)</td><td>В direct, экономия трафика, снижение пинга</td></tr>
<tr><td><code>escapefromtarkov</code></td><td>Escape from Tarkov</td><td>В direct, нужен для входа в любой гео-аккаунт в игре</td></tr>
<tr><td><code>faceit</code></td><td>FaceIT</td><td>В direct, расширяет список доступных серверов сервиса</td></tr>
<tr><td><code>blizzard</code></td><td>Battle.net и игры Blizzard</td><td>В direct, снижение пинга и работа без отключения VPN</td></tr>
</tbody>
</table>

### ⚙️ Прочее

<table width="100%">
<thead><tr><th align="left">Категория</th><th align="left">Описание</th><th align="left">Назначение</th></tr></thead>
<tbody>
<tr><td><code>category-ads</code></td><td>Рекламные домены</td><td>В block, реклама в VK/Mail.Ru</td></tr>
<tr><td><code>win-spy</code></td><td>Windows телеметрия/слежка (~377)</td><td>В block, слежка</td></tr>
<tr><td><code>private</code></td><td>Приватные/внутренние сети</td><td>Только директ, обязательный</td></tr>
<tr><td><code>torrent</code></td><td>Торрент-трекеры и DHT</td><td>Блок, работает не на 100%</td></tr>
</tbody>
</table>

---

## 🛠 Использование с Xray/V2Ray

```json
{
  "routing": {
    "rules": [
      {
        "type": "field",
        "domain": ["geosite:category-ru"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "domain": ["geosite:win-spy"],
        "outboundTag": "block"
      }
    ]
  }
}
```

---

## 🔧 Инструменты сборки

- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) — компилятор geosite.dat для Xray
- [Mihomo](https://github.com/MetaCubeX/mihomo) — конвертация в .mrs формат
- [sing-box](https://github.com/SagerNet/sing-box) v1.12.12 — компиляция в .srs формат
- `buildtools/build_rulesets.py` — общий разбор исходников и сборка `.mrs`, полных `.list` и `.srs`
- `python3 -m unittest discover -s buildtools -p 'test_*.py' -v` — проверки реального сопоставления доменов и загрузки всех категорий (нужны `mihomo` и `sing-box`)
- `buildtools/deduplicate.py` — ручная дедупликация доменов через DNS-резолвинг и сверку с GeoIP

## 📅 Обновления

> Файлы обновляются **при каждом пуше в master** и автоматически триггерят обновление [freemanvpn-routing](https://github.com/losogudok/freemanvpn-routing)

## 🔗 Связанные проекты

- [freemanvpn-geoip](https://github.com/losogudok/freemanvpn-geoip) — IP-диапазоны
- [freemanvpn-routing](https://github.com/losogudok/freemanvpn-routing) — готовые конфиги роутинга
