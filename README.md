# GLORIOSO-S.L.
### 👥 <ins>TALDEKIDEAK:</ins>
### 👤 **Eleder** Uribelarrea Dorado.
### 👤 **Jokin** Castillejo Rubio.
### 👤 **Oxel** Lorente Osa.
---


---
> [!IMPORTANT]
> Morado: Datos clave.
> ## ZER ALDATU DUGU HASIERAKO PLANTEAMENDUTIK

> [!CAUTION]
> Rojo: Peligros o errores críticos.
> ## IZAN DITUGUN ERRORE LARRIAK

> [!WARNING]
> Amarillo: Advertencias.
> ## IZAN DITUGUN ARAZOAK

> [!TIP]
> Verde: Consejos útiles.
> ## KONPONKETAK / SOLUZIOAK

> [!NOTE]
> Azul: Información destacada.
> ## GURE ONDORIOAK, ZER IKASI DUGU

```diff
+ Este texto aparecerá con fondo/letra verde
- Este texto aparecerá con fondo/letra roja
```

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

## 👥 Taldea
* **Taldearen izena:** <ins>GLORIOSO-S.L.</ins>
* **Kideak:** 👤 **Eleder** Uribelarrea Dorado, 👤 **Jokin** Castillejo Rubio eta 👤 **Oxel** Lorente Osa.
