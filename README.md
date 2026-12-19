# VoLED – aktualizacje firmware

Podpisane pliki firmware licznika VoLED. Licznik pobiera je sam (menu aktualizacji na ekranie lub strona
konfiguracyjna). Pliki można też wgrać ręcznie: strona licznika → **Aktualizacja → Wgraj plik**.

Licznik przyjmuje wyłącznie pliki podpisane kluczem producenta i przeznaczone dla jego wersji płytki.

## Struktura

```
hw-<wersja płytki>/
  <kanał>.json     lista wersji kanału (najnowsza pierwsza)
  bin/             podpisane pliki .bin
```

Kanał `stable` – wersje dla wszystkich urządzeń. Pozostałe kanały – wersje przygotowane dla konkretnych klientów.
