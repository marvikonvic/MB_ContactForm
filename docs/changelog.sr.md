# MB Contact Form – Istorija verzija

[Srpski README](../README.sr.md)

## Verzija 1.2.5 — razvojna grana

- Prošireni PHP zahtevi na 8.1–8.6, uz očuvanu podršku za starije verzije.
- Provera sa Magento 2.4.9 klasama nakon zvaničnih CE zakrpa za jul–oktobar 2026. i VULN-39341 hotfixa.
- Dodata ponovljiva izolovana test infrastruktura i GitHub Actions matrica za PHP 8.1–8.6.
- [Rezultati, status PHP 8.6 i preostale integracione provere](magento-php-compatibility.md).

Verzija 1.2.5 još nema objavljen tag. Komande za stabilno izdanje odnose se na v1.2.4.

## Izmene na main grani nakon taga v1.2.4

- Neispravni CAPTCHA tokeni koji nisu string odbijaju se pre obrade i HTTP zahteva.
- Dodati su CAPTCHA regresioni testovi, PHPUnit 12 konfiguracija i atributi, uz posebnu konfiguraciju za PHPUnit 9.6.
- Ujednačen je stil PHP koda i poboljšana čitljivost PHP/PHTML fajlova.
- [Detalji lokalnih provera i njihova ograničenja](php-compatibility-fixes.md).

Ove izmene su na `main` grani i nisu deo ranije objavljenog taga `v1.2.4`. U tim ranijim izmenama PHP zahtevi nisu menjani.

## Verzija 1.2.4 — Store Information

- Opcija **Enable Store Information**, podrazumevano isključena, koristi postojeće Magento Store Information podatke.
- Forma zauzima 65%, a informacije 35% raspoložive širine na desktopu; na telefonu informacije idu ispod forme.
- Prazne stavke se izostavljaju; isključena opcija zadržava postojeći prikaz forme.
- Ispravljen je dohvat prodavnice u CMS widgetu preko Magento Store Manager-a.
- Lokalno: **59 PHPUnit testova / 116 provera**, 33 contract provere i PHP lint prolaze. Dostavljeni snimci potvrđuju prikaz forme sa podacima prodavnice i nove Admin opcije na Stagento sajtu; slanje poruke nakon poslednje ispravke još nije potvrđeno.
- [Podešavanje i detalji provera](store-information.md).

## Novo u verziji 1.2.3

- Email Subject i Email Introduction u General Settings, podesivi po Store View-u.
- Ugrađeni email šablon koristi novi naslov i uvodni tekst; za kopirane šablone pogledajte uputstvo iznad.
- GPL-3.0-or-later licenca, ažurirani bedževi i uputstva za instalaciju i ažuriranje.
- PHP/XML provere su prošle; korisnik je potvrdio uspešan staging test emaila i svih podešavanja, uključujući Email Subject i Email Introduction.

## Novo u verziji 1.2.2

Vraćena je klasa `action primary` na Submit i Subscribe dugmadima, čime je poništena privremena izmena na `pagebuilder-button-primary`. Zastareli ZIP verzije 1.0.0 više nije deo paketa. Composer verzija je usklađena sa tagom `v1.2.2`.

Staging potvrda i screenshotovi odnose se na verziju 1.2.1; verzija 1.2.2 nije posebno testirana u Magento runtime okruženju. CAPTCHA podešavanja ostaju po Store View-u.

## Novo u verziji 1.2.1

Remove checkbox je zamenjen dugmetom **Remove / Restore**. Klik menja stanje polja; **Save Config** čuva promenu. Email i Message ostaju zaštićeni.

## Novo u verziji 1.2.0

- First Name i Last Name zamenjeni su jednim poljem **Name** (`name`), početno obaveznim, sa validacijom latiničnih i ćiriličnih slova i razmaka. Može se ukloniti i promeniti Required.
- Postojeći redovi za ime/prezime se pri čitanju konfiguracije zamenjuju novim Name redom, na ranijoj od dve pozicije. Novi Name je uključen i obavezan čak i ako je staro polje bilo uklonjeno. Ostala podešavanja ostaju sačuvana. Čuvanje tabele upisuje novi format samo u izabrani scope.
- Email redosled: **Name → Email Address → Company Name → Phone Number → Message → Additional information**. Reply-To naziv koristi Name.
- Ako koristite kopirani email šablon, zamenite stare firstname/lastname promenljive sa `name`, `label_name` i uslovom `show_name`, ili izaberite ugrađeni šablon.
- Verzija 1.2.0 je proverena lokalno; slanje emaila i Admin prikaz ove verzije još treba proveriti na stagingu.

## Istorijski pregled verzije 1.1.0

- **Field Labels → Fields** je tabela: Code, Label, Type, Required, Validation, Options (comma-separated), Sort Order i Action.
- Standardni kodovi su fiksni: `message`, `firstname`, `lastname`, `email`, `company`, `telephone`.
- **Email i Message** ostaju uključeni i obavezni. Required je zaključan na Yes; tip i validacija su zaštićeni. Njihovi nazivi i Sort Order mogu se menjati.
- **Action → Remove** isključuje opciono polje iz forme i emaila. Poništavanje izbora vraća polje bez gubitka podešavanja.
- Sort Order menja redosled standardnih polja na formi. Additional Fields ostaju zasebna tabela i prikazuju se zatim prema svom Sort Order-u.
- Email uvek koristi redosled: First Name, Last Name, Email Address, Company Name, Phone Number, Message, Additional information. Uklonjena polja se izostavljaju.
- **Submit Button Label** ostaje zasebno podesiv po Store View-u; CTA stil ostaje isti.
- Admin prevodi prate jezik administratora: engleski izvorni tekst i srpska latinica (`sr_Latn_RS`). Ručno uneti nazivi standardnih polja čuvaju se po Store View-u.
- Ako nova tabela još nije sačuvana, postojeći nazivi iz verzije 1.0.4 koriste se automatski, uz isti početni raspored i obaveznost. Nema prepisivanja postojećih scope vrednosti.

**Provera:** verzija 1.1.0 je proverena lokalnim testovima pravila i PHP/PHTML/XML proverama. Staging tabela i screenshotovi iznad potvrđuju Magento runtime proveru verzije 1.2.1.

**Email šabloni:** ugrađeni šablon poštuje uklonjena polja. Ako je izabran ranije kopiran šablon iz Marketing → Email Templates, ažurirajte ga novim uslovima `show_firstname`, `show_lastname`, `show_company`, `show_telephone` ili izaberite ugrađeni šablon.

Magento 2 kontakt forma kompatibilna sa Luma i Hyvä temama. Modul pruža cache-friendly CMS widget, Store View konfiguraciju, prilagodljiva polja, Magento Email Templates i izbor između Google reCAPTCHA v2 i Cloudflare Turnstile zaštite.

- **1.1.0:** Tabela standardnih polja, zaštićeni Email/Message, dinamička validacija, fiksan email redosled i dopunjeni Admin prevodi.

- **1.0.4:** Dodaje 24 px razmaka iznad i ispod forme i potvrde, kao i CTA stil Subscribe dugmeta.
- **1.0.3:** Postavlja naslov forme na 20 px i bold (700).
- **1.0.2:** Proširuje Additional Fields tabelu i dodaje CTA stil Submit dugmetu.
- **1.0.1:** Ispravlja identifikator Admin taba za Magento XML validaciju.
