# Test strategy

## 1. Scope

Testiram funkcionalnosti web shopa nopCommerce: registraciju, login, pretragu, korpu, odjavu, checkout i admin dio (cijene i narudžbe). Van opsega su performanse i sigurnost, jer zadatak traži samo funkcionalno testiranje.

## 2. Test levels and tools

Ručno testiranje: manualni test case-ovi napisani u Markdownu.

E2E (kroz browser): Playwright + TypeScript, koristim ga za kritične korisničke tokove.

API: Playwright, koristim ga za brzu provjeru logike bez UI-ja.

Unit: unit testovi se pišu u repozitoriju mog ranijeg projekta (poveznica je u README-u), jer se pišu nad kodom koji poznajem.

## 3. Test data and environment

Testiram lokalni nopCommerce u Dockeru (PostgreSQL) na adresi http://localhost. Koristim admin račun, sample podatke i testne korisničke račune. Stanje resetujem komandom down -v i novom instalacijom, da testovi ne zavise od ostataka prethodnih.

## 4. Entry/exit criteria

Entry: shop radi, admin pristup postoji, testni računi su napravljeni, svi alati su instalirani.

Exit: svih 15 testova je izvršeno, rezultati su zapisani, pronađeni bugovi su prijavljeni, a automatizirani testovi prolaze lokalno.

## 5. Risks

Aplikacija u Dockeru se zna sama ugasiti, pa se testovi mogu rušiti zbog okruženja, a ne zbog bugova. Mjera: prije testiranja pokrećem docker start.

Reset baze briše podatke, pa treba držati testne podatke ponovljivima.

Testni podaci mogu zavisiti jedni od drugih, pa testove treba pisati nezavisno.