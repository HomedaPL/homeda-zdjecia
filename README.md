# homeda-zdjecia

Zdjęcia produktów (nogi, okucia, łączniki, panele SPC) **bez znaku wodnego**, dla strony homeda.pl.

- `zdjecia/<slug>__<nr>.webp` — max 1600 px dłuższy bok; `<slug>` = slug produktu z `/portal/sklep/<slug>` (ten sam co w WooCommerce atest-tychy.pl).
- `manifest.json` — dla każdego pliku: slug, nazwa produktu, id produktu WooCommerce, nr zdjęcia, wymiary, sha1, `zrodlo` (`dysk` = oryginał z Dysku ATEST/BOK, `wyczyszczone` = znak wodny usunięty, `brak`), id pliku na Dysku.
- Uzupełnia Builder (Hermes), zadanie t_5b7c6a44. Pierwsza wersja: pon. 14.12.2026.

Zasady: nie wrzucać tu zdjęć ze znakiem „ATEST” ani zdjęć stolików.
