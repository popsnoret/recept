# Dina recept

<p align="center">
  <img src="screenshots/login.png" width="250" />
  <img src="screenshots/home.png" width="250" />
</p>

## Om appen

Dina recept är en app där du kan samla dina recept på ett ställe. Du kan skapa ett konto, lägga till egna recept, redigera dem och spara favoriter. Recepten sparas på ditt konto så att du enkelt hittar dem igen. Appen har en egen backend och databas där användarkonton och recept sparas separat för varje användare.

## Funktioner

- Registrering och inloggning
- Skapa, visa, redigera och ta bort recept
- Favoritmarkera recept

## Skärmar och data

- **Registrering och inloggning:** Skapa konto och logga in med e-post och lösenord.
- **Startsida:** Lista med användarens sparade recept.
- **Detaljsida för recept:** Namn, kategori, tillagningstid, antal portioner, ingredienser och instruktioner.
- **Formulär för att lägga till och/eller redigera recept:** Formulär för att skapa och ändra recept.
- **Profil:** Användarens kontoinformation och inställningar.

Varje recept kopplas till användaren som har skapat det. Användarkonton och recept sparas i MySQL-databasen och finns kvar även efter att appen har stängts.

## Vidare utveckling

Funktioner som kan läggas till i framtiden:

- Sökfunktion
- Filtrera recept efter exempelvis tillagningstid och kostpreferenser
- Planera måltider
- Importera recept via URL
- Importera recept via skanning
- Logga när ett recept har lagats och lägga till egna anteckningar och betyg

## Teknik

- **React Native** – mobilapp
- **Expo och Expo Router** – utveckling och navigation
- **Node.js och Express** – backend och API
- **MySQL** – databas
- **JWT** – autentisering
- **bcrypt** – säker lösenordshashning
- **Docker och Docker Compose** – containerisering och driftsättning
- **GitHub Actions** – automatiserad testning och deployment
- **AWS EC2** – server för backend och databas
- **Nginx** – hanterar trafik till backend
- **DuckDNS och Let's Encrypt** – domän och SSL-certifikat för HTTPS

## CI/CD

GitHub Actions används för Continuous Integration (CI) och Continuous Deployment (CD).

Vid push till `main` körs automatiskt följande steg:

1. GitHub Actions hämtar den senaste koden.
2. Backendens beroenden installeras.
3. Automatiska tester körs med Jest.
4. En Docker-image byggs.
5. Om testerna och Docker-bygget lyckas ansluter GitHub Actions till AWS EC2 via SSH.
6. Den senaste koden hämtas till servern och backend byggs om och startas om med Docker Compose.

Vid pull requests till `main` körs testerna och Docker-bygget, men ingen deployment genomförs.

Om testerna går igenom kan en ny version driftsättas automatiskt.

## Deployment

Backend och databas är driftsatta på en AWS EC2-server med Docker Compose.

API-adress: https://dinarecept.duckdns.org

Backend och databas körs i separata Docker-containrar. MySQL använder en persistent Docker-volym så att sparad data finns kvar när containrar startas om.

Nginx fungerar som reverse proxy och HTTPS används för säker kommunikation mellan appen och backend.

Deployment av backend sker automatiskt via GitHub Actions när ändringar pushas till `main` och samtliga kontroller godkänns.

## Lokal utveckling

För att köra projektet lokalt behöver du installera **Node.js 22**, npm och **Docker Desktop**.

### Starta projektet

1. Klona repot och gå till projektmappen:

   ```bash
   git clone https://github.com/popsnoret/recept.git
   ```

   ´´´bash
   cd recept

   ```

   ```

2. Installera mobilappens dependencies:

   ```bash
   npm ci
   ```

3. Installera backendens dependencies:

   ```bash
   cd backend
   ```

   ```bash
   npm ci
   ```

   ```bash
   cd ..
   ```

4. Konfigurera eventuellt miljövariabler för backend och databas i en `.env`-fil.

5. Starta backend och databas:

   ```bash
   docker compose up -d --build
   ```

6. Starta Expo:

   ```bash
   npx expo start
   ```

   Vid nätverksproblem kan du använda:

   ```bash
   npx expo start --tunnel
   ```

7. Skanna QR-koden med Expo Go på mobilen för att öppna appen.

**Obs!** Vid lokal utveckling behöver appens API-adress vara inställd så att den kan nå backend. Använd datorns lokala IP-adress om du testar på en fysisk mobil.
