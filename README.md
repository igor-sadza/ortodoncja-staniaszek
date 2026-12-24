# Ortodoncja Jolanta Staniaszek

Minimalistyczna, responsywna witryna HTML/CSS, bez JavaScriptu wykonawczego, zależności pakietowych, formularzy, cookies i analityki. 

## Uruchomienie lokalne
```sh
python3 -m http.server 8000
```
Otwórz http://localhost:8000.

## Wdrożenie (Cloudflare Pages)
1. Workers & Pages → utwórz projekt Pages i połącz repozytorium GitHub.
2. Wybierz aktualną domyślną gałąź, framework None, bez komendy build, katalog wyjściowy `.`.
3. Najpierw sprawdź wersję testową z domeną pages.dev. Dla domeny testowej ustaw Cloudflare Access lub nagłówek X-Robots-Tag: noindex na adresie testowym, nie na domenie produkcyjnej.
4. Przed zmianą DNS zweryfikuj istniejące URL-e, kanoniczny host i przekierowania (301), aby zachować historię SEO. Aktualny kod zakłada https://www.ortodoncjastaniaszek.pl/; w razie zmiany ujednolić canonical, OG, JSON-LD, robots.txt i sitemap.xml.
5. Podłącz domenę w Pages, zgodnie ze wskazaniami DNS Cloudflare. Zweryfikuj TLS oraz przekierowanie HTTP i alternatywnego hosta.
6. W Google Search Console zweryfikuj domenę, prześlij sitemap.xml, sprawdź indeksację i monitoruj zapytania. W Google Business Profile skieruj link do kanonicznego URL.

## Do potwierdzenia przed publikacją
- Adresy, kontakt, zakres usług, osobne telefony do wizyt prywatnych i NFZ, bieżące godziny obu gabinetów.
- Uzupełnić zatwierdzony cennik i autentyczne zdjęcie lekarza/gabinetu, jeżeli właściciel zdecyduje.
- Monogram JS jest roboczą identyfikacją, nie oficjalnym logo.
- Nie wpisano godzin jako faktu bez potwierdzenia. Nie dodano niezweryfikowanych recenzji ani obietnic efektów leczenia.
- Publiczne źródła danych kontaktowych: Centralny Wykaz Świadczeniodawców NFZ (kod 420093), Medonline (lek. dent. Jolanta Staniaszek, dane rejestrowe).
- Dane strukturalne opisują obie lokalizacje, bez niezweryfikowanych godzin, ocen czy telefonu Bolesławca.
- Przed migracją sprawdzić starą stronę, jej adresy i dostępne informacje, w tym cennik.
- Repozytorium nie powinno zawierać tokenów, kluczy ani danych pacjentów.

## SEO
Polski język dokumentu, opisowe title i meta description, pojedynczy H1, semantyczne nagłówki, canonical, Open Graph, JSON-LD typu Dentist dla obu lokalizacji, sitemap.xml, robots.txt, klikalne tel/mail i linki do map. Kod nie gwarantuje pozycji w Google. Zmiany danych medycznych i organizacyjnych powinien akceptować właściciel.
