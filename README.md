## Student: Antonija Kožul

## Verzije
 
- Dart: 3.13.5
- Flutter: 3.47.7

OS: Windows, za pokretanje aplikacije korišten Android Studio.

### Provjera razumijevanja 1

Polja modela nisu promjenjiva jer koristimo riječ `final`. To znači da se vrijednosti polja ne mogu ponovo dodijeliti nakon kreiranja objekta.
Ako u JSON-u nedostaje polje `naslov`, izraz `json['naslov'] as String` pokušat će pretvoriti vrijednost `null` u tip `String`. Pošto `String` ne dopušta vrijednost `null`, doći će do greške tokom izvršavanja programa (`TypeError`).


### Provjera razumijevanja 2
 
Ako `Future` završi greškom, a mi tu grešku nigdje ne uhvatimo, ona se samo "prenosi" iz jedne funkcije u drugu dok ne stigne do kraja programa. Tamo je nitko ne obradi, pa se ispiše `Unhandled exception` i program se prekine. U Flutteru se greška samo ispiše, ali aplikacija može nastaviti raditi u neispravnom stanju. Zato greške treba hvatati, npr. s `on TimeoutException` i `on ZadatciException`.


### Provjera razumijevanja 3
 
Future se stvara u polju jer Flutter poziva `build` puno puta (npr. kod svakog `setState`), pa bi se dohvat svaki put pokrenuo ispočetka i opet bi se pojavio spinner. U polju se dohvat pokrene samo jednom, a novi samo kad to namjerno zatražimo. Svaki zaslon s podacima mora prikazati tri stanja: učitavanje (spinner), grešku (poruka i gumb za ponovni pokušaj) i prazan popis (poruka "Nema zadataka").
 

### Vjezba 03

Bolje je zadati boju u temi nego na svakom widgetu zbog lakšeg održavanja, dosljednosti dizajna, boja i widgeta, boljoj podršci za Dark Mode te najbitnije, čistiji i čitljivi kod.

U ovom kodu spremanje zatvara zaslon s `Navigator.pop(context, zadatak)`, pa `push` vrati spremljeni `Zadatak`. Odabir „Odustani” zatvara zaslon bez vrijednosti, pa rezultat bude `null`.

### Provjera razumijevanja 1

`validate()` provjerava sva polja unutar forme pozivajući funkcije `validator`. Vraća `true` ako su sva polja ispravna, a `false` ako barem jedno polje nije ispravno. Kad je unos ispravan, vraća `null` jer nema poruke o pogrešci koju treba prikazati.

### Provjera razumijevanja 2

Nakon `await Navigator.push(...)` provjerava se `mounted` jer se tijekom čekanja korisnik mogao udaljiti sa zaslona koji je otvorio obrazac. Ako se to dogodilo, njegov `State` više nije aktivan i ne smije se pozivati `setState` niti koristiti njegov `context`. Uvjet `if (!mounted || novi == null) return;` ujedno prekida obradu ako je korisnik odustao i nije vraćen zadatak.

### Dodane izmjene u M1

U izmjenama M1, nadodan je u naslov prikaz broja zadataka u listi. Također, nadodan je i gumb Odustani u formi koji vraća na prethodnu, home stranicu bez mijenjenjanja prethodnih zadataka i nadodavanja novih zadataka.

### Vjezba 04

### Provjera razumijevanja 1

Tri stvari koje u vježbi 3 radi ekran, a ne pripadaju njegovoj ulozi prikaza:

1. Ekran upravlja popisom zadataka i stanjem učitavanja (`_zadaci`, `_ucitavanje`, `_ucitaj` i `_ponovi`). To pripada **ViewModelu**, koji bi izlagao podatke i stanja prikazu.
2. Obrazac računa novi ID i sastavlja novi `Zadatak` u `_spremi`. To je poslovna logika i pripada **ViewModelu**; prikaz bi samo proslijedio korisnički unos.
3. Obrazac provjerava pravila naslova u `_provjeriNaslov` (obavezno polje i najmanje tri znaka). Ta pravila pripadaju **ViewModelu** ili zasebnom validatoru u sloju domene, a ne widgetu.

### Provjera razumijevanja 2

`StatistikaEkran` je trenutačno `StatelessWidget`, pa bi za korištenje `initState` trebalo pretvoriti ga u `StatefulWidget`. Kad bi u tom `initState` stvorio novi `ZadatciViewModel(ZadatakRepozitorij())`, imao bi vlastiti view model i vlastito stanje, odvojeno od onoga na glavnom ekranu. Budući da se podaci u view model učitavaju tek pozivom `ucitaj()`, bez tog poziva statistika bi prikazivala nule. Čak i kad bi se podaci učitali, promjene poput dodavanja ili označavanja zadatka na glavnom ekranu ne bi se odrazile u toj statistici. Zato oba ekrana trebaju koristiti isti `ZadatciViewModel`, koji glavni ekran prosljeđuje statistici.

### Provjera razumijevanja 3

`ZadatciViewModel` izlaže `UnmodifiableListView` kako bi prikaz mogao čitati popis, ali ga ne bi mogao izravno mijenjati. Kad bi izložio običnu promjenjivu listu, ekran ili neki drugi pozivatelj mogao bi dodati ili ukloniti zadatak bez prolaska kroz ViewModel i bez poziva `notifyListeners()`. Tada bi se stanje i statistika mogli promijeniti, a slušatelji ne bi bili obaviješteni pa se ekran ne bi osvježio. 

### Provjera razumijevanja 4

`promijeniZavrsen` i dalje promijeni zadatak u memoriji, ali bez `notifyListeners()` `ListenableBuilder` ne dobije obavijest i ne izgradi se ponovno. Pri isprobavanju se zato stanje kvačice na ekranu nije odmah promijenilo, iako je promjena bila napravljena u ViewModelu. Prikaz statistike također se ne bi osvježio. Ekran bi mogao pokazati novo stanje tek nakon nekog drugog razloga za ponovnu izgradnju. Poziv `notifyListeners()` potreban je da se promjena odmah prikaže.

### Samostalna izmjena

Dodala sam prekidač za filtriranje popisa tako da mogu prikazati samo nezavršene zadatke. Statistika i dalje računa sve zadatke. Te kada se pomakne zadatak da se ukloni s popisa.


## Provjera razumijevanja 4

Aplikacija bi prikazala prazan popis zadataka. Tablica ima uključen Row Level Security, a bez politike "anon cita" uloga anon kroz API ne smije čitati nijedan redak. Upit je sam po sebi valjan, pa baza ne vraća pogrešku, nego samo izostavlja retke koje politika ne dopušta i vraća prazan popis. Zato aplikacija ne može razlikovati "tablica je prazna" od "nemam pravo čitati", što otežava traženje uzroka.


## Provjera razumijevanja 5

ViewModel prvo čeka da izvor uspješno spremi promjenu, a tek onda ažurira lokalni popis. Tako ono što aplikacija prikazuje ostaje usklađeno s bazom. Kad bi prvo promijenio lokalni popis, a veza zatim pukla, korisnik bi vidio da je zadatak dodan, obrisan ili označen kao završen, iako se promjena nije spremila. Nakon ponovnog učitavanja prikaz bi se vratio na staro stanje.


## Provjera razumijevanja 6

publishable ključ je namijenjen klijentskoj aplikaciji, ali sam po sebi ne daje neograničen pristup bazi. Pristup redovima i operacijama ograničavaju Supabaseove RLS politike. secret ključ ima proširene ovlasti i zaobilazi RLS, zato ga ne smije biti u klijentskoj aplikaciji.

Kad bi secret ključ završio u javnom repozitoriju, drugi bi ga mogli iskoristiti za pristup ili izmjene podataka mimo RLS pravila. Trebalo bi ga odmah opozvati i generirati novi.

## Za izrdau ovog zadatka je korišten Supabase zbog nedostupnosti Oracle instance.