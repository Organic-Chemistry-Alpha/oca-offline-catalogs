# Ile kosztowałoby przygotowanie katalogu Organic Chemistry Alpha offline?

**Polska · 15 grudnia 2026 r. · kwoty w PLN netto**

**26 000 zł netto** to środkowy budżet na zlecenie polskiej firmie pierwszego wydania o zakresie opisanym poniżej. Obejmuje przygotowanie katalogu z istniejącej witryny, sześć pakietów do pobrania, osobny lekki czytnik PWA, testy, wydanie GitHub oraz dwa filmy instruktażowe z zapętlonymi animacjami. Jeżeli pakiety już istnieją, typowy budżet na ich ponowne udostępnienie i przygotowanie nowych materiałów PL/EN wynosi **4 180 zł netto**.

## Co wyceniono

W źródłowym wydaniu są osobne pliki dla Organic Chemistry Alpha i LidocaineShop. Sześć rozmiarów widocznych na analizowanym kafelku odpowiada **Organic Chemistry Alpha** (około 502–510 MiB na pakiet). Kalkulacja obejmuje tę jedną witrynę. Z opisu źródłowego wydania wynika, że jej migawka zawiera 141 produktów, 855 artykułów, 502 rekordy sekcji naukowej, 500 zestawów modeli, 25 języków sekcji naukowej i 21 istniejących filmów. Źródłem liczb jest specyfikacja wydawcy. [Wydanie źródłowe i lista plików](https://github.com/Organic-Chemistry-Alpha/store-installation-downloads/releases/tag/offline-2026.12.15)

Zakładamy dostęp do gotowych tekstów, tłumaczeń, modeli, filmów i identyfikacji wizualnej oraz możliwość ich wykorzystania. Firma ma opracować powtarzalny eksport, naprawić zależności potrzebne offline i przygotować narzędzia wydawnicze. Każdy format korzysta ze wspólnej migawki. PWA ma własny interfejs mobilny i zapisuje lokalnie tekst oraz modele atomów i wiązań. Pełne archiwum ZIM otwierane w Kiwix obejmuje także zasoby multimedialne pełnego wydania.

## Pierwsze wydanie od początku

Godziny w tabeli są szacunkiem prac wykonawcy. Wariant środkowy zakłada jedną rundę poprawek. W wersji oszczędnej zasoby dobrze poddają się eksportowi i testy przechodzą bez istotnych zmian. W wymagającej wersji trzeba poprawić więcej lokalnych odwołań, rozwiązać problemy z dużymi zasobami lub powtórzyć testy na kilku urządzeniach.

| Efekt pracy | Oszczędny | Środkowy | Wymagający |
|---|---:|---:|---:|
| Eksport treści i multimediów, lokalne ścieżki, kontrola kompletności | 12 h | 20 h | 34 h |
| Wspólna nawigacja offline, wyszukiwanie i powiązania katalogu z modelami | 8 h | 14 h | 24 h |
| Windows EXE z instalatorem i skrótami | 4 h | 6 h | 9 h |
| macOS PKG z lokalną aplikacją uruchamiającą katalog | 4 h | 7 h | 12 h |
| Linux DEB i RUN ze wspólnym sposobem uruchamiania | 4 h | 7 h | 11 h |
| Android APK z zawartością do pracy bez sieci | 6 h | 10 h | 17 h |
| iOS PWA z ikoną, kontrolą zapisu i ponownym otwarciem offline | 7 h | 12 h | 20 h |
| ZIM i kontrola odczytu pełnej migawki w Kiwix | 3 h | 5 h | 8 h |
| Instrukcje, wersjonowanie, sumy SHA-256 i publikacja plików w GitHub Release | 3 h | 5 h | 9 h |
| **Razem prace techniczne** | **51 h** | **86 h** | **144 h** |
| QA, próby instalacji, odłączenia sieci i pobrania z końcowych adresów | 10 h | 18 h | 28 h |
| Wspólny scenariusz, nagrania interfejsu, montaż PL/EN i dwie pętle animowane z tych samych ujęć | 8 h | 14 h | 22 h |
| **Łączna pracochłonność** | **69 h** | **118 h** | **194 h** |

| Składnik budżetu | Oszczędny | Środkowy | Wymagający |
|---|---:|---:|---:|
| Prace techniczne | 51 h × 180 zł = 9 180 zł | 86 h × 230 zł = 19 780 zł | 144 h × 280 zł = 40 320 zł |
| QA | 10 h × 150 zł = 1 500 zł | 18 h × 190 zł = 3 420 zł | 28 h × 230 zł = 6 440 zł |
| Produkcja nowych materiałów PL/EN | 8 h × 150 zł = 1 200 zł | 14 h × 200 zł = 2 800 zł | 22 h × 250 zł = 5 500 zł |
| **Razem netto** | **11 880 zł** | **26 000 zł** | **52 260 zł** |

Kwoty skrajne łączą odpowiednio dolne albo górne założenia dotyczące **zarówno** liczby godzin, jak i stawek. Służą do planowania budżetu. Przed zamówieniem ryczałtowym najlepiej wykonać próbny eksport reprezentatywnego artykułu, jednego modelu i filmu, a następnie otworzyć je na urządzeniu po wyłączeniu sieci. Wynik pozwoli trafniej oszacować najkosztowniejszy wspólny etap.

## Ponowne udostępnienie gotowych plików

Gdy wykonawca otrzymuje działające pakiety, znane sumy kontrolne i PWA dostępną pod stabilnym adresem, jego praca obejmuje sprawdzenie plików lub adresów pobierania, skonfigurowanie wydania, przygotowanie opisu, odnośników oraz próbne pobranie. Dla tej usługi przyjęto 4, 6 albo 10 godzin pracy technicznej, odpowiednio po 180, 230 lub 280 zł netto za godzinę. Tabela pokazuje **wariant alternatywny** wobec pierwszego wydania.

| Zakres ponownego wydania | Oszczędny | Środkowy | Wymagający |
|---|---:|---:|---:|
| Redystrybucja, gdy pakiety i media są gotowe | 720 zł | 1 380 zł | 2 800 zł |
| Redystrybucja oraz nowy film PL, film EN i dwie pętle z tych ujęć | **1 920 zł** | **4 180 zł** | **8 300 zł** |

Jeżeli wymagane są przebudowa binariów, pełne testy wszystkich instalatorów od nowa, naprawa PWA lub audyt praw do treści, ich zakres wymaga osobnego uzgodnienia. Powyższa wycena nie obejmuje budowy pierwotnej witryny sklepowej, opracowania treści chemicznych, odtworzenia 21 filmów źródłowych ani przygotowania drugiego katalogu.

## Podpisy i konta wydawcy

Do osobnej wyceny należą komercyjny podpis Windows, konfiguracja tożsamości wydawcy i notaryzacja macOS oraz opłaty kont i dostawców. Dla aktualizacji istniejącego APK zakładamy dostęp do odpowiedniego klucza wydawcy. Wymienione warianty iOS to PWA i odczyt ZIM w aplikacji Kiwix. Zlecenie kompilacji odrębnej aplikacji i publikacji jej w App Store zmieniałoby zakres prac.

## Podstawa stawek

- **Prace techniczne.** Polski software house PIXLAB podaje własną stawkę 180–280 zł netto za roboczogodzinę programisty. Wariant środkowy przyjmuje 230 zł. [PIXLAB – modele rozliczeń i wycena projektu](https://pixlab.pl/faq)
- **QA.** Devstock podaje w opracowaniu dla polskiego rynku widełki 150–280 zł netto za godzinę QA. W kalkulacji przyjęto 150–230 zł ze względu na przewagę prób instalacyjnych i regresji funkcji offline. [Devstock – stawki ról w software house](https://devstock.pl/blog/aplikacje-webowe-i-mobilne/ile-kosztuje-aplikacja-2026-widelki-czynniki-modele/)
- **Film.** W ofercie M2 Media podstawowy montaż kosztuje od 150 zł netto/h, a pełna edycja z napisami lub grafikami od 250 zł netto/h. W modelu jest jeden zestaw ujęć ze wspólną oprawą, lokalizowany na dwa języki. [M2 Media – oferta, część o postprodukcji](https://m2media.pl/wp-content/uploads/2025/07/Oferta-studio-podcastowe-M2-Media.pdf)

Cenniki sprawdzono 15 grudnia 2026 r. Stawki są odniesieniami do cen usług. Liczbę godzin i zakres przyjęto dla tego projektu. Kwoty opisują potencjalny koszt zlecenia polskiemu wykonawcy. Nie określają ceny pobrania publicznej kopii ani wartości praw do całego sklepu.
