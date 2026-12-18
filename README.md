# GLORIOSO S.L.
### 👥 <ins>TALDEKIDEAK:</ins>
* 👤 **Eleder** Uribelarrea Dorado.
* 👤 **Jokin** Castillejo Rubio.
* 👤 **Oxel** Lorente Osa.

---

## 📑 Aurkibidea

## Aurkibidea

## Aurkibidea

## Aurkibidea

## Aurkibidea

1. [Sarrera](#1-sarrera)
2. [User profila](#2-user-profila)
3. [Taldearen Antolaketa (Scrum)](#3-taldearen-antolaketa-scrum)
4. [Nabigazio mapa](#4-nabigazio-mapa)
5. [Krokisa](#5-krokisa)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;5.1. [Mobila](#51-mobila)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;5.2. [Eskritorioa](#52-eskritorioa)
6. [Estilo gida](#6-estilo-gida)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;6.1. [Koloreak](#61-koloreak)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;6.2. [Tipografia](#62-tipografia)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;6.3. [Ikonoak](#63-ikonoak)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;6.4. [Botoiak](#64-botoiak)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;6.5. [Irudiak](#65-irudiak)
7. [Prototipoa](#7-prototipoa)
8. [Teknologia](#8-teknologia)
9. [Bideen Dokumentazioa (Routes)](#9-bideen-dokumentazioa-routes)
10. [Irisgarritasuna](#10-irisgarritasuna)
11. [Testak eta Kalitate-kontrolak](#11-testak-eta-kalitate-kontrolak)
12. [Instalazioa eta Abiaraztea](#12-instalazioa-eta-abiaraztea)
13. [Sarbideak eta Demo Erabiltzaileak (Demo)](#13-sarbideak-eta-demo-erabiltzaileak-demo)
14. [Proiektuaren Balorazioa eta Ondorioak](#14-proiektuaren-balorazioa-eta-ondorioak)<br>
    &nbsp;&nbsp;&nbsp;&nbsp;14.1. [Zer aldatu dugu hasierako planteamendutik](#141-zer-aldatu-dugu-hasierako-planteamendutik)<br>
    &nbsp;&nbsp;&nbsp;&nbsp;14.2. [Izan ditugun arazo eta erroreak](#142-izan-ditugun-arazo-eta-erroreak)<br>
    &nbsp;&nbsp;&nbsp;&nbsp;14.3. [Konponketak eta soluzioak](#143-konponketak-eta-soluzioak)<br>
    &nbsp;&nbsp;&nbsp;&nbsp;14.4. [Gure ondorioak: zer ikasi dugu](#144-gure-ondorioak-zer-ikasi-dugu)
15. [Edukien lizentzia](#15-edukien-lizentzia)
16. [Kudeaketa eta Diseinu Estekak](#16-kudeaketa-eta-diseinu-estekak)
17. [Bibliografia eta webgrafia](#17-bibliografia-eta-webgrafia)






---

# 🏠 Pisukide

Unibertsitateko ikasleek pisu partekatuetan dituzten eguneroko zereginak, gastuak eta koordinazioa modu bateratuan kudeatzeko web aplikazio integrala. *(3 kideko taldea garenez, aukerako istorio guztiak —PK-16tik PK-20ra— garatuko ditugu).*

## 🔗 Kudeaketa eta Diseinu Estekak
* **GitHub Projects (Backlog eta Taula):** `[Sartu GitHub Projects-en esteka]`
* **Figma (Diseinu-sistema eta Prototipoa):** `[Sartu Figmako esteka]`
* **Dokumentazioa eta Aktak:** `/docs` karpetan eskuragarri.

## 🛠️ Teknologia
* **Frontend:** React + Inertia.js
* **Backend:** Laravel
* **ERP / Datu-basea:** Odoo (`pisukide_oinarria`, `pisukide_zereginak`, `pisukide_gastuak`)
* **Azpiegitura eta Garapen-ingurunea:** Docker, Docker Compose eta AWS (S3tik aurrera)
* **Testak:** Pest (Laravel) & Vitest + React Testing Library (React)

## 🔄 Taldearen Antolaketa (Scrum)
Astero **Scrum Master** rola txandakatzen dugu (daily-a gidatu, taula eguneratu eta asteko akta idazteko):

| Sprinta | Datak | Scrum Master |
| :--- | :--- | :--- |
| **Sprint 0** (Aurreproiektua) | Abe 18 - Urt 8 | `[Taldekidearen izena]` |
| **Sprint 1** | Urt 11 - 15 | `[Taldekidearen izena]` |
| **Sprint 2** | Urt 18 - 22 | `[Taldekidearen izena]` |
| **Sprint 3** | Urt 25 - 29 | `[Taldekidearen izena]` |
| **Sprint 4** | Ots 1 - 5 | `[Taldekidearen izena]` |
| **Sprint 5** (Itxiera) | Ots 18 - 19 | `[Taldekidearen izena]` |

> **AA (Adimen Artifiziala) erabilera:** Erronkako semaforo-arauak jarraitzen ditugu (S0-S1 berdean soilik; S2tik aurrera horia PR bakoitzean erregistratuta).

## 🚀 Instalazioa eta Abiaraztea
*(Sprint 1etik aurrera exekutagarri — instalazio garbi batetik abiatuta)*

1. **Errepositorioa klonatu:**
   ```bash
   git clone [Sartu hemen zuen GitHub errepositorioaren URL zehatza]
   cd [errepositorioaren-karpeta]
   ```

2. **Ingurune-aldagaiak konfiguratu:**
   ```bash
   cp .env.example .env
   ```

3. **Edukiontziak altxatu (Docker Compose):**
   ```bash
   docker compose up -d --build
   ```

4. **Odoo moduluak demo datuekin instalatu/eguneratu (`-u`):**
   ```bash
   # [Sartu hemen zuen docker compose exec komandoa Odoo moduluak eguneratzeko]
   ```

## 🌐 Sarbideak eta Demo Erabiltzaileak
* **Web Aplikazioa (Lokal):** `http://localhost:8000`
* **Odoo Panela (Lokal):** `http://localhost:8069`
* **AWS Produkzioa (S3tik aurrera):** `[Sartu AWS-ko URL publikoa]`
* **Demo erabiltzailea:** `[Sartu demo emaila]` / `[Sartu demo pasahitza]`

## 🛣️ Bideen Dokumentazioa (Routes)
*(Sprint bakoitzeko Planning-ean diseinatutako bideak hemen eguneratuko dira)*

| Sprint | Metodoa | Bidea (URL) | Inertia Orria | Props-ak | Odoo Modelo / Metodoa |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `S1` | `GET` | `/` | `Welcome` | `-` | `-` |
| `S1` | `[...]` | `[...]` | `[...]` | `[...]` | `[...]` |

## 🧪 Testak eta Kalitate-kontrolak
* **Backend testak (Pest + `assertInertia`):**
  ```bash
  docker compose exec app php artisan test
  ```
* **Frontend testak (Vitest + React Testing Library):**
  ```bash
  docker compose exec app npm run test
  ```
* **Irisgarritasuna eta SEO:** WCAG (RD 1112/2018) irizpideak betetzen ditu (Lighthouse Irisgarritasuna $\ge 90$ eta SEO $\ge 90$).

---

# 📝 Proiektuaren Balorazioa eta Ondorioak
*(Atal hau erronkan zehar eta Sprint 5eko itxieran osatuko dugu)*

> [!IMPORTANT]
> ## Zer aldatu dugu hasierako planteamendutik
> * [Idatzi hemen aurreproiektutik azken bertsiora egindako aldaketa nagusiak]

> [!CAUTION]
> ## Izan ditugun arazo eta erroreak
> * [Idatzi hemen garapenean zehar sortutako blokeo edo errore garrantzitsuenak]

> [!TIP]
> ## Konponketak eta soluzioak
> * [Azaldu hemen aurreko arazoei nola egin diezun aurre]

> [!NOTE]
> ## Gure ondorioak: zer ikasi dugu
> * [Laburbildu hemen talde mailan eta teknikoki ikasitakoa]
