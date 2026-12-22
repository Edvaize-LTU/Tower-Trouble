# Utvecklingsmiljö

## Förutsättningar

Följande programvara behöver finnas installerad:

- Git
- Node.js (version 26.x)
- npm (medföljer Node.js)

Installerad version av Node.js kan kontrolleras med:

```bash
node -v
```

## Installation

Klona projektets repository och navigera till projektets rotmapp.

Installera projektets beroenden att genom att köra:

```bash
npm ci
```

Kommandot installerar beroended enligt package-lock.json.

## Beroenden

Vid tilläg av nya beroenden används:

```bash
npm install <paketnamn>
```

Ändringar i package.json och package-lock.json ska versionshanteras. Mappen node_modules ska inte versionshanteras.

## Testning

Projektet använder Node.js inbyggda testramverk (node:test).

Testfiler placeras i mappen tests/ och namnges enligt formatet *.test.js.

Samtliga automatiserade tester körs från projektets rotmap med:

```bash
npm test
```

## Continuous Integration (CI)

Projektet använder GitHub Actions for automatiserad testning.

Tester körs automatiskt vid push till main samt vid skapande och uppdatering av pull requests riktade mot main.

Resultaten finns under Actions-fliken i projektets repository.

Samtliga tester ska passera enligt projektets Definition of Done.
