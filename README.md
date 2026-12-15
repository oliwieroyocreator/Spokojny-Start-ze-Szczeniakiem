# Spokojny Start ze Szczeniakiem — landing page

Responsywna strona sprzedażowa jednego e-booka PDF, przygotowana w czystym HTML/CSS/JS.

## Uruchomienie lokalne
Otwórz `index.html` w przeglądarce albo uruchom prosty serwer:
```bash
python -m http.server 8000
```
Następnie przejdź do http://localhost:8000.

## Konfiguracja przed publikacją
1. Przycisk „Kup teraz” prowadzi do koszyka Naffy (`BUY_URL` w `script.js` oraz `href` przycisku w `index.html`).
2. W `index.html` uzupełnij cenę, dane sprzedawcy, kontakt oraz linki do regulaminu i polityki prywatności.
3. Potwierdź sposób dostawy pliku i warunki sprzedaży w wybranej platformie.
4. Nie umieszczaj pełnego pliku PDF w publicznym katalogu strony.

## Publikacja Netlify
Przeciągnij katalog projektu do Netlify Drop lub połącz repozytorium z Netlify. Katalog publikacji: `/`. Nie jest wymagany build command.

## Uwagi
Teksty dotyczące treści produktu oparto na dostarczonym 7-stronicowym PDF. Nie dodano fikcyjnych opinii ani ocen. Mockup okładki jest ilustracją koncepcyjną, nie reprodukcją oryginalnej okładki PDF.