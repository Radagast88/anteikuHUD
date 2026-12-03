# anteikuHUD — opis funkcji

**HUD do gry Broken Ranks**: łupy, zysk, timery, ceny rynkowe, statystyki i mapy w jednym
oknie nałożonym na grę. Program czyta ruch sieciowy (Npcap) i nie dotyka pamięci klienta gry.

[Русский](README.md) · [English](README.en.md) · **Polski**

**Wersja 4.7.0** · Windows 10/11 · [Pobierz instalator](https://github.com/Radagast88/anteikuHUD/releases/latest)

---

## W skrócie

- **Łupy i pieniądze.** Zysk i wydatki z każdego wejścia, ceny rynkowe, rozbijanie przedmiotów
  na odłamki i przetapianie na esencje.
- **Timery.** Czempiony z oknem respawnu, eventy jako kółka, faza walki i lampa statusu.
- **Statystyki.** Rary, artefakty, serie T, bossy i walki; osobna analityka z wykresami.
- **Pomocnicy.** Mapy ze znacznikami, ulepszanie sprzętu, 8 pomocników w grze i trenery.
- **Wszystko lokalnie.** Własna baza obok programu, import z BrokenHud, autoaktualizacja.

---

## 1. Przechwytywanie i główne okno

Przy pierwszym uruchomieniu wybierz **„Urządzenie przechwytywania…”** — kartę, przez którą
idzie ruch gry. Adaptery VPN są oznaczone odznaką. Potrzebny jest **Npcap** i uruchomienie
**jako administrator**.

![Główne okno](images/hud.png)

Główne okno to dziewięć kafli: **Złoto, Zysk, Wydatki, Instancje, Dośw., Psycho, Rating,
Seria, Rar**. Kafle zysku, wydatków, instancji, ratingu, serii i rara otwierają własne okna;
złoto, doświadczenie i psycho to tylko wskaźniki. Cztery kafle (**Zysk, Wydatki, Seria, Rar**)
można przenieść do kompaktowego paska przy krawędzi ekranu — zestaw zmienia się prawym
przyciskiem.

W nagłówku: kropka przechwytywania (po najechaniu — status i serwer), wskaźnik zrzutu wejścia,
menu, szybki start (Depozyt, Łapanie czempionów, Czaty, Rynek, Mapy), zębatka z ustawieniami
okna i **skalą HUD**, oko (widoczność elementów) oraz pomoc.

Tryby: **„Nagłówek na dole”** (okno lustrzane) i **„Pasek HUD przy krawędzi”** wykluczają się
wzajemnie; **„Przywiązanie do okna gry”** działa zarówno dla okna, jak i paska.

**Ctrl+F2** — ukryj/pokaż HUD. **Ctrl+F3** — ukryj wszystkie timery eventów poza tymi, do
których startu zostało nie więcej niż 15 minut (trwające długie eventy zostają); ponowne
naciśnięcie przywraca wszystkie.

## 2. Statystyki

![Statystyki](images/stats.png)

Pięć zakładek: **Rary, Artefakty, Serie T, Bossy, Walki**. W rarach po prawej — nazwy,
ornamenty i wytrzymałość. Filtry po okresie, postaci i tierze. Prawy przycisk na wierszu
rara lub artefaktu — do ulubionych.

## 3. Analityka

![Analityka](images/analytics.png)

Siedem zakładek: **Przegląd** (karty KPI i dwa wykresy, dane od 18.11.2026), **Podsumowanie,
Wejścia, Łącznie, Wydatki, Po przedmiocie, Arena**.

## 4. Rynek i zysk

![Rynek](images/market.png)

Sekcje **Wszystko, Przedmioty, Drify, Orby, Ulubione**. Sześć przedmiotów walutowych jest
pokazanych jako kafle: cena w złocie i platynie, zmiana procentowa, sparkline i historia.
Dla każdego przedmiotu można włączyć **„Powiadamiaj o zmianie ceny”**; przełącznik
**„W złocie według kursu”** przelicza sumy na złoto.

Karta **„Szczegóły”** w zysku liczy ilość, cenę za sztukę i łącznie — w złocie, platynie,
odłamkach i esencjach, z inhibitorem i bez. Tu też opcje **„Rozbij na odłamki”**,
**„Przetop na esencje”**, **„Sprzedaj na targu”**. Zysk otwiera się jako okno z grupami
kategorii, wydatki — w osobnym oknie.

## 5. Cele, ulubione i powiadomienia

![Cele](images/goals.png)

Cele na złoto, psycho i odłamki wiszą pod HUD, a ETA do celu jest w podpowiedzi ratingu.
Zestaw przedmiotów pokazuje, ile zebrano i ile zostało; licznik eventu liczy drop w trakcie
eventu. Osiągnięcie celu i drop z ulubionych są sygnalizowane dźwiękiem.

**Ulubione** — osobne okno z zakładkami Przedmioty, Orby, Drify, Rary i zbiorczymi
„Oznacz/Odznacz widoczne”. Przy dropie zapala się płomień lampy.

![Powiadomienia](images/notifications.png)

**Paleta powiadomień** — 15 kategorii: zwykły łup, rar, set, epik, synergetyk, orby i drify,
zbieractwo, wydatek, wzrost i spadek rynku, ładunek, zapasy, poziom drifa, czat, czempion.
Ustawienia toastów: włączenie, osobno powiadomienia instancji i walki, rozmiar ikon, tło,
czas życia, kolorowa ramka, podświetlenie i nazwa po najechaniu.

**Dźwięki** — 15 sygnałów z własnym plikiem i głośnością: rar dla mnie/party, epik dla
mnie/party, żółta faza, ulubione, pięć celów (złoto, psycho, odłamki, przedmioty, event),
cztery eventy (15 minut, 5 minut, start, koniec). Jest głośność ogólna, sprawdzenie
i „Wyczyść wszystko”.

## 6. Depozyt i plecak

![Depozyt](images/storage.png)

Zakładki skrzyń i **„Plecak”**; sekcje Ulubione, Wszystko, Wyposażenie, Drify, Orby,
Przedmioty z wyszukiwaniem, stronami i oznaczeniem przypisanych. **„Założone”** jest tylko
w plecaku: liczba znanych założonych przedmiotów i ładunki. Ładunki są liczone po każdej
walce i rundzie, przetrwają przelogowanie i zmianę postaci, a niedokończone wejście czeka
24 godziny; jest pole powiadomień o pozostałych ładunkach.

**„Zapasy”** — reguły dla przedmiotu lub grupy, tryb „Suma” albo „Pary”, próg. Liczone są
tylko skrzynie, bąbelek jest przyklejony, a prawy przycisk ukrywa go do uzupełnienia.

## 7. Składanie

![Składanie](images/assembly.png)

Zakładki **Drify, Orby, Synergetyki, Dusze Vorlingów**. Dla Vorlinga jest pomocnik:
sekwencja grobów 1–6, wydane kamienie i esencje, przeliczenie po błędzie.

## 8. Łapanie czempionów

![Czempiony](images/champ_tracker.png)

Cztery zakładki: **Uruchomione, Ulubione, Wszystkie, Autofiksacja**. Kliknięcie kafla
uruchamia lub restartuje timer. Po zadziałaniu pojawia się zielony napis
**„RESPAWN M:SS”** — pozostałe okno respawnu, a 5 minut wcześniej ostrzeżenie
„Wkrótce odrodzenie!”.

**★** — ulubione: po zabiciu program zapyta, czy uruchomić timer. **„A”** — autofiksacja:
autostart tylko z listy autofiksacji. Jest filtr po nazwie, zamykanie klawiszem Esc
i dwie kopie kafla u podwojonych czempionów.

## 9. Mapy

Okno pokazuje mapę bieżącej lokacji ze znacznikami portali, NPC, przedmiotów, wrogów,
informacji i własnych. Znaczniki są filtrowane po typie, podpisywane i wyszukiwane na
wszystkich mapach. Kółko — zoom, przeciąganie — przesuwanie, prawy przycisk — kopiowanie
współrzędnych lub dodanie znacznika. Jest tryb „Cały ekran”.

Własne znaczniki łączą się w grupy, są eksportowane i importowane (dodaj albo zamień
z kopią zapasową) i usuwane zbiorczo. Gotowy katalog znaczników pobierany jest z jsDelivr.
Obrazy map są osobnym patchem — bez niego okno zaproponuje pobranie.

## 10. Czat

![Czaty](images/chat.png)

Główny przełącznik **„Zapisuj i przetwarzaj czat”** jest domyślnie wyłączony. Log trafia do
`chat_log.txt` obok programu, jest tryb „Cała historia”.

Filtr po kanałach, postaciach i ignorowanych; ignorowane wiadomości i tak trafiają do pliku.
Słowa wyzwalające włącza się pojedynczo. Prawy przycisk kopiuje nick, wiadomość albo
wszystko. Jest autoprzewijanie i licznik nieprzeczytanych; gdy okno jest otwarte,
powiadomienia liczą się jako przeczytane.

## 11. Eventy, faza walki i lampa

![Eventy](images/events.png)

Eventy są pokazane jako kółka: okno dopasowuje się do rozmiaru, timery są sortowane po
pozostałym czasie, układ może być pionowy lub poziomy, a przezroczystość ustawia się osobno
dla okna, tła i ikony. Wendigo i Jastrząb przedłużają się automatycznie. **Ctrl+F3** ukrywa
zbędne timery.

**„Powiadomienia eventów”** to budzik dla Jastrzębia i Wendigo: dowolna liczba przypomnień
N minut przed lub po starcie, własny plik albo preset, powtarzane co cykl.

**„Faza walki”** pokazuje „WALKA”, „KONIEC” i tymczasowy „DROP”. Lampa świeci na fioletowo
podczas walki, na żółto przy końcu walki, na zielono przy KOŃCU, kolorem rzadkości przy
dropie, a płomieniem — przy ulubionym. Ustawia się przezroczystość, szerokość, czas życia
i zestawy statusów; okno można przywiązać do gry albo do górnej krawędzi monitora.

## 12. Pomocnicy, trenery i ulepszanie

**Ośmiu pomocników**, każdy to osobne okno z własną pozycją i skalą, włączane polami
wyboru; wyłączony pomocnik nie czyta pakietów:

- **Miasto Draugul — przedmioty** (T4) i **Miasto Ivravul — przedmioty** (T3) — co nieść.
- **Szyfr (gabinet haradota)** i **Sypialnia Setkhosa — kolory**.
- **Tarul: symbole** — kolejność zabijania, **Hvar: stoły** — trzy premie i oznaczanie paczek.
- **Grzyby** — 20 grzybów naskalnych, licznik na pasku powiadomień.
- **Sidrag — etapy bossa** — cztery przyciski z obrazami przepuszczającymi kliknięcia.

**„Trener Sidraga”** — trzy etapy ze swobodnym przechodzeniem: symbole i cyfry, panel
i arena, przywołania.

**„Tyk Antesa”** — ulepszanie założonego sprzętu i symulator. Zakładka „Wyposażenie” pokazuje
ulepszenie teraz, na +10 i na +20, pasek 0…+20, następny krok z zasobami, wytrzymałość
i tabelę poziomów z szansą, ceną, flaszką, inhibitorem, próbami i złotem. Symulator robi
1000 prób i liczy średnie koszty na jeden doprowadzony przedmiot. Wytrzymałość decyduje
o wyzerowaniu, reol daje +20 wytrzymałości, esencja +10 szansy, inhibitor podnosi szansę
do bazowej, a dvigg podwaja szansę mega-ulepszenia.

## Okna walki i instancji

Uczestnicy z nickami i podpowiedziami: doświadczenie, psycho, złoto i co wypadło podczas
walki lub instancji. Okno instancji przylega do HUD. Zewnętrzne bąbelki łupu są rysowane
po prawej stronie okna (w trybie lustrzanym po lewej); gdy okno jest ukryte, zostaje
kompaktowy panel bez nagłówka. Prawy przycisk zamyka okno.

## Ustawienia i dane

- Trzy języki: rosyjski, angielski, polski.
- 19 odcieni tła i 15 faktur, ustawienia kursora.
- Import bazy **BrokenHud** (rozpoznawanej po FightEquipment, tylko walki z bossami,
  z podsumowaniem) albo własnej bazy, łączenie postaci, filtr nicków na listach.
- Automatyczne sprawdzanie i pobieranie nowej wersji.
- „Ekonomia: taśma” jest dostępna tylko w kompilacji Debug i nie trafia do wydań.

## Instalacja i wymagania systemowe

- Windows 10/11 x64.
- **Npcap** — do przechwytywania ruchu.
- Uruchomienie jako administrator.

Instalator jest dołączony do wydań; przy aktualizacji baza i ustawienia są zachowywane.

## Status

Program jest w rozwoju. Błędy i propozycje — w
[Issues](https://github.com/Radagast88/anteikuHUD/issues).
