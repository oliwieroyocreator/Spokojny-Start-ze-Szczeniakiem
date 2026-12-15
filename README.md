# Spokojny Start ze Szczeniakiem — landing page

Responsywna strona sprzedażowa jednego e-booka PDF, przygotowana w czystym HTML/CSS/JS.

## Uruchomienie lokalne
Otwórz `index.html` w przeglądarce albo uruchom prosty serwer:
```bash
python -m http.server 8000
```
Następnie przejdź do http://localhost:8000.

## Konfiguracja przed publikacją
1. W `script.js` uzupełnij `BUY_URL` adresem koszyka Naffy, Easycart lub innej platformy. Płatności i dostawa PDF nie są obecnie podłączone.
2. W `index.html` uzupełnij cenę, dane sprzedawcy, kontakt oraz linki do regulaminu i polityki prywatności.
3. Potwierdź sposób dostawy pliku i warunki sprzedaży w wybranej platformie.
4. Nie umieszczaj pełnego pliku PDF w publicznym katalogu strony.

## Publikacja Netlify
Przeciągnij katalog projektu do Netlify Drop lub połącz repozytorium z Netlify. Katalog publikacji: `/`. Nie jest wymagany build command.

## Uwagi
Teksty dotyczące treści produktu oparto na dostarczonym 7-stronicowym PDF. Nie dodano fikcyjnych opinii ani ocen. Mockup okładki jest ilustracją koncepcyjną, nie reprodukcją oryginalnej okładki PDF.