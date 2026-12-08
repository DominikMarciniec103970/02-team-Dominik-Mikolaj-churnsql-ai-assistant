---
title: "readme"
author: "DM"
date: "2026-12-08"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```


# ChurnSQL AI Assistant Pro

Aplikacja webowa do analityki retencji i odpływu graczy (churn) działająca lokalnie w przeglądarce z wykorzystaniem SQLite WebAssembly (`sql.js`) oraz opcjonalnej integracji z Gemini API.

## 1. Uruchomienie krok po kroku

1. Pobierz repozytorium lub rozpakuj archiwum `.zip` do jednego katalogu (np. z plikami `index.html` / plikiem HTML aplikacji oraz skryptem SQL bazy danych).
2. Uruchom lokalny serwer HTTP w katalogu projektu (bezpośrednie otwarcie przez `file://` może być blokowane przez polityki przeglądarki dla części zasobów/modułów), np.:
   - w terminalu (Python): `python3 -m http.server 8000`
   - lub w VS Code: rozszerzenie *Live Server*.
3. Otwórz w przeglądarce adres `http://localhost:8000` (lub wskazany przez serwer) i przejdź do pliku aplikacji HTML.
4. Jeśli baza danych nie załaduje się automatycznie lub chcesz wczytać własny/zaktualizowany skrypt `.sql`, użyj opcji wczytania bazy `.sql` w interfejsie (lub przeciągnij plik do aplikacji) i zaczekaj na inicjalizację silnika SQLite WASM.

## 2. Platforma i model

- **Platforma / środowisko:** aplikacja webowa (HTML, CSS, JavaScript) uruchamiana w przeglądarce z silnikiem **SQLite WebAssembly (`sql.js`)** po stronie klienta.
- **Model / silnik zapytań:** opcjonalna integracja z **Google Gemini API** (w trybie live, np. modele z rodziny Gemini Flash) generująca zapytania SQL oraz analizy na podstawie schematu bazy, z lokalnym wsparciem/fallbackiem w przeglądarce przy pracy offline lub bez klucza.

## 3. Miejsce na klucz API

- W kodzie źródłowym ani w repozytorium **nie ma** zaszytego klucza API.
- W samej aplikacji otwórz okno ustawień API (przycisk **API** w prawym górnym rogu) i wklej swój klucz Gemini API — zapisywany jest on wyłącznie lokalnie w przeglądarce (`localStorage`), a nie wysyłany do repozytorium.
- Wzorcowy szablon zmiennej środowiskowej znajduje się w pliku `.env.example` (nie należy commitować uzupełnionego pliku `.env`).

## 4. Narzędzia (tools)

- Aplikacja działa w **trybie wyłącznie do odczytu (read-only / zapytania `SELECT`)** na bazie SQLite w przeglądarce — blokuje polecenia modyfikujące dane lub strukturę bazy.
- **Nie wykonuje żadnych akcji zewnętrznych** (nie wysyła wiadomości e-mail, nie tworzy rezerwacji ani nie modyfikuje systemów zewnętrznych).
- Dostępne akcje analityczne w interfejsie ograniczają się do: podglądu schematu tabel, generowania i uruchamiania zapytań `SELECT` w SQLite WASM, prezentacji wyników tabelarycznych oraz lokalnego eksportu/raportowania w przeglądarce.

## Zawartość bazy danych

Baza zawiera wyłącznie **syntetyczne dane analityczne** fikcyjnej gry wideo (brak prawdziwych danych osobowych), obejmujące m.in. profile graczy (`players`, m.in. segmenty `Free`, `Regular`, `VIP`), sesje (`sessions`), transakcje (`transactions`), zdarzenia w grze (`events`) oraz aktualizacje/patche (`game_updates`).

