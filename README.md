# Moja JDG

Statyczny kalkulator i panel pomocniczy dla JDG rozliczającej się ryczałtem. Aplikacja działa na GitHub Pages; nie wymaga serwera ani dodatkowych bibliotek.

## Zakładki

- **Kalkulator JDG** — kurs EUR/PLN z NBP z awaryjnym wpisem/importem JSON, narastające obliczenie ryczałtu, odliczenia zapłaconych składek, ręczna nadpłata oraz rozdzielenie składek społecznych i FP/FS.
- **Rozliczenie miesiąca** — checklisty i notatki zapisywane lokalnie per miesiąc, orientacyjne terminy oraz graficzna oś czasu.
- **Poradnik i EUR** — rejestr częściowych wpływów, wymian i rozchodów EUR, orientacyjne zestawienie różnic, wskazówki Betterfly, KSeF, VAT-UE i roczne obowiązki.
- **Planowanie i stawki** — etapy ulg ZUS, edytowalne założenia, porównanie netto, wymaganej stawki i suwaki godzin/kursu.
- **Dane i kopia** — eksport/import JSON, eksport rejestru EUR CSV i usuwanie danych.

## Dane i prywatność

Wszystkie wpisy są przechowywane w `localStorage` przeglądarki. Nie są synchronizowane między urządzeniami. Kalkulator migruje poprzednie zapisy checklisty `jdg-v2-YYYY-MM`, `jdgStart` i `jdgSick`; zalecana jest kopia JSON przed aktualizacją lub zmianą urządzenia.

## Założenia, które trzeba sprawdzić

- Stawki składek 2026 są podane jako wartości ZUS. Dla późniejszych lat to scenariusz oparty na kwotach 2026, do ręcznej aktualizacji.
- Zdrowotna jest polem edytowalnym; aplikacja nie monitoruje progów ani nie wylicza rocznej dopłaty.
- W kalkulatorze wcześniejsze przychody i odliczenia dodają się z zapisanej historii, ale użytkownik musi wpisać faktyczne wpłaty ryczałtu z wcześniejszych miesięcy.
- Symulator pokazuje stan ustalony; przejściowe miesiące, korekty i rzeczywiste daty zapłaty wymagają odrębnego rozliczenia.
- Rejestr EUR nie wylicza pełnego salda FIFO/średniej ważonej ani nie przypisuje automatycznie stawki ryczałtu. Dodatkowe i ujemne różnice wymagają sprawdzenia źródła i metody.
- Konkretna ścieżka w interfejsie Betterfly do księgowania różnic kursowych nie została potwierdzona. Informacja o DRA dotyczy opublikowanej integracji Comarch ERP HR, nie gwarantuje dostępności w każdej wersji Betterfly.

## Źródła sprawdzone 7 grudnia 2026

- ZUS: [składki społeczne](https://www.zus.pl/pl/baza-wiedzy/skladki-wskazniki-odsetki/skladki/wysokosc-skladek-na-ubezpieczenia-spoleczne), [preferencyjne składki i ulga na start](https://www.zus.pl/pl/firmy/rozliczenia-z-zus/skladki-preferencyjne), [składka zdrowotna 2026](https://www.zus.pl/-/informacja-w-sprawie-podstawy-wymiaru-sk%C5%82adki-oraz-kwoty-sk%C5%82adki-na-ubezpieczenie-zdrowotne-w-2026-r.?redirect=%2Fo-zus%2Faktualnosci%2F).
- Ministerstwo Finansów: [odliczenie składek](https://podatki.gov.pl/ulgi-i-odliczenia/odliczenie-skladek-na-ubezpieczenie-zdrowotne-pit), [ryczałt](https://podatki.gov.pl/podatki-firmowe/pit/informacje-podstawowe/co-jest-opodatkowane/rozliczenie-przychodow-opodatkowanych-ryczaltem), [interpretacja różnic kursowych](https://eureka.mf.gov.pl/informacje/podglad/697446).
- ELI: [ustawa o ryczałcie](https://eli.gov.pl/api/acts/DU/2024/776/text.html), [ustawa PIT, art. 24c](https://eli.gov.pl/api/acts/DU/2026/592/text/I/D20260592.pdf).
- NBP: [Web API](https://api.nbp.pl/).
- KSeF: [zakres obowiązkowego KSeF](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/zakres-obowiazkowego-ksef/).

## Kontrola przed publikacją

Sprawdź `node --check` dla skryptu osadzonego w HTML, brak powtórzonych identyfikatorów oraz działanie na komputerze i telefonie. Nie publikuj tej gałęzi na `main` bez końcowej zgody właściciela.
