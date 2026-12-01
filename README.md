# Clowe Mikołajki – wersja Replit

Aplikacja do zapisów na Secret Santa i jednorazowego losowania. Wymaga Node.js, PostgreSQL oraz Resend do wysyłania e-maili.

## Funkcje
- Formularz: imię, e-mail, wskazówki prezentowe i zgoda.
- Zapis w PostgreSQL.
- Panel organizatora pod /admin.html.
- Losowanie bez przydzielenia samego siebie.
- Prywatny e-mail z osobą do obdarowania i jej wskazówkami.
- Status wysyłki i ponawianie niewysłanych wiadomości.
- Losowanie transakcyjne i jednorazowe.

## Uruchomienie w Replit
1. Utwórz aplikację Node.js i wgraj pliki z repozytorium.
2. Dodaj bazę PostgreSQL w Replit (ustawi DATABASE_URL).
3. W Replit Secrets dodaj ADMIN_PASSWORD, RESEND_API_KEY i EMAIL_FROM.
4. W Resend zweryfikuj własną domenę nadawcy.
5. Uruchom aplikację poleceniem npm start. Panel: /admin.html.
6. Przetestuj całość na fikcyjnych adresach przed dodaniem prawdziwych uczestników.

Nie umieszczaj DATABASE_URL, ADMIN_PASSWORD ani RESEND_API_KEY w repozytorium. Repozytorium jest publiczne — nie dodawaj tu danych uczestników ani sekretów. Przed uruchomieniem dodaj politykę prywatności, kontakt administratora, termin usuwania danych i ochronę antyspamową. Losowanie jest nieodwracalne.
