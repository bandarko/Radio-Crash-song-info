# Upute za rad u repozitoriju

## Radio Crash song info

- Izvori su pod `files/`, a `files/index.html` je mala demonstracijska stranica. Produkcijski CSS i JavaScript oslanjaju se na WordPress/Vice elemente `#qwPlayer`, `#qwPlayerAuthor` i `#qwLogo`.
- Provjeri na demonstracijskoj stranici razdvajanje izvođača i naslova te ponašanje kad metapodaci nedostaju. Promjene pozicioniranja dodatno provjeri na stranici s Vice temom.

## Rad na izmjenama

- Pročitaj `README.md` i sve upute za direktorij koji mijenjaš. Sačuvaj postojeće korisničke izmjene i ograniči zahvat na traženi opseg.
- Prije commita pregledaj diff. U završnom izvještaju navedi koje su provjere stvarno pokrenute i što još treba provjeriti u stvarnom okruženju.
- Objava izvornog koda na GitHubu i primjena u produkciji zasebni su koraci. Primjenu provedi kad je izričito zatražena.

## Zajednički rad Codexa i Claudea

- Codex i Claude održavaju isti projekt i isti GitHub repozitorij. `AGENTS.md` je jedini izvor uputa, a `CLAUDE.md` samo uključuje `@AGENTS.md`.
- Prije rada provjeri remote, trenutnu granu, radno stablo i druge worktree kopije. Preuzmi GitHub novosti i čistu granu osvježi samo s `git pull --ff-only`.
- Koristi postojeću zajedničku radnu kopiju. Ne stvaraj drugi repozitorij ili paralelnu kopiju istog projekta bez izričitog zahtjeva.
- Sačuvaj tuđe i nedovršene promjene. Ako se grane razilaze, prvo usporedi promjene; ne koristi reset ili force push za njihovo uklanjanje.
- Nakon autoriziranih izmjena provjeri diff, pokreni relevantne provjere, pošalji namjeravane commitove na isti remote i provjeri da lokalni HEAD odgovara udaljenoj grani.
- GitHub kod, lokalni kod i produkcijska instalacija provjeravaju se zasebno. Razgovori Codexa i Claudea nisu automatski zajednički kontekst; odluke potrebne obojici zapiši u zajedničku dokumentaciju projekta.
