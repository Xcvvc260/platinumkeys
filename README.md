# PlatinumKeys Automation

## Cel aplikacji

Prywatny system automatyzacji sprzedaży cyfrowych kluczy do gier, przeznaczony wyłącznie do obsługi własnego konta Allegro PlatinumKeys. Aplikacja nie jest udostępniana innym sprzedawcom.

## Status projektu

Aplikacja znajduje się w fazie rozwoju i testów integracyjnych.

## Planowane funkcjonalności

- Monitorowanie zamówień i statusów płatności.
- Weryfikacja wpłat przed rozpoczęciem realizacji zamówienia.
- Integracja z hurtownią Key2Arena.
- Automatyczny zakup i dostarczanie kluczy cyfrowych.
- Aktualizacja statusów zamówień.
- Zarządzanie ofertami, cenami i dostępnością produktów.
- Monitorowanie kosztów, prowizji i rentowności.
- Obsługa wiadomości klientów.

## Autoryzacja

Aplikacja wykorzystuje OAuth 2.0 Authorization Code Flow. Dostęp do konta Allegro wymaga autoryzacji przez jego właściciela.

## Uprawnienia Allegro REST API

| Scope | Zastosowanie |
|---|---|
| allegro:api:sale:offers:read | Pobieranie ofert |
| allegro:api:sale:offers:write | Zarządzanie ofertami, cenami i dostępnością |
| allegro:api:sale:settings:read | Odczyt ustawień sprzedaży |
| allegro:api:sale:settings:write | Zarządzanie ustawieniami sprzedaży |
| allegro:api:orders:read | Pobieranie zamówień |
| allegro:api:orders:write | Aktualizacja statusów zamówień |
| allegro:api:billing:read | Monitorowanie prowizji i opłat |
| allegro:api:payments:read | Weryfikacja płatności |
| allegro:api:profile:read | Identyfikacja powiązanego konta |
| allegro:api:messaging | Obsługa wiadomości klientów |

Funkcjonalności będą wdrażane etapami, zgodnie z uprawnieniami konta i regulaminem Allegro REST API.

## Bezpieczeństwo

Docelowo dostęp do aplikacji będzie ograniczony do właściciela. Tokeny OAuth, klucze API i dane klientów będą przechowywane w zabezpieczonym środowisku i nie będą publikowane w repozytorium.

Automatyczne zakupy będą realizowane dopiero po zweryfikowaniu płatności oraz dostępności właściwego produktu.

## Kontakt

Administrator: Krzysztof Strzelewicz

Marka: PlatinumKeys

E-mail: krzysztofstrzelewicz07@gmail.com
