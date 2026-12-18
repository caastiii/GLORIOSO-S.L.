# GLORIOSO-S.L.
### 👥 <ins>TALDEKIDEAK:</ins>
### 👤 **Eleder** Uribelarrea Dorado.
### 👤 **Jokin** Castillejo Rubio.
### 👤 **Oxel** Lorente Osa.
---

## 📑 Aurkibidea

1. [Pisukide](#-pisukide)
   * [Teknologia](#️-teknologia)
   * [Instalazioa eta Abiaraztea](#-instalazioa-eta-abiaraztea)
   * [Sarbideak eta Demo Erabiltzaileak](#-sarbideak-eta-demo-erabiltzaileak)
   * [Bideen Dokumentazioa (Routes)](#️-bideen-dokumentazioa-routes)
   * [Testak Exekutatu](#-testak-exekutatu)
2. [Proiektuaren Balorazioa eta Ondorioak](#zer-aldatu-dugu-hasierako-planteamendutik)
   * [Zer aldatu dugu hasierako planteamendutik](#zer-aldatu-dugu-hasierako-planteamendutik)
   * [Izan ditugun errore larriak](#izan-ditugun-errore-larriak)
   * [Izan ditugun arazoak](#izan-ditugun-arazoak)
   * [Konponketak / Soluzioak](#konponketak--soluzioak)
   * [Gure ondorioak, zer ikasi dugu](#gure-ondorioak-zer-ikasi-dugu)


## 📑 Aurkibidea

| 1. [🏠 Pisukide](#-pisukide) | 2. [📝 Proiektuaren Balorazioa eta Ondorioak](#zer-aldatu-dugu-hasierako-planteamendutik) |
| :--- | :--- |
| • [🛠️ Teknologia](#️-teknologia)<br>• [🚀 Instalazioa eta Abiaraztea](#-instalazioa-eta-abiaraztea)<br>• [🔗 Sarbideak eta Demo Erabiltzaileak](#-sarbideak-eta-demo-erabiltzaileak)<br>• [🛣️ Bideen Dokumentazioa (Routes)](#️-bideen-dokumentazioa-routes)<br>• [🧪 Testak Exekutatu](#-testak-exekutatu)<br>• [👥 Taldea](#-taldea) | • [Zer aldatu dugu hasierako planteamendutik](#zer-aldatu-dugu-hasierako-planteamendutik)<br>• [Izan ditugun errore larriak](#izan-ditugun-errore-larriak)<br>• [Izan ditugun arazoak](#izan-ditugun-arazoak)<br>• [Konponketak / Soluzioak](#konponketak--soluzioak)<br>• [Gure ondorioak, zer ikasi dugu](#gure-ondorioak-zer-ikasi-dugu) |



# 🏠 Pisukide

Unibertsitateko ikasleek pisu partekatuetan dituzten eguneroko zereginak, gastuak eta koordinazioa modu bateratuan kudeatzeko web aplikazioa.

## 🛠️ Teknologia
* **Frontend:** React + Inertia.js
* **Backend:** Laravel
* **ERP / Datu-basea:** Odoo (`pisukide_oinarria`, `pisukide_zereginak`, `pisukide_gastuak`)
* **Ingurunea:** Docker & Docker Compose
* **Testak:** Pest & Vitest

## 🚀 Instalazioa eta Abiaraztea

1. **Errepositorioa klonatu:**
   ```bash
   git clone <errepositorioaren-urla>
   cd pisukide
   ```

2. **Ingurune-aldagaiak konfiguratu:**
   ```bash
   cp .env.example .env
   ```

3. **Edukiontziak altxatu (instalazio garbia):**
   ```bash
   docker compose up -d --build
   ```

4. **Odoo moduluak demo datuekin instalatu/eguneratu:**
   ```bash
   # Sartu hemen Odoo moduluak -u aukerarekin eguneratzeko komando zehatza
   ```

## 🔗 Sarbideak eta Demo Erabiltzaileak
* **Web Aplikazioa:** `http://localhost:8000`
* **Odoo Panela:** `http://localhost:8069`
* **AWS Produkzioa (S3tik aurrera):** `<url-a>`
* **Demo erabiltzailea:** `ikaslea@adibidea.eus` / `pasahitza123`

## 🛣️ Bideen Dokumentazioa (Routes)

| Metodoa | Bidea | Inertia Orria | Props-ak | Odoo Modelo / Metodoa |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/pisua` | `Flat/Dashboard` | `flat`, `members` | `pisukide.flat` (`search_read`) |
| `POST` | `/zereginak` | - | - | `pisukide.task` (`create`) |

## 🧪 Testak Exekutatu
* **Backend (Pest):** `docker compose exec app php artisan test`
* **Frontend (Vitest):** `docker compose exec app npm run test`

---

> [!IMPORTANT]
> ## ZER ALDATU DUGU HASIERAKO PLANTEAMENDUTIK

> [!CAUTION]
> ## IZAN DITUGUN ERRORE LARRIAK

> [!WARNING]
> ## IZAN DITUGUN ARAZOAK

> [!TIP]
> ## KONPONKETAK / SOLUZIOAK

> [!NOTE]
> ## GURE ONDORIOAK, ZER IKASI DUGU

---
