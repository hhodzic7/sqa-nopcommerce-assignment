Regression suite

Izdvojio sam 15 testova koji se ponavljaju nakon svake promjene u aplikaciji nopCommerce. Izabrani su kritični tokovi (korisnički račun, kupovina, novac) i dijelovi gdje se lahko nešto pokvari.

RT-01 - Registracija s ispravnim podacima 

Da bi se kupovina mogla izvršiti putem stranice, korisnik se mora registrovati sa validnim podacima. Ako se ne može registrovati, ne može ništa kupiti, a to je glavna funkcija shopa.

RT-02 - Registracija s praznim obaveznim poljima (Negativan test)

Shop mora imati dovoljno informacija o korisniku. Bez ove provjere nastaju računi s nepotpunim podacima, a korisnik može vidjeti grešku ili se ne bi mogao registrovati.

RT-03 - Login s ispravnim podacima

Korisnik želi pristupiti vlastitom profilu. Ako login ne radi, korisnik ne može do narudžbi, profila ni checkouta.

RT-04 - Login s pogrešnom lozinkom (Negativan test)

Pogrešni podaci ne smiju dozvoliti pristup profilu, pogotovo admin dijelu. Time se sprječava zloupotreba i neovlašten pristup tuđim podacima.

RT-05 - Pretraga postojećeg proizvoda 

Ako proizvod postoji, treba ga ponuditi, a ako ne postoji, treba ispisati da ne postoji. Ako pretraga ne radi, kupac ne može pronaći proizvod, a time ni kupiti.

RT-06 - Dodavanje proizvoda u korpu

Osnovni korak kupovine. Ako ne radi, niko ne može naručiti, pa je to direktan gubitak prodaje.

RT-07 - Odjava (logout) i korpa nakon ponovne prijave

Nakon ponovne prijave proizvodi u korpi moraju ostati sačuvani. Gubitak korpe znači izgubljenu prodaju.

RT-08 - Promjena količine u korpi (provjera ukupne cijene) 

Ako se poveća količina proizvoda, mora se povećati i cijena kompletnog računa. Pogrešna ukupna cijena znači da kupac plati više ili manje.

RT-09 - Neispravna količina (decimalan broj) u korpi (Negativan)

Nije moguće prodati pola telefona, pa količina s decimalnim brojem ne smije biti dozvoljena. Ako aplikacija prihvati takvu količinu, narudžba će imati nemoguću količinu.

RT-10 - Uklanjanje proizvoda iz korpe 

Ako se kupac predomisli i ukloni proizvod, ukupna cijena se mora smanjiti.

RT-11 - Registracija s već postojećim emailom (Negativan)

Ako se korisnik pokuša registrovati emailom koji već ima račun, aplikacija to mora odbiti. Time se sprječavaju duplirani računi i preuzimanje tuđeg naloga.

RT-12 - Checkout s ispravnim podacima 

Da bi se kupovina obradila (naručila, odobrila, platila, poslala), bitne su validne informacije kupca. Ako ne radi, nema nijedne narudžbe.

RT-13 - Checkout s praznim poljima (Negativan)

Ako kupac ne unese adresu, ne znamo gdje šaljemo artikle.

RT-14 - Admin: promjena cijene, vidljivost u shopu 

Kupac mora vidjeti istu cijenu koju je admin postavio, inače plaća pogrešan iznos.

RT-15 - Narudžba se vidi u administraciji

Da bi se narudžba mogla odobriti i ispratiti, mora biti vidljiva u administraciji. Ako se ne vidi, ne može se obraditi ni poslati.