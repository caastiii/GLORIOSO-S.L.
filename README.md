<table align="right">
  <tr>
    <th colspan="3">👥 TALDEKIDEAK</th>
  </tr>
  <tr>
    <td align="center">👤 Eleder Uribelarrea Dorado</td>
    <td align="center">👤 Jokin Castillejo Rubio</td>
    <td align="center">👤 Oxel Lorente Osa</td>
  </tr>
</table>

<h1>
  <img src="images/LOGO.png" alt="Logo Glorioso S.L." width="90" align="middle" />
  GLORIOSO S.L.
</h1>

---

## 📑 Aurkibidea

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

## 1. Sarrera

Unibertsitateko ikasleek pisu partekatuetan dituzten eguneroko zereginak, gastuak eta koordinazioa modu bateratuan kudeatzeko web aplikazio integrala. _(3 kideko taldea garenez, aukerako istorio guztiak —PK-16tik PK-20ra— garatuko ditugu)._

- **Zereginak:** Etxeko garbiketa eta mantentze txandak.
- **Gastuak eta Ordainketak:** Erosketak eta fakturak modu garden eta eraginkorrean banatzea.
- **Koordinazio orokorra:** Pisukideen arteko komunikazioa, erosketa-zerrenda eta iragarki-taula.

---

## 2. User profila

Aplikazioaren erabiltzaile nagusiak **pisu partekatuetan bizi diren unibertsitateko ikasleak** dira.

- **Beharrak:** Etxeko zereginen banaketa justua, gastu partekatuen kontrol argia (nork nori zenbat zor dion jakitea) eta etxebizitzaren kudeaketa zentralizatua mugikorretik zein ordenagailutik.
- **Erabiltzaile profilak / Rolak:**
  - **Pisukide administratzailea (Sortzailea):** Pisua sortzen du, gonbidapenak kudeatzen ditu eta zeregin/gastu orokorrak konfiguratzen ditu.
  - **Pisukide arrunta:** Pisura batzen da, bere zereginak eginda markatzen ditu eta gastuak erregistratzen ditu.
  - **Bisitaria (Erregistratu gabea):** Hasiera-orria, lege-informazioa eta _Pisukide bila_ iragarkiak kontsulta ditzake.

---

## 3. Taldearen Antolaketa (Scrum)

Astero **Scrum Master** rola txandakatzen dugu (daily-a gidatu, taula eguneratu eta asteko akta idazteko):

| Sprinta                       | Datak          | Scrum Master            |
| :---------------------------- | :------------- | :---------------------- |
| **Sprint 0** (Aurreproiektua) | Abe 18 - Urt 8 | `[Taldekidearen izena]` |
| **Sprint 1**                  | Urt 11 - 15    | `[Taldekidearen izena]` |
| **Sprint 2**                  | Urt 18 - 22    | `[Taldekidearen izena]` |
| **Sprint 3**                  | Urt 25 - 29    | `[Taldekidearen izena]` |
| **Sprint 4**                  | Ots 1 - 5      | `[Taldekidearen izena]` |
| **Sprint 5** (Itxiera)        | Ots 18 - 19    | `[Taldekidearen izena]` |

> **AA (Adimen Artifiziala) erabilera:** Erronkako semaforo-arauak jarraitzen ditugu (S0-S1 berdean soilik; S2tik aurrera horia PR bakoitzean erregistratuta).

---

## 4. Nabigazio mapa

_(Sartu hemen aplikazioaren orrialdeen arteko fluxua eta hierarkia erakusten duen diagrama edo irudia)_

![Nabigazio mapa](./docs/images/nabigazio-mapa.png)

---

## 5. Krokisa

Aplikazioaren wireframe edo zirriborroak (Figma diseinu-sistemaren oinarria):

### 5.1. Mobila

_(Sartu hemen mugikorrerako diseinatutako pantailen krokisen irudiak)_
![Krokisa Mobila](./docs/images/krokisa-mobila.png)

### 5.2. Eskritorioa

_(Sartu hemen ordenagailurako diseinatutako pantailen krokisen irudiak)_
![Krokisa Eskritorioa](./docs/images/krokisa-eskritorioa.png)

---

## 6. Estilo gida

### 6.1. Koloreak

### Kolore-paleta eta erabilera

| Kolorea                            | Kodea     | Funtzioa webgunean                  | Non aplikatu                                                                         |
| :--------------------------------- | :-------- | :---------------------------------- | :----------------------------------------------------------------------------------- |
| <img src="images/%23ffffffff.png"> | `#ffffff` | **Oinarrizko atzeko planoa (% 60)** | Orriaren atzeko plano nagusia eta testua hondo ilunen gainean.                       |
| <img src="images/%23193b6a.png">   | `#193b6a` | **Egitura eta izenburuak (% 30)**   | Izenburu nagusiak (H1, H2), goiko nabigazio-barra eta ertz nabarmenak.               |
| <img src="images/%230b2540.png">   | `#0b2540` | **Irakurketa eta itxiera**          | Paragrafo luzeak (beltz puruak baino gutxiago nekatzen du) eta orri-oina (_footer_). |
| <img src="images/%233fb4e5.png">   | `#3fb4e5` | **Azentua eta ekintza (% 10)**      | Botoi nagusiak (CTA), estekak, ikono garrantzitsuak eta hautatutako elementuak.      |
| <img src="images/%23dbebfa.png">   | `#dbebfa` | **Atal alternoen hondoa**           | Testigantza-eremuak, informazio-kutxak edo txandakako atalen atzeko planoak.         |
| <img src="images/%23306a9a.png">   | `#306a9a` | **Interakzioa (_Hover_)**           | Sagua botoien gainetik pasatzean hartzen duten kolorea eta bigarren mailako ikonoak. |

### 6.2. Tipografia

- **Izenburuak eta botoiak:** `[Montserrat]`
- **Azpiizenburuak eta aipuak:** `[Lato]`
- **Paragrafo nagusiak:** `[Open Sans]`
- **Taulak, prezioak eta formularioak:** `[Roboto]`

### 6.3. Ikonoak

- **Liburutegia:** `[Adib. Lucide React / Heroicons]` — Interfaze osoan estilo homogeneoa mantentzeko.

### 6.4. Botoiak

- **Botoi nagusia (Primary):** Beteta, ertz biribilduekin eta `focus-visible` egoera argiarekin teklatu bidezko nabigaziorako.
- **Botoi sekundarioa (Secondary / Outline):** Ertzarekin, ezeztatzeko edo bigarren mailako ekintzetarako.

### 6.5. Irudiak

- Formatu optimizatuak (`.webp` / `.svg`) errendimendua (Core Web Vitals) bermatzeko.
- Irudi guztiek `alt` atributu deskribatzailea dute irisgarritasuna betetzeko.

---

## 7. Prototipoa

Figman garatutako diseinu interaktiboa eta osagaien sistema:

- 🔗 **Figma Prototipo Interaktiboa:** `[Sartu hemen Figmako prototipoaren esteka zuzena]`

---

## 8. Teknologia

- **Frontend:** React + Inertia.js
- **Backend:** Laravel
- **ERP / Datu-basea:** Odoo (`pisukide_oinarria`, `pisukide_zereginak`, `pisukide_gastuak`)
- **Azpiegitura eta Garapen-ingurunea:** Docker, Docker Compose eta AWS (S3tik aurrera)
- **Testak:** Pest (Laravel) & Vitest + React Testing Library (React)

---

## 9. Irisgarritasuna

Webgunea **WCAG 2.1 AA** eta **RD 1112/2018** araudiei jarraituz garatu da:

- **Teklatu bidezko nabigazioa eta fokua:** Elementu interaktibo guztiak `Tab` teklarekin eskuragarri daude eta fokuaren adierazle bisual argia dute.
- **Semantika eta egitura:** Izenburuen hierarkia logikoa (`h1` - `h6`) eta formularioetako `label` etiketak behar bezala lotuta.
- **Kontrastea eta multimedia:** Kolore-kontraste egokia eta irudi guztietan `alt` testu alternatiboak.
- **Auditoria:** Lighthouse irisgarritasun puntuazioa **$\ge 90$** eta taldeen arteko auditoria gurutzatua eginda (Sprint 5).

---

## 10. Testak eta Kalitate-kontrolak

- **Backend testak (Pest + `assertInertia`):**
  ```bash
  docker compose exec app php artisan test
  ```
- **Frontend testak (Vitest + React Testing Library):**
  ```bash
  docker compose exec app npm run test
  ```
- **SEO eta Errendimendua:** Orrialde publikoetan Lighthouse SEO $\ge 90$, `robots.txt`, `sitemap.xml`, datu egituratuak (JSON-LD) eta Core Web Vitals optimizatuta.

---

## 11. Instalazioa eta Abiaraztea

_(Sprint 1etik aurrera exekutagarri — instalazio garbi batetik abiatuta)_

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

---

## 12. Sarbideak eta Demo Erabiltzaileak (Demo)

- **Web Aplikazioa (Lokal):** `http://localhost:8000`
- **Odoo Panela (Lokal):** `http://localhost:8069`
- **AWS Produkzioa (S3tik aurrera):** `[Sartu AWS-ko URL publikoa]`
- **Demo erabiltzailea:** `[Sartu demo emaila]` / `[Sartu demo pasahitza]`

---

## 13. Proiektuaren Balorazioa eta Ondorioak

_(Atal hau erronkan zehar eta Sprint 5eko itxieran osatuko dugu)_

> [!IMPORTANT]
>
> ### 13.1. Zer aldatu dugu hasierako planteamendutik
>
> - [Idatzi hemen aurreproiektutik azken bertsiora egindako aldaketa nagusiak]

> [!CAUTION]
>
> ### 13.2. Izan ditugun arazo eta erroreak
>
> - [Idatzi hemen garapenean zehar sortutako blokeo edo errore garrantzitsuenak]

> [!TIP]
>
> ### 13.3. Konponketak eta soluzioak
>
> - [Azaldu hemen aurreko arazoei nola egin diezun aurre]

> [!NOTE]
>
> ### 13.4. Gure ondorioak: zer ikasi dugu
