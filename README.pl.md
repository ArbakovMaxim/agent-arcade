<img src="docs/brand/arcade-logo-2-512.png" width="96" alt="Logo Arcade" align="right">

# Arcade for Claude Code — tablice, przez które Claude przechodzi karta po karcie

Arcade na [Product Hunt](https://www.producthunt.com/posts/arcade-for-claude-code) · Pisali o Arcade: [dev.ua](https://dev.ua/news/nes-1793778510), [DOU](https://dou.ua/forums/topic/63822/) (po ukraińsku), [WebsCraft](https://webscraft.org/en/blog/arcade-dlya-claude-code-scho-robiti-poki-agent-pratsyuye) (po angielsku)

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · **Polski** · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [中文](README.zh.md) · [한국어](README.ko.md)

> **Beta.** Wszystko, co tu opisano, działa i jest używane na co dzień. Zgłoszenia błędów są bardzo mile widziane — zobacz [Opinie](#opinie).

Wrzuć zadania na tablicę i naciśnij *Kolejka dla Claude*: Claude bierze karty jedną po drugiej, odhacza listę kontrolną i zapisuje wynik na karcie — w jednej sesji albo w kilku naraz, a dwie sesje nigdy nie wezmą tej samej karty. *Agenci* pokazują wszystkie sesje Claude Code z Arcade na twoim komputerze: które pracują, które czekają na zgodę, a które już skończyły. Są też notatnik i kalendarz, które Claude prowadzi razem z tobą, wspólne tablice i czaty dla zespołu oraz gry, książki i filmy na czas czekania. Za darmo i open source.

Cały katalog jest darmowy: gry mają otwarte licencje, książki i audiobooki należą do domeny publicznej. Możesz też grać online z innymi osobami, które czekają na swoich agentów, i rozmawiać ze znajomymi.

![Demo: tablica projektów w Claude Desktop; karta otwiera się jako strona z listą kontrolną, „Wyślij do Claude” ją przekazuje, a Claude odhacza każdy punkt, dopisuje wynik na karcie i przenosi ją do „Gotowe”](https://github.com/user-attachments/assets/c6519d8f-2bb5-4af2-9ebf-c4bfa5c144c6)

*Twoja tablica: karta trafia do Claude jednym przyciskiem, interfejs po angielsku. [Obejrzyj 31-sekundowy film](https://github.com/user-attachments/assets/c9076e68-2db6-4f68-9d88-8a132ce96f6a).*

**Instalacja** — w terminalu:

```
claude plugin marketplace add ArbakovMaxim/agent-arcade
claude plugin install arcade@agent-arcade
```

Albo w Claude Code: `/plugin marketplace add ArbakovMaxim/agent-arcade`, potem `/plugin install arcade@agent-arcade`. Wymaga Claude Code 2.1.275 lub nowszego. [Więcej o instalacji i aktualizacjach](#instalacja)

![Demo: Claude Code dostaje zadanie, nad promptem pojawia się „zagrasz?”, obok czatu działa gra NES, a gdy agent skończy, Arcade woła cię z powrotem; są też książki, audiobooki i artykuły](https://github.com/user-attachments/assets/3d8f79ac-966f-4872-84d5-7aa91534330d)

*Gdy agent pracuje: 31 sekund w Claude Desktop, interfejs po angielsku. [Obejrzyj film w 720p](https://github.com/user-attachments/assets/bbb14c28-2813-40c0-82e6-d7375ddc2253).*

## Funkcje

- **Notatnik i tablice projektów.** Strony, podstrony i listy kontrolne, które prowadzi też Claude, oraz tablice z kolumnami i kartami. *Wyślij do Claude* przekazuje Claude stronę lub kartę: odhacza to, co zrobione, i dopisuje tam wynik. Oznacz stronę lub kartę jako notatki folderu projektu, a każda nowa sesja Claude Code w tym folderze zacznie się od jej tekstu. Strona lub karta pokazuje sformatowany tekst z przyciskami *Edytuj* i *Kopiuj*. Wszystkie otwarte sesje Claude Code dzielą notatnik, więc każda może wziąć własną kartę z tej samej tablicy. Udostępnij tablicę znajomym, a wszyscy pracują na tej samej. Wyślij stronę do Notion lub innej aplikacji albo sprowadź ją stamtąd przez konektory Claude; podyktuj tekst w polu wpisywania Claude i przenieś go na stronę.
- **Claude przechodzi przez twoją tablicę.** *Kolejka dla Claude* przekazuje Claude karty z pierwszej kolumny po jednej: następna idzie, gdy poprzednia jest już w *Gotowe*, a pytanie od Claude albo niedokończona karta zatrzymuje kolejkę. Przy zrobionej karcie widać pliki zmienione przez Claude i ich diff — można ją przyjąć albo zwrócić z komentarzem. Karty mają terminy widoczne w kalendarzu, a na wspólnej tablicy wszyscy widzą, kto wziął którą kartę. Zgłoszenia z GitHuba, Lineara, Jiry lub innego trackera trafiają na tablicę jako karty, a wynik wraca do nich jako komentarz — przez konektory w Claude. *Podsumowanie dnia* tworzy stronę na standup — co trafiło do Claude, co zrobione, co w toku — do wysłania do czatu zespołu.
- **Prompty.** Prośby, które wpisujesz raz po raz, stają się szablonami na jedno naciśnięcie: naciśnięcie wysyła szablon do Claude, jak *Wyślij do Claude*, a *Do pola wpisywania* pozwala go najpierw dokończyć. Udostępnij zestaw znajomym, a cały zespół ma te same prompty. Claude też zapisuje szablony: „zapisz to jako prompt w Arcade”.
- **Dzisiaj.** Pierwszy kafelek w *Pracy* zbiera na jednym ekranie wszystko, co na ciebie czeka: sesje czekające na pozwolenie albo odpowiedź (na pytanie z opcjami odpowiada się od razu tam), dzisiejsze wydarzenia, karty z terminem na dziś i po terminie, karty wzięte przez ciebie na wspólnych tablicach, nieprzeczytane czaty i jedną linijkę z limitami Claude. Sesje, które skończyły odpowiadać, gdy cię nie było, mają osobny blok z początkiem odpowiedzi Claude.
- **Agenci.** *Agenci* w sekcji *Praca* pokazują każdą sesję Claude Code z Arcade na tym komputerze, według folderu: czy Claude w niej pracuje, pracuje w tle (subagenci Claude'a wciąż działają), czeka na zgodę, skończył odpowiadać, czy sesja jest wolna, i od jak dawna, a także jej kartę i miejsce w kolejce. Gdy Claude w innej sesji zadaje pytanie z opcjami, odpowiesz przyciskiem prosto w jej karcie. Gdy inna sesja prosi o zgodę lub zadaje pytanie, mówi o tym komunikat w twoim własnym panelu, a powiadomienie systemowe z dźwiękiem dociera nawet wtedy, gdy Claude Code jest zminimalizowany. Kolejka tablicy może działać w kilku sesjach naraz, a dwie sesje nie dostaną tej samej karty. Każda karta pokazuje też gałąź git i niezacommitowane pliki sesji, a gdy dwie sesje edytują ten sam plik — ostrzega. Sesja, która skończyła odpowiadać, pokazuje pierwsze słowa odpowiedzi Claude, kiedy skończyła i ile plików zmieniła.
- **Limity.** Kafelek *Limity* w sekcji *Praca* pokazuje okna limitów Claude — 5 godzin, tydzień i limit wydatków — z procentem, paskiem i godziną odnowienia każdego z nich, a także kontekst i koszt tej i innych twoich sesji. Liczby pochodzą od samego Claude Code. Jeśli limit skończy się w trakcie kolejki tablicy, jeden przycisk wznowi ją po odnowieniu. Pod oknami 5 godzin i tygodnia linijka mówi mniej więcej, kiedy okno skończy się w obecnym tempie.
- **Kalendarz.** W Desktop miesiąc z kafelków dni tej samej wielkości, z kropką w kolorze każdego wydarzenia; w terminalu i VS Code lista najbliższych. Wydarzenie dodaje się jedną linijką, np. „fri 9:30 standup”, i może się powtarzać codziennie, w dni robocze, co tydzień, co miesiąc albo co roku. Wybierz jego kolor i kiedy przypomnieć, z listy albo własnymi słowami (np. „45 min before” albo „the day before at 20:00”); przypomnienie przychodzi jako powiadomienie systemowe. Są tam również terminy kart z tablic. Claude też dodaje i zmienia wydarzenia: „dodaj rozmowę w piątek o 15:00”. O porze wydarzenia Arcade może dać Claude zadanie: kolejkę tablicy, jedną kartę, szablon albo własny tekst.
- **Znajomi i czaty.** Opcjonalne logowanie przez GitHub utrzymuje te same ustawienia na wszystkich twoich komputerach i daje ci @nick; dodawaj znajomych po dokładnym nicku, sprawdzaj, kto jest online, udostępniaj tablice, zapraszaj do gry i rozmawiaj we dwoje lub w grupach.
- **Wie, co robi agent.** Gdy agent skończy lub poprosi o zgodę, nad grą pojawia się baner — graj dalej, zatrzymaj grę albo wróć prosto do agenta (zachowanie wybierasz w ustawieniach). W Claude Desktop Arcade może też zamknąć kartę, w której coś oglądasz, żeby rozmowa znów była przed tobą.
- **Pojawia się sam.** Po 10 sekundach pracy agenta Arcade proponuje grę nad promptem — albo później, albo nigdy, jak wybierzesz w ustawieniach; nigdy nie przejmuje fokusu, jeśli o to nie poprosisz.
- **Idzie za tobą między sesjami.** Zostaw panel Arcade otwarty, a każda nowa sesja Claude Code otworzy go sama; zamknij go ręcznie, a pozostanie zamknięty.
- **Jedno menu, sześć sekcji.** *Graj*, *Czytaj i słuchaj*, *Oglądaj*, *Społeczność*, *Praca* i *Więcej* — zwiń te, których nie potrzebujesz. Na górze: *Kontynuuj* ostatnią grę, *Szukaj* i *Ulubione*. Przy pierwszym otwarciu Arcade wybierasz, które sekcje pokazywać.
- **61 darmowych gier** na NES (Dendy), Sega Mega Drive, Master System, PlayStation oraz karta *Gry* z grami zręcznościowymi, strzelankami, wyścigami, strategiami, przygodówkami i grami planszowymi.
- **Czytaj i słuchaj.** Klasyka i audiobooki z LibriVox w 30 językach, prosto z Project Gutenberg, Wikiźródeł i LibriVox, a do tego świeże artykuły i odcinki podcastów na temat pracy agenta.
- **Oglądaj.** Świeże filmy z YouTube na temat pracy agenta, Twitch: twoje własne kanały i transmisje na żywo o programowaniu, technologii, nauce i grach retro, a także TikTok: kanał *Dla Ciebie* i wyszukiwanie na stronie samego TikToka, gdzie logujesz się samodzielnie.
- **NES i Flappy Arcade bezpośrednio w Claude Code** — w terminalu, w VS Code i w Claude Desktop. Wszystko inne otwiera się w oknie przeglądarki; w Claude Desktop domyślnie we wbudowanej przeglądarce Claude (strzelanki i tak otwierają się w oknie przeglądarki: wbudowana przeglądarka nie potrafi przechwycić myszy).
- **Gra online.** Gry konsolowe we dwoje przez sieć, deathmatch i kooperacja w Doomie, szachy, go, warcaby i reversi z ludźmi lub z komputerem.
- **„Kto czeka online”.** Arcade pokazuje w Claude Code, gdy ktoś czeka na partnera do gry — z przyciskiem *Dołącz*.
- **Wyszukiwanie i ulubione.** Jedno wyszukiwanie w grach i kanałach Twitcha, pogrupowane według sekcji i gatunku; oznacz grę gwiazdką ☆, aby trzymać ją w *★ Ulubione*.
- **Własne gry.** Dodaj ROM-y, które posiadasz; zostają na twoim komputerze.
- **13 języków interfejsu:** English, Русский, Українська, Español, Français, Deutsch, Português, Italiano, Polski, Türkçe, 日本語, 中文, 한국어 — według języka systemu lub przeglądarki, domyślnie angielski.

## Instalacja

Wymaga **Claude Code 2.1.275 lub nowszego**. *Limity* wymagają Claude Code, który podaje limity wtyczkom (sprawdzone na 2.1.302 i 2.1.316); w starszym ten ekran o tym powie, a reszta Arcade działa jak zwykle.

W terminalu dwa polecenia: dodaj marketplace Arcade (to repozytorium), a potem zainstaluj z niego wtyczkę:

```
claude plugin marketplace add ArbakovMaxim/agent-arcade
claude plugin install arcade@agent-arcade
```

Albo w sesji Claude Code:

```
/plugin marketplace add ArbakovMaxim/agent-arcade
/plugin install arcade@agent-arcade
```

Albo jednym krokiem, który przy okazji dodaje marketplace — w terminalu lub w sesji:

```
claude plugin install arcade --marketplace ArbakovMaxim/agent-arcade
```

```
/plugin install arcade --marketplace ArbakovMaxim/agent-arcade
```

Wtyczka instaluje się dla wszystkich sesji i aplikacji. Rozszerzenie VS Code nie ma polecenia `/plugin` — zainstaluj ją z terminala, a rozszerzenie podchwyci ją w nowej rozmowie.

**Aktualizacja:**

```
/plugin marketplace update agent-arcade
/plugin update arcade@agent-arcade
```

Potem uruchom ponownie Claude Code. Marketplace pobiera tylko wtyczkę — kilka MiB, bez strony Arcade — więc aktualizacja trwa kilka sekund. Jeśli Arcade jest już zainstalowany, nic nie musisz robić: przy następnej aktualizacji marketplace przełączy się sam.

Jeśli `/plugin update` pisze *already at the latest version*, a wyszła już nowsza wersja Arcade, marketplace się nie odświeżył. Dlaczego — pokaże `claude plugin marketplace update agent-arcade` w terminalu. Jeśli widzisz *timed out*, daj klonowaniu 10 minut:

```
CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS=600000 claude plugin marketplace update agent-arcade
```

W PowerShell: `$env:CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS=600000; claude plugin marketplace update agent-arcade`. Potem jeszcze raz uruchom `/plugin update arcade@agent-arcade`.

**Odinstalowanie:** `/plugin uninstall arcade@agent-arcade`

## Jak używać

- **`/arcade`** otwiera menu w dowolnej chwili.
- Zostaw panel otwarty, a nowe sesje otworzą go same: w terminalu przy starcie, w Desktop i VS Code, gdy połączą się z sesją; klawiatura zostaje przy prompcie. Zamknij go ręcznie (krzyżykiem albo Esc), a przestanie otwierać się sam, dopóki znów go nie otworzysz.
- Gdy agent pracuje dłużej niż 10 sekund, nad promptem pojawia się *„zagrasz?”*: **`1`** — graj tutaj, w panelu; **`2`** — w oknie przeglądarki (tam, gdzie to możliwe); **`3`** — nie teraz, a potem wybierasz, jak długo nie pytać: 5 lub 10 minut, do ponownego uruchomienia Claude (we wszystkich sesjach na tym komputerze) albo tylko tym razem. W Ustawienia → Powiadomienia możesz wybrać, kiedy się pojawia — od 10 sekund do 5 minut — albo je wyłączyć.
- Strzałki lub Tab do wyboru, Enter do otwarcia; mysz też działa. Sterowanie jest opisane pod każdą grą.
- Gdy agent skończy lub czeka na zgodę, nad grą pojawia się baner: **Wróć do agenta** albo **Graj dalej**.

### Menu

| Sekcja | Co zawiera |
|---|---|
| *(na górze)* | **▶ Kontynuuj** ostatnią grę, **🔍 Szukaj**, **★ Ulubione** |
| **Graj** | NES, Sega, Master System, PlayStation, Gry; *Dołącz*, gdy ktoś czeka online; **Moje gry** |
| **Czytaj i słuchaj** | Książki, Audiobooki, Artykuły, Podcasty |
| **Oglądaj** | YouTube, Twitch, TikTok |
| **Społeczność** | Znajomi, Czaty, **Zaloguj się przez GitHub** (albo **Konto** po zalogowaniu) |
| **Praca** | Dzisiaj, Notatnik, Tablica projektów, Prompty, Kalendarz, Agenci, Limity |
| **Więcej** | Okno Arcade, Ustawienia, 🌐 język, 🐞 Zgłoś błąd, ☕ Wesprzyj projekt |

Kliknij tytuł sekcji, aby ją zwinąć lub rozwinąć. Zwinięta sekcja pokazuje `▸` i liczbę kafelków w środku, a *Społeczność* także nowe wiadomości 💬 i zaproszenia do znajomych 👥. Arcade pamięta, które sekcje są zwinięte. Niepotrzebną sekcję można ukryć w **Ustawieniach**: znika wtedy z menu całkowicie, razem z tytułem i kafelkami; *Więcej* z ustawieniami zostaje zawsze. Po zalogowaniu nagłówek menu pokazuje twój @nick z tymi samymi licznikami.

**Wyszukiwanie** rusza od dwóch liter i znajduje tytuł lub gatunek, bez względu na wielkość liter i znaki diakrytyczne. Wyniki są pogrupowane według sekcji i gatunku, na przykład *Gry · Strzelanki*. Gwiazdka ☆ przy grze dodaje ją do **★ Ulubione** (do 100), uporządkowanych według sekcji i gatunku, najnowsze na początku. Książki i audiobooki mają własne wyszukiwanie, po tytule lub autorze.

### Gdzie co się otwiera

| | NES (Dendy), Flappy Arcade | Sega, Master System, PlayStation, pozostałe Gry; książki, audiobooki, artykuły, podcasty, filmy |
|---|---|---|
| **Terminal** | w panelu (grafika pikselowa, gdzie terminal ją obsługuje, w przeciwnym razie bloki tekstu) | okno przeglądarki |
| **VS Code** | w panelu | okno przeglądarki |
| **Claude Desktop** | w panelu | wbudowana przeglądarka Claude lub okno przeglądarki (wybór w ustawieniach); strzelanki — zawsze okno przeglądarki |

Okno przeglądarki to osobne okno Arcade (w domyślnej przeglądarce lub tej wybranej w ustawieniach), a nie karta między twoimi zwykłymi. Czaty działają bezpośrednio w panelu — w terminalu i w Desktop; *Otwórz jako stronę* otwiera je tak samo na stronie. Notatnik, tablice projektów, kalendarz i agenci działają w panelu. TikTok otwiera się w Desktop we wbudowanej przeglądarce Claude, a gdzie indziej — w domyślnej przeglądarce, w której najpewniej masz już zalogowane konto.

## Notatnik i tablice projektów

Oba są w sekcji *Praca* menu.

- **Notatnik.** Strony i podstrony; wiersz zaczynający się od `# ` to nagłówek, od `- ` — punkt, od `- [ ] ` — punkt listy kontrolnej, który odhacza się naciśnięciem. Notatnik jest przechowywany na tym komputerze — do 200 stron, 20 000 znaków na stronę.
- **Edycja i kopiowanie.** Strona lub karta pokazuje sformatowany tekst — nagłówki, listy, listę kontrolną — w Desktop i VS Code, a w terminalu jako wiersze. *Edytuj* otwiera w jej miejscu pole z tekstem: Enter zapisuje, *Anuluj* odrzuca zmianę, a to, co w międzyczasie zmieni Claude lub inna sesja, pojawia się w polu. *Kopiuj* umieszcza całą stronę w schowku — w panelu Desktop tekst można zaznaczać tylko w polach do wpisywania, więc właśnie tak kopiuje się stronę.
- **Claude też go prowadzi.** *Wyślij do Claude* przekazuje stronę Claude, albo po prostu poproś Claude, żeby coś zapisał w Arcade. Claude używa narzędzia `mcp__arcade__notes`, które zmienia tylko notatnik i niczego nie usuwa. Jeśli zmiana Claude ci się nie podoba — *Przywróć tekst sprzed zmiany Claude*.
- **Notatki projektu.** Na stronie lub karcie tablicy *Kontekst dla folderu: api* robi z niej notatki folderu, w którym pracuje ta sesja — jedna strona na folder, a jedna strona może służyć kilku folderom. Każda nowa sesja Claude Code w tym folderze dostaje tekst strony na początku, jako osobną sekcję promptu, „Project notes from the Arcade notebook”. W trakcie sesji sekcja się nie zmienia: zmiana działa od następnej sesji lub po `/clear`. Strona dłuższa niż 8000 znaków trafia tam przycięta, a strona o tym ostrzega. *Agenci* pokazują, którą stronę dostała sesja. Claude może dopisywać do strony decyzje projektu przez `mcp__arcade__notes`; sekcja prosi go tylko o dopisywanie, nigdy o zastępowanie tekstu. Stronę oznaczasz tylko ty i tylko dla folderu sesji, w której teraz jesteś; bez oznaczenia do promptu nic nie trafia, a Arcade nigdy nie pisze do `CLAUDE.md`. Jeśli ktoś inny edytuje oznaczoną kartę wspólnej tablicy, w kontekście zostaje poprzednia wersja: karta pokazuje *Zmienione przez @nick*, dopóki nie naciśniesz *Weź tę wersję do kontekstu*.
- **Notion i inne aplikacje** — przez konektory Claude, więc Arcade nie potrzebuje kluczy ani haseł: *Wyślij do Notion*, *Do innej aplikacji*, *Importuj z Notion lub innej aplikacji*. Połączoną stronę można zaktualizować w aplikacji albo ponownie z niej zaimportować.
- **Głosem.** Podyktuj tekst w polu wpisywania Claude systemowym dyktowaniem (Win+H w Windows, dwa razy Fn w macOS), a potem naciśnij *Weź z pola wpisywania Claude* — tekst trafi na koniec strony.
- **Tablica projektów.** Kolumny — *Do zrobienia*, *W toku*, *Gotowe* albo własne, do 8 — i karty; karta to strona notatnika z tekstem i listą kontrolną. Naciśnij kartę, aby ją wybrać i przenosić strzałkami, a jeszcze raz — aby ją otworzyć. Claude też może prowadzić tablicę: *Wyślij do Claude* albo poproś go, żeby rozłożył zadania na tablicy w Arcade.
- **Wspólne tablice.** Po zalogowaniu z @nickiem zaznacz znajomych i naciśnij *Udostępnij*: wszyscy mają te same karty, kolumny i nazwę, a zmiany docierają w ciągu kilku sekund. Właściciel zaprasza kolejnych znajomych, usuwa uczestników i kasuje tablicę ze strony Arcade; opuścić ją może każdy; cokolwiek się stanie, każdy zachowuje własną kopię. Do 3 własnych wspólnych tablic, do 20 osób i 200 kart na tablicy.
- **Kilka sesji naraz.** Wszystkie otwarte sesje Claude Code na tym komputerze dzielą jeden notatnik i jego tablice: co jedna sesja doda, zmieni lub odhaczy, pozostałe widzą po kilku sekundach, więc każda sesja może prowadzić własną kartę tej samej tablicy.
- **Kolejka dla Claude.** Na tablicy *Kolejka dla Claude* przekazuje Claude pierwszą kartę z pierwszej kolumny i przenosi ją do drugiej kolumny, jeśli tablica ma ich więcej niż dwie. Gdy Claude skończy odpowiadać, a ta karta jest już w ostatniej kolumnie, następna idzie sama — do 10 kart na jedno uruchomienie. Kolejka się zatrzymuje, gdy Claude zada pytanie, jego odpowiedź zostaje przerwana lub kończy się błędem, karta nie jest w ostatniej kolumnie albo wyślesz Claude coś innego — dalej decydujesz ty. Prośba o zgodę jej nie zatrzymuje: jeśli zgodę dano — ty albo tryb automatyczny — a karta jest w ostatniej kolumnie, idzie następna. *Zatrzymaj kolejkę* pozwala Claude dokończyć bieżącą kartę, ale następnej już nie dostanie. Na wspólnej tablicy karty wzięte przez kogoś innego są pomijane. Kolejka może działać w kilku sesjach naraz — zobacz [Agenci](#agenci). Jeśli limit Claude skończy się w trakcie kolejki, można ją wznowić po odnowieniu — zobacz [Limity](#limity).
- **Sprawdzenie między kartami.** Na ekranie tablicy w polu *Sprawdzenie między kartami* wpisz polecenie, np. `npm test`; karta może mieć własne — w polu *Własne sprawdzenie*. Gdy Claude skończy odpowiadać, a karta jest już w ostatniej kolumnie, kolejka uruchamia polecenie w folderze sesji (najwyżej 10 minut) i dopiero potem przekazuje następną. Kod wyjścia 0 — następna idzie. W przeciwnym razie kolejka się zatrzymuje, karta wraca do drugiej kolumny z oznaczeniem *Sprawdzenie nie przeszło*, a Claude dostaje koniec wyniku, żeby to naprawić i znów przenieść kartę; gdy uruchomisz kolejkę ponownie, Arcade najpierw sprawdzi tę kartę. Tuż pod nim *Próby naprawy po nieudanym sprawdzeniu* ustawiasz na 0 (domyślnie: kolejka się zatrzymuje, jak wyżej), 1 albo 2. Przy 1 lub 2 nieudane sprawdzenie nie zatrzymuje działającej kolejki: Claude dostaje wynik z „Próba naprawy 1 z 2”, usuwa przyczynę i znów przenosi kartę, a Arcade sam uruchamia sprawdzenie ponownie — jeśli przejdzie, idzie następna. Claude dostaje prośbę, żeby nie osłabiać ani nie wyłączać sprawdzeń i testów. Gdy karcie skończą się próby, kolejka się zatrzymuje i czeka na ciebie (*Próby naprawy się skończyły.*); próby liczą się od nowa przy każdym uruchomieniu kolejki. Karta, która przeszła po naprawie, dostaje oznaczenie *Sprawdzenie przeszło za 2. podejściem* z plikami, które zmienił Claude, a jeśli są wśród nich testy, Arcade poprosi, żeby sprawdzić, czy nie zostały osłabione. Wynik widać na tablicy, a *Podsumowanie dnia* dodaje go na swoją stronę. Jeśli kolejka działa w kilku sesjach, sprawdzenie uruchamia ta, która robiła kartę. Polecenie działa bez pytania o pozwolenie, jak hook Claude Code, i jest zapisane tylko na tym komputerze: nie w notatniku i nie na wspólnej tablicy, a ani Claude, ani członkowie tablicy go nie zmienią. Bez polecenia kolejka działa jak dotąd.
- **Przegląd karty.** Gdy Claude przeniesie do ostatniej kolumny przekazaną kartę — przyciskiem *Wyślij do Claude* albo z kolejki — Arcade zapisuje, co od tej chwili zmieniło się w folderze git sesji, a pod kartą na tablicy pojawia się *plików: 4 · +120 −15*. Naciśnij, a otworzy się *Przegląd* karty: pliki z dodanymi i usuniętymi wierszami, diff każdego pliku (długi jest przycięty) i commity. *Przyjmij* tylko oznacza kartę *✓ przyjęto* — Arcade niczego nie commituje ani nie wypycha. *Zwróć z komentarzem* przenosi kartę z powrotem do drugiej kolumny z oznaczeniem *↩ zwrócono* i dopisuje do niej twój komentarz; Claude dostaje ją tak samo jak przy *Sprawdzenie nie przeszło* — jako pierwszą w działającej kolejce, od razu, jeśli Claude w tej sesji akurat nie pracuje, albo gdy skończy odpowiadać. Jeśli w tym samym folderze pracowała inna sesja, przegląd powie, że nie da się ustalić, czyje to zmiany. Pliki i diffy zostają na tym komputerze: na wspólnej tablicy inni widzą tylko ✓ lub ↩ i komentarz. *Podsumowanie dnia* liczy przyjęte i zwrócone karty.
- **Terminy.** Pole *Termin* karty przyjmuje „fri”, „tomorrow”, „20.11” albo „2026-11-20”. Data jest widoczna pod kartą na tablicy — w kolorze ostrzeżenia, gdy minęła, a karta nie jest zrobiona — i w kalendarzu, który przypomni o 9:00 tego dnia, chyba że karta jest już w ostatniej kolumnie. Claude też ustawia terminy.
- **Kto wziął kartę.** Na wspólnej tablicy *Wyślij do Claude* oznacza kartę jako twoją, a wszyscy widzą pod nią „w toku u @nick”. Jeśli wziął ją już ktoś inny, Arcade najpierw o tym powie; naciśnij jeszcze raz, żeby mimo to wysłać ją do swojego Claude. *Zwolnij kartę* ją zwalnia.
- **Zgłoszenia z trackera.** Na tablicy wybierz tracker — GitHub, Linear, Jira albo *Inny tracker* — i wpisz, skąd brać zgłoszenia: `owner/repo`, klucz zespołu lub projektu albo link. Claude czyta do 20 otwartych zgłoszeń przez konektor tego trackera i dodaje jako karty te, których jeszcze nie ma na tablicy. Na takiej karcie *Wynik do trackera* z nazwą trackera sprawia, że Claude pisze w zgłoszeniu krótki komentarz o tym, co zrobiono; zgłoszenia nie zamyka i nie zmienia jego statusu. Arcade nigdy nie łączy się bezpośrednio z trackerami i nie przechowuje kluczy: wszystko idzie przez konektory dodane w Claude — GitHub, Linear, Atlassian dla Jiry, Asana, ClickUp, monday.com i inne. Bez konektora Claude o tym powie i wyjaśni, gdzie go dodać.
- **Podsumowanie dnia.** Przycisk pod tablicami i w notatniku tworzy stronę „Podsumowanie DD.MM”: co dziś trafiło do Claude, co zrobione — karty przeniesione do ostatniej kolumny, odhaczone punkty — i co jest jeszcze w toku. Możesz ją przekazać Claude, poprawić albo wysłać do czatu.
- **Wyślij do czatu.** Po zalogowaniu *Wyślij do czatu* wysyła dowolną stronę do jednego z twoich ostatnich czatów jako tekst, z zachowaniem nagłówków i znaczników listy kontrolnej.

## Prompty

Kafelek w sekcji *Praca* menu: twoje własne szablony promptów, każdy trafia do Claude jednym naciśnięciem.

- **Szablony.** Szablon to nazwa na przycisku i tekst, który trafi do Claude. Wpisz nazwę w *Nowy szablon*, potem tekst; Enter zapisuje. Szablony leżą w zestawach: pierwszy trafia do *Moje prompty*, a *Nowy zestaw* tworzy kolejny. Szablon można przemianować, edytować, przesunąć przyciskami *↑ Wyżej* i *↓ Niżej* i usunąć drugim naciśnięciem.
- **Jedno naciśnięcie.** Naciśnięcie szablonu wysyła jego tekst do Claude bez zmian, jak *Wyślij do Claude*: od razu, jeśli Claude jest wolny; gdy jest zajęty, szablon czeka w polu wpisywania, aż go wyślesz. *Do pola wpisywania* dodaje go do tekstu, który już tam jest, bez wysyłania, żeby można go było dokończyć. Pod każdym szablonem widać pierwszy wiersz jego tekstu; ✎ otwiera go do edycji.
- **Claude też je zapisuje.** Powiedz „zapisz to jako prompt w Arcade”, a Claude doda szablon narzędziem `mcp__arcade__notes`.
- **Wspólne zestawy.** Po zalogowaniu z @nickiem otwórz *Ustawienia zestawu*, zaznacz znajomych i naciśnij *Udostępnij*: wszyscy mają te same szablony i nazwę, a zmiany docierają w ciągu kilku sekund. Wspólne zestawy znajomych same pojawiają się w twoich *Promptach*. Tak jak przy [wspólnych tablicach](#notatnik-i-tablice-projektów), właściciel zaprasza i usuwa uczestników, opuścić zestaw może każdy, a każdy zachowuje własną kopię. Wspólne zestawy wliczają się do twoich 3 własnych wspólnych tablic.
- **To nie polecenia.** Szablony to przyciski panelu Arcade, a nie polecenia Claude Code: polecenia z ukośnikiem i skille działają jak dotąd. Szablony są przechowywane na tym komputerze razem z notatnikiem i wliczają się do jego 200 stron.

## Kalendarz

Jest w sekcji *Praca* menu. Tak jak notatnik, kalendarz jest przechowywany na tym komputerze, w magazynie wtyczek Claude Code, i dzielą go wszystkie otwarte sesje.

- **Miesiąc i dzień.** W Desktop siatka miesiąca z kafelków dni tej samej wielkości, ze strzałkami i *Dzisiaj*: u góry data, pod nią kropka w kolorze każdego wydarzenia (do trzech, potem „+N”). Wybrany dzień ma wyróżnioną ramkę, dzisiejszy — podbarwione tło. Pod siatką są wydarzenia wybranego dnia, a niżej *Najbliższe* na kolejne 30 dni, jako karty w kolorze wydarzenia. W terminalu i VS Code to lista *Najbliższe*.
- **Wydarzenie jedną linijką:** „fri 9:30 standup”, „tomorrow 15:00 call”, „12.11 review”, „2026-11-20 10:00 demo”. Bez dnia — na dzień wybrany w siatce (w terminalu na dziś), bez godziny — na cały dzień. Słowa oznaczające dni są rozumiane po angielsku i po rosyjsku.
- **Powtarzanie.** Nie powtarza się, codziennie, w dni robocze, co tydzień, co miesiąc albo co roku; dzień wydarzenia to dzień, w którym zaczyna się seria. Można to też napisać jedną linijką: „every friday 10:00 retro”, „on weekdays 9:30 standup”.
- **Kolor.** Niebieski, zielony, żółty, pomarańczowy, czerwony, fioletowy, różowy lub szary; domyślnie niebieski.
- **Przypomnienie.** Wybierz je z listy: na początku, 5, 10, 15 lub 30 minut, 1 lub 2 godziny, dzień, dwa dni lub tydzień wcześniej; przy wydarzeniu całodniowym o 9:00, 8:00 lub 7:00 tego dnia, dzień wcześniej o 21:00, 18:00 lub 9:00, dwa dni lub tydzień wcześniej o 9:00. Albo wpisz własny czas, po angielsku lub po rosyjsku: „45 min before”, „at 14:30”, „the day before at 20:00” — nie później niż początek i nie wcześniej niż tydzień przed. W aplikacji Claude na telefonie, która nie ma listy, przycisk przełącza kolejne opcje.
- **Powiadomienia.** Przypomnienie przychodzi jako powiadomienie systemowe i krótki komunikat, dopóki otwarta jest choć jedna sesja Claude Code; pokazuje je jedna sesja, a nie wszystkie. Przypomnienie pominięte, gdy Claude Code był zamknięty, pojawi się przy następnym uruchomieniu jako *Pominięte*, jeśli wydarzenie było mniej niż dobę temu.
- **Claude też go prowadzi** — narzędziem `mcp__arcade__calendar`, które zmienia tylko kalendarz: „dodaj rozmowę w piątek o 15:00”, „co mam jutro?”, „zrób demo na czerwono”.
- **Terminy kart.** Karty z tablic, które mają termin, widać w ich dniu jako wpisy na cały dzień, oznaczone jako *zrobione*, gdy karta jest w ostatniej kolumnie; zmienia się je na samej karcie.
- **Z harmonogramu: zadanie dla Claude.** W wydarzeniu *Wyślij do Claude* wybiera, co Claude dostanie o porze wydarzenia: kolejkę tablicy, jedną kartę, szablon z sekcji [Prompty](#prompty) albo własny tekst; przy wydarzeniu całodniowym — o 9:00. Powtarzanie działa jak zwykle. Claude też może to ustawić: „w każdy dzień roboczy o 9:00 wysyłaj do Claude kolejkę tablicy Wydanie”.
- **Gdzie się uruchamia.** Wydarzenie zapamiętuje folder, w którym je ustawiono; zadanie trafia do uruchomionej sesji Claude Code w tym folderze, tylko do jednej. Gdy Claude jest zajęty, zadanie czeka, aż skończy odpowiadać. *Uruchamiaj w tym folderze* przenosi je do folderu bieżącej sesji.
- **Pominięte zadania.** Jeśli w tym folderze nie była uruchomiona żadna sesja — Claude Code był zamknięty, komputer spał albo po ponownym uruchomieniu Desktop tej sesji jeszcze nie otwarto — zadanie samo nie uruchamia się z opóźnieniem i nigdy nie trafia do sesji innego folderu. Powie o nim dowolna uruchomiona sesja z Arcade — powiadomieniem systemowym, jedna, a nie wszystkie. Sesja tego folderu po uruchomieniu pokaże krótki komunikat, a u góry kalendarza *Pominięte* z *Uruchom teraz* i *Nie uruchamiaj*. Zadanie pominięte ponad dobę temu jest po cichu pomijane.
- **Czego nie obiecuje.** Działa tylko wtedy, gdy Claude Code jest otwarty, a komputer nie śpi; Arcade nie budzi komputera ani nie uruchamia Claude Code. Po ponownym uruchomieniu Desktop sesje stoją, dopóki do nich nie wejdziesz — wejdź do sesji folderu zadania. Zadanie idzie w bieżącym trybie zgód sesji, a Arcade nie daje nowych uprawnień: poza Auto Claude może czekać na twoją zgodę.
- **Obok innych harmonogramów.** Claude Code ma własne: `/loop` powtarza prompt w bieżącej sesji, zaplanowane zadania w Desktop uruchamiają sesję według timera, a zaplanowane zadania w chmurze działają nawet wtedy, gdy twój komputer jest wyłączony. Harmonogram Arcade dotyczy twoich tablic i kalendarza: zadania widać w siatce miesiąca obok twoich wydarzeń, trafiają do już uruchomionej sesji w folderze projektu i działają tak samo w terminalu, VS Code i Desktop.
- Nie synchronizuje się jeszcze z kalendarzami Google ani Apple.

## Agenci

Są w sekcji *Praca* menu: sesje Claude Code z Arcade na tym komputerze, każda nazwana według swojego folderu, twoja oznaczona jako *ta sesja*.

- **Co robi każda.** *Czeka na zgodę*, *czeka na odpowiedź*, *skończył odpowiadać*, *pracuje*, *pracuje w tle · agentów: 2* lub *wolna* — i od jak dawna, z kartą, nad którą pracuje, i miejscem w kolejce, np. *Kolejka: karta 3 z 10*. *Pracuje w tle* znaczy, że tura Claude'a dobiegła końca, ale subagenci uruchomieni w tej sesji wciąż działają: *skończył odpowiadać*, komunikat o tym i następna karta z kolejki czekają, aż skończą. Sesje czekające na zgodę są na początku. W Desktop każda sesja to karta, w terminalu i VS Code — wiersz. Zamknięta sesja znika w mniej niż minutę.
- **Znajdź ją po folderze.** Arcade nie może otworzyć za ciebie innej sesji; nazwa folderu podpowie, które to okno lub zakładka.
- **Odpowiedz stąd.** Gdy Claude w innej sesji zadaje pytanie z opcjami, jej karta pokazuje pytanie i opcje jako przyciski. Jedno pytanie wysyła się po pierwszym naciśnięciu; jeśli jest ich kilka, wybierz opcje i naciśnij *Odpowiedz*. W ciągu sekundy Claude w tamtej sesji dostanie odpowiedź tak, jakby udzielono jej w niej samej. Prośba o zgodę też jest widoczna — z narzędziem i poleceniem, np. *Bash: npm test* — ale zgodę daje się tylko w samej sesji.
- **Jedna kolejka, kilka sesji.** Naciśnij *Kolejka dla Claude* na tej samej tablicy w każdej sesji, a następną kartę weźmie ta, która jest wolna; dwie sesje nie dostaną tej samej karty. Sesja, która dołącza, mówi o tym: *Na tej tablicy kolejka już działa w sesji „api”*. Każda sesja zatrzymuje własną kolejkę według tych samych zasad — pytanie od Claude, niedokończona karta, przerwana odpowiedź, inna prośba — i daje do 10 kart na jedno uruchomienie. *Zatrzymaj kolejkę* zatrzymuje tylko tę sesję; *Zatrzymaj wszędzie* zatrzymuje wszystkie, a każda dokończy bieżącą kartę. Pod kartą tablica pokazuje, która sesja ją ma: *w sesji „api”*.
- **Ten sam folder.** Jeśli sesja, która jest już w kolejce, pracuje w tym samym folderze, Arcade ostrzega, że obie sesje mogą edytować te same pliki, i dołącza dopiero po ponownym naciśnięciu *Kolejka dla Claude*. Bezpieczniej użyć osobnego folderu albo git worktree.
- **Co się zmieniło.** W folderze z git karta sesji ma linię w rodzaju *gałąź landing · zmienione pliki: 4 · niezacommitowane*, a jeśli są — także *niewypchnięte commity: 2*; naciśnij ją, a rozwiną się pliki z liczbą dodanych i usuniętych linii. Gdy dwie sesje zmieniają ten sam plik, mówią o tym obie karty — *app.js edytuje też sesja „api”*; sesje w tym samym folderze mają wspólne zmiany i Arcade uprzedza, że nie da się rozróżnić, czyje są. Twoja karta ma *Wyślij do Claude: sprawdź zmiany*: Claude przejrzy niezacommitowane zmiany i powie, co warto poprawić — niczego nie commitując, nie cofając i nie chowając do stasha. Zmiany innych sesji są tylko pokazywane. Każda sesja czyta git we własnym folderze przy starcie i po każdej odpowiedzi Claude — tylko odczyt, bez timera i bez sieci.
- **Co odpowiedział Claude.** Gdy sesja kończy odpowiedź, jej karta pokazuje początek ostatniej odpowiedzi Claude — jedną-dwie linijki bez Markdownu, np. *Naprawiłem logowanie: token odświeża się teraz sam.* — oraz *skończył o 14:05*, a w folderze z git także *zmienione pliki w tej odpowiedzi: 2* (niezacommitowane pliki, które zmieniły się w trakcie odpowiedzi). To pierwsze słowa samej odpowiedzi, przycięte do ok. 160 znaków: żaden model nie jest do tego wywoływany. Gdy sesja znów pracuje, tej linijki nie ma aż do końca odpowiedzi.
- **Komunikaty i powiadomienia.** Gdy inna sesja prosi o zgodę lub zadaje pytanie, krótki komunikat w twoim panelu Arcade mówi *Sesja „api” czeka na zgodę* lub *…czeka na odpowiedź na pytanie*. Powiadomienie systemowe z dźwiękiem mówi to samo o każdej sesji, nawet gdy Claude Code jest zminimalizowany albo na wierzchu jest inna aplikacja: jedno na kilka sesji naraz, np. *Potrzebna twoja uwaga: api, web*, najwyżej raz na 30 sekund i z jednej sesji na tym komputerze, a nie z każdej. Powiadomienie o zakończonej odpowiedzi ma własny dźwięk i domyślnie jest wyłączone, tak jak jego komunikat. W Windows to karta nad wszystkimi oknami, a kliknięcie wysuwa Claude Code na wierzch z otwartymi *Agentami*; dopóki Claude Code jest na wierzchu, karta pomija sesję, w której było ostatnie pisanie lub kliknięcie w panelu Arcade. macOS i Linux nie mówią, które okno jest na wierzchu, więc tam wymieniane są wszystkie sesje. Każde z nich wyłączysz, a zakończoną odpowiedź włączysz w *Ustawienia → Powiadomienia*.
- **Ukryj zbędną.** × obok innej sesji ukrywa ją razem z jej komunikatami i powiadomieniami, dopóki nie przywrócisz jej z *Ukrytych sesji* na dole; ukryta sesja, która czeka na zgodę lub odpowiedź, mówi to tam. Ukryte sesje są pamiętane we wszystkich sesjach.
- **Zostaje na tym komputerze.** Każda sesja trzyma mały plik w `~/.claude/arcade/agents` ze swoim folderem, stanem i kartą, pytaniem lub prośbą o zgodę, na które czeka, a także kontekstem, kosztem i oknami limitów dla [Limitów](#limity); odpowiedź z *Agentów* trafia do sesji jako mały plik obok. W folderze z git jest tam też gałąź i nazwy zmienionych plików z liczbą linii. Gdy sesja kończy odpowiadać, zapisuje tam też początek odpowiedzi Claude i godzinę. Nic nie trafia na stronę Arcade.

## Limity

Są w sekcji *Praca* menu. Liczby pochodzą od samego Claude Code, te same, które pokazuje linia statusu: Arcade niczego sam nie liczy.

- **Okna limitów.** 5 godzin, tydzień i limit wydatków — procent, pasek i godzina odnowienia: „odnowi się o 14:30 (za 1 godz. 20 min)”. Pasek jest niebieski, od 80% żółty, a gdy limit się skończy — czerwony. Okna należą do konta i są wspólne dla wszystkich jego sesji, więc ekran pokazuje najświeższy pomiar ze wszystkich sesji na tym komputerze i ile minut temu go zrobiono.
- **Kiedy się skończy.** Pod oknami 5 godzin i tygodnia linijka mówi, kiedy okno skończy się w obecnym tempie: *Mniej więcej: w tym tempie skończy się około 14:40* albo *Mniej więcej: w tym tempie wystarczy do odnowienia*. Tempo wynika z tego, jak rósł procent okna w ostatniej godzinie pomiarów; dopóki pomiary obejmują mniej niż 10 minut albo procent wzrósł o mniej niż 2% w czasie krótszym niż pół godziny, linijki nie ma — zamiast przypadkowej godziny. Gdy zostało mniej niż pół godziny, linijka jest żółta. To szacunek na podstawie procentów samego Claude Code: Arcade sam nie liczy tokenów.
- **Gdy okien nie ma.** Przed pierwszą odpowiedzią Claude ekran o tym mówi: *Pojawi się po pierwszej odpowiedzi Claude.* Z kluczem API albo przez bramę okien nie ma wcale — tylko kontekst i koszt: okna 5-godzinne i tygodniowe mają subskrypcje Claude (Pro, Max, Team, Enterprise).
- **Ta sesja i inne.** Zapełnienie kontekstu — w procentach i tokenach — i koszt od początku sesji; niżej kontekst i koszt innych sesji na tym komputerze. Te same liczby widać w ich kartach w [Agentach](#agenci).
- **Kolejka po odnowieniu.** Jeśli odpowiedź Claude urwie się w trakcie [kolejki tablicy](#notatnik-i-tablice-projektów), a Claude Code pokazuje okno na 100%, kolejka staje i pisze, kiedy limit się odnowi. *Wznów kolejkę po odnowieniu o 14:31* wznowi ją od tej samej karty minutę po odnowieniu; gdy czeka — *Kolejka „Wydanie” ruszy dalej o 14:31* i *Nie wznawiaj*. Tablicę można zaznaczyć z góry — wtedy jej kolejka ruszy sama, bez przycisku. Jeśli według tego szacunku okno skończy się w ciągu pół godziny, *Kolejka dla Claude* najpierw pyta: *Limit najpewniej skończy się około 14:40. Uruchomić mimo to?* — z *Uruchom* i *Anuluj*; dla tablicy zaznaczonej z góry dodaje *Po odnowieniu kolejka ruszy dalej sama.*
- **Tylko gdy Claude Code jest otwarty.** Wznowić kolejkę może tylko otwarta sesja, gdy komputer nie śpi. Jeśli Claude Code był zamknięty albo komputer spał, *Limity* o tym powiedzą: *Kolejka „Wydanie” nie ruszyła po odnowieniu limitu: Claude Code był zamknięty albo komputer spał*; jeśli zamknięto sesję, która czekała — *…nie wystartowała po odnowieniu limitu: sesja była zamknięta*. × usuwa tę informację.
- **Komunikat przy 80 i 90%.** Gdy okno dojdzie do 80%, a potem do 90%, w panelu Arcade pojawia się krótki komunikat — o każdym progu raz we wszystkich sesjach. Wyłącza się go w *Ustawienia → Powiadomienia*. Ten sam przełącznik obejmuje jeszcze jeden komunikat, raz na okno: gdy w obecnym tempie okno skończy się za mniej niż 20 minut.
- **Który Claude Code.** Nie każda wersja Claude Code podaje limity wtyczkom — sprawdzone na 2.1.302 i 2.1.316. Jeśli twoja ich nie podaje, ekran o tym powie, a reszta Arcade działa jak zwykle.

## Dzisiaj

Pierwszy kafelek w sekcji *Praca* menu: wszystko, co na ciebie czeka, z całego Arcade — na jednym ekranie. Nie przechowuje niczego własnego: wszystko pochodzi z tego, co Arcade już wie.

- **Czekają na ciebie.** Sesje na tym komputerze, które czekają na pozwolenie albo odpowiedź — najdłużej czekające na górze, jak w [Agentach](#agenci). Na pytanie z opcjami odpowiada się tu od razu przyciskiem; pozwolenie daje się tylko w samej sesji.
- **Gdy cię nie było.** Sesje, które skończyły odpowiadać od ostatniego otwarcia *Dzisiaj* lub *Agentów*, najnowsze na górze: *skończył o 14:05 · 12 min temu*, początek odpowiedzi Claude i ile plików się zmieniło. Co raz pojawiło się tutaj, w *Agentach* albo w innej sesji na tym komputerze, drugi raz się nie pokazuje; nie ma też ukrytych sesji ani tych, w których po końcu odpowiedzi była twoja wiadomość lub naciśnięcie w panelu Arcade.
- **W kalendarzu.** Dzisiejsze wydarzenia; te, które już minęły, są bledsze. Naciśnięcie otwiera wydarzenie w [kalendarzu](#kalendarz).
- **Termin.** Karty tablic z terminem na dziś i po terminie, które nie są jeszcze w ostatniej kolumnie, z nazwą tablicy; naciśnięcie otwiera kartę.
- **Moje karty.** Karty na wspólnych tablicach wzięte przez ciebie i jeszcze niezrobione.
- **Czaty.** Nieprzeczytane czaty, jeśli logowanie jest wykonane; naciśnięcie otwiera czat.
- **Limity.** Jedna linijka z [Limitów](#limity), na przykład *5 godzin: 62%, odnowi się o 14:30*; od 80% żółta.

Puste bloki są ukryte; gdy nic nie czeka, ekran mówi *Na dziś to wszystko.* W Desktop sesje są kartami, w terminalu i VS Code wszystko jest linijkami.

## Dla zespołów

Mały zespół może prowadzić swoje zadania w Arcade: jedna wspólna tablica, a kto weźmie kartę, przekazuje ją własnemu Claude.

1. Każdy instaluje Arcade (Claude Code 2.1.275 lub nowszy) — zobacz [Instalacja](#instalacja).
2. `/arcade` → **Społeczność** → **Zaloguj się przez GitHub**: strona GitHuba otwiera się w przeglądarce; potwierdź tam, a potem kliknij *Sign in* na stronie Arcade (jej kod powinien być taki sam jak w panelu). Jeśli to nie działa — *Zaloguj się kodem*.
3. Weź @nick — swoją nazwę z GitHuba jednym kliknięciem albo własną.
4. Dodaj osoby z zespołu do znajomych po dokładnym @nicku; każda przyjmuje zaproszenie u siebie.
5. **Praca** → utwórz tablicę → zaznacz osoby z zespołu → **Udostępnij**.
6. Potrzebujesz tylko tablic i czatów? Przy pierwszym otwarciu Arcade zostaw tylko **Praca** i **Społeczność**. Potem w **Ustawienia → Powiadomienia** naciskaj **Wiersz „Zagrasz?”**, aż pojawi się *wyłączony*: gdy agent pracuje, nad promptem nic się nie pojawi.

Od tej pory: otwórz tablicę, wybierz kartę, **Wyślij do Claude**. Jeśli Claude jest wolny, karta trafia do niego od razu; jeśli jest zajęty, karta czeka w polu wpisywania, aż ją wyślesz. Claude odhacza to, co zrobione, i dopisuje wynik na karcie, a wszyscy na tablicy widzą to w ciągu kilku sekund — i to, kto wziął którą kartę. Ustaw każdej karcie termin, a pojawi się w twoim kalendarzu. Na koniec dnia *Podsumowanie dnia* → *Wyślij do czatu* wrzuci twój standup do czatu zespołu. Czaty są w sekcji **Społeczność**.

Sam prowadzisz kilka sesji Claude Code? Naciśnij *Kolejka dla Claude* na tej samej tablicy w każdej z nich: wolna sesja weźmie następną kartę, a **Praca** → **Agenci** pokazuje, co robi każda sesja.

Dobrze wiedzieć: wspólne tablice i czaty są przechowywane na stronie Arcade i nie są szyfrowane, więc nie trzymaj w nich haseł ani kluczy. Arcade poznaje tylko nazwę i zdjęcie twojego profilu GitHub. Do 3 własnych wspólnych tablic, do 20 osób i 200 kart na tablicy. *Usuń konto* (naciśnij dwa razy) sprawia, że strona zapomina twoje konto i ustawienia.

## Konto, znajomi i czaty

Logowanie jest opcjonalne — bez niego wszystko inne działa jak dotąd.

- **Zaloguj się przez GitHub** (w *Społeczność*): strona logowania GitHuba otwiera się w twojej zwykłej przeglądarce; potwierdź tam, a potem kliknij *Sign in* na stronie Arcade — jej kod powinien być taki sam jak w panelu. Jeśli przez przeglądarkę nie wychodzi, wybierz *Zaloguj się kodem*: Arcade pokazuje kod, który wpisujesz na stronie GitHuba. Arcade poznaje tylko nazwę i zdjęcie twojego profilu GitHub — bez e-maila, bez dostępu do repozytoriów.
- **Synchronizacja.** Język, klawisze, powiadomienia, rozmiar panelu, co robić z grą, gdy agent da znać, ustawienia przeglądarki w Desktop, twoje tematy, kanały Twitcha, ulubione, zwinięte i ukryte sekcje i rekord we Flappy Arcade stają się takie same na wszystkich twoich komputerach. Własne gry, przeglądarka i tryb grafiki pozostają osobne dla każdego komputera.
- **@nick.** Weź swoją nazwę z GitHuba jednym kliknięciem albo wymyśl własną: od 4 do 32 znaków — litery łacińskie, cyfry i `_`. Możesz ją zmieniać do 5 razy dziennie.
- **Znajomi.** Dodaj znajomą osobę po dokładnym @nicku: zaproszenie zostaje przyjęte po drugiej stronie i pojawiacie się nawzajem na swoich listach. Podczas wpisywania nie ma podpowiedzi, więc nikt nie przejrzy, kto korzysta z Arcade. Odrzucanie i usuwanie odbywa się po cichu.
- **Online i zaproszenia do gry.** Dopóki menu Arcade jest otwarte, znajomi widzą cię *online*, a ty ich; żeby się nie pokazywać, wyłącz *Pokazuj znajomym, że jestem online* na ekranie *Znajomi*. *Zaproś* obok znajomej osoby proponuje gry sieciowe: gra planszowa otwiera własny pokój dla dwojga, gra z rodziny Doom — swoje lobby. Gra od razu otwiera się u ciebie; znajoma osoba dostaje powiadomienie i *Przyjmij* na górze menu, a zaproszenie jest ważne przez 10 minut. Zapraszać można tam, gdzie gry sieciowe otwierają się w przeglądarce — wbudowanej w Desktop albo w oknie przeglądarki.
- **Czaty.** We dwoje ze znajomą osobą, grupy znajomych albo grupa ze wszystkimi znajomymi jednym kliknięciem. Pisz bezpośrednio w panelu Arcade albo otwórz stronę czatów w serwisie. Własne wiadomości możesz edytować lub usuwać z menu ⋮ obok nich; w serwisie to samo menu otwiera też prawy przycisk myszy. Wiadomości są przechowywane na stronie Arcade i nie są szyfrowane — nie wpisuj w nich haseł ani kluczy.
- **Awatary i powiadomienia o wiadomościach.** Wybierz jeden z 24 gotowych awatarów w *Koncie* — czaty tylko go pokazują; bez awatara widać pierwszą literę twojego @nicka. Obrazek grupy wybiera osoba, która nią zarządza, spośród tych samych 24. Twojego obrazka z GitHuba inni nigdy nie widzą. Gdy znajoma osoba do ciebie pisze, w lewym dolnym rogu nad wszystkimi oknami pojawia się karta (Windows) albo powiadomienie systemowe (macOS, Linux); kliknięcie karty otwiera ten czat.
- **Wyloguj się** zatrzymuje synchronizację na tym komputerze; **Usuń konto** (naciśnij dwa razy) sprawia, że strona zapomina twoje konto i ustawienia.

## Katalog

| Karta | Co zawiera |
|---|---|
| **NES (Dendy)** | 28 gier homebrew — platformówki, łamigłówki, strzelanki, wyścigi: Thwaite, Nova the Squirrel, Super Uwol, Lala the Magical i inne |
| **Sega** | 11 gier na Mega Drive: Miniplanets, Tank Battle, Battle 4Tris, Pong i inne |
| **Master System** | 4 gry: Balloon Master, SkyHaul, Food Fighter, Escape from Monster Dimension |
| **PlayStation** | Hello Pong |
| **Gry → Gry zręcznościowe** | Flappy Arcade — własna gra Arcade na jeden przycisk: działa bezpośrednio w panelu i w oknie Arcade; trasa dnia jest dla wszystkich ta sama, a twój rekord się zapisuje |
| **Gry → Strzelanki** | Freedoom Phase 1 i 2 (wolne zamienniki Dooma), deathmatch FreeDM, Blasphemer (wolny zamiennik Heretica), deathmatch BlasphDM, OpenArena — strzelanka arenowa na silniku Quake III przeciwko botom (GPL-2.0) |
| **Gry → Wyścigi** | HexGL — futurystyczne wyścigi antygrawitacyjne |
| **Gry → Strategie** | OpenTTD — potentat transportowy (GPL-2.0); Micropolis — otwarty kod klasycznej gry o budowie miasta z 1989 roku, twoje miasto zapisuje się w przeglądarce (micropolisJS, GPL-3.0 z dodatkowymi warunkami i Micropolis Public Name License); Warzone 2100 — strategia czasu rzeczywistego z kampanią i potyczką z komputerem, własne jednostki projektujesz sam, zapisy zostają w przeglądarce (GPL-2.0-or-later) |
| **Gry → Przygodówki** | Cztery darmowe klasyczne przygodówki z lat 90. w ScummVM (GPL-3.0-or-later): Beneath a Steel Sky, Flight of the Amazon Queen, Lure of the Temptress i Nippon Safes, Inc. — dane gier freeware, które wolno rozpowszechniać za zgodą; zapis w dowolnej chwili klawiszem F5 |
| **Gry → Gry planszowe** | Szachy — z ludźmi lub komputerem (Stockfish, poziomy 1–10), online z zegarem; go na planszach 9×9, 13×13 i 19×19; warcaby rosyjskie, reversi; *Poddaj się* wszędzie |
| **Książki** | Klasyka z domeny publicznej w 30 językach — język wybierasz według uznania (na początku to język interfejsu). Sekcje są te same w każdym języku: Popularne, Proza, Poezja, Dramaty, Przygodowe, Kryminały i inne; szukasz po tytule lub autorze. Lista przychodzi na żądanie z Project Gutenberg i Wikiźródeł — Arcade nie przechowuje własnych książek; otwarta książka zostaje w *Moje książki* twojej przeglądarki. Zakładka ustawia się sama: otwórz książkę ponownie, a wrócisz do miejsca, w którym była przerwa. Twoje własne pliki EPUB, FB2 i TXT też otwierają się w oknie Arcade |
| **Audiobooki** | Nagrania LibriVox w tych samych językach i sekcjach, z wyszukiwaniem: słuchaj online prosto z archive.org albo pobierz książkę do przeglądarki, aby słuchać offline. Odtwarzacz w oknie Arcade pamięta rozdział, miejsce i tempo; twoje pliki MP3, M4A, M4B, OGG i Opus też się tam otwierają i zostają w twojej przeglądarce |
| **Artykuły** | Świeże artykuły ze 106 wybranych anglojęzycznych blogów i serwisów — Simon Willison, InfoQ, The Cloudflare Blog, Ars Technica, Krebs on Security i inne |
| **Podcasty** | Świeże odcinki 65 anglojęzycznych podcastów — Software Engineering Daily, Security Now, Talk Python To Me, Darknet Diaries i inne; każdy odcinek pamięta miejsce przerwania |
| **YouTube** | Świeże filmy ze 153 wybranych kanałów w 24 dziedzinach, od AI, weba i DevOps po naukę, kosmos i retro-komputery |
| **Twitch** | *Moje kanały* — dowolny kanał Twitcha po nazwie lub linku, najpierw te nadające na żywo; *Teraz na żywo* i *Cały katalog* — 26 wybranych kanałów anglojęzycznych, bez kanałów 18+; rejestracja niepotrzebna |

Karta każdej gry prowadzi do jej licencji i kodu źródłowego.

**Tematy.** Artykuły, Podcasty i YouTube zaczynają się od tematów: Haiku proponuje trzy związane z tym, nad czym pracuje agent, plus *Nowości i prezentacje*. W *Własny temat* możesz wpisać, co chcesz obejrzeć, przeczytać lub posłuchać, w dowolnym języku; pięć ostatnich tematów zostaje jako kafelki w *Moje tematy*.

## Gra online

- **Konsole.** Gry dla dwóch osób na NES, Sega, Master System i PlayStation mają przycisk **Online**: utwórz pokój lub dołącz do cudzego. Sterowanie jest synchronizowane klatka po klatce przez serwer Arcade.
- **Doom.** **FreeDM** i **BlasphDM** to poczekalnie deathmatchu z 5-minutowymi rundami dla maksymalnie czterech graczy; **Freedoom** i **Blasphemer** oferują kooperację przez **Online**. Nowe osoby czekają na następną rundę — silnik nie pozwala dołączyć do trwającego meczu.
- **Gry planszowe.** *Znajdź przeciwnika*, *Zaproś znajomego* linkiem albo *Z komputerem*. Partia zapisuje się na serwerze: wykonaj ruch, wróć do agenta, otwórz link później — plansza będzie taka, jaką zostawiono. Po zalogowaniu z @nickiem przeciwnik widzi go obok twojego koloru.
- **Kto czeka.** Raz na minutę Arcade sprawdza, czy ktoś czeka na partnera do gry, i pokazuje to w Claude Code — na przykład *„zagrasz? Czekają online: FreeDM (1)”* — z przyciskiem **Dołącz** w menu.

## Własne gry

- **`/arcade-add <plik>`** dodaje ROM na NES, Mega Drive lub Master System (do 4 MB). Wtyczka trzyma kopię w `~/.claude/arcade` i nigdzie jej nie wysyła.
- **Płyty PlayStation i WAD-y Dooma** (na przykład własny `doom.wad`) — w oknie Arcade: **Otwórz własny plik**. Zostają tylko w tej przeglądarce.

Dodawaj tylko pliki, do których masz prawa.

## Ustawienia

Otwórz **Ustawienia** w sekcji *Więcej* menu `/arcade`:

- **Działy menu głównego** — pokaż lub ukryj dowolną sekcję oprócz *Więcej*; ukrytej sekcji w ogóle nie ma w menu, dopóki jej tu nie przywrócisz. Ten sam wybór Arcade proponuje przy pierwszym otwarciu.
- **Język** — jeden z 13 (także bezpośrednio w menu: 🌐).
- **Otwieranie gier** — tutaj w panelu, w oknie przeglądarki lub w konkretnej przeglądarce; w Claude Desktop — we wbudowanej przeglądarce Claude lub w oknie przeglądarki.
- **Grafika** (terminal) — piksele w terminalach, które wyświetlają obrazy (kitty, Ghostty, Rio), wszędzie indziej bloki tekstu.
- **Rozmiar panelu** — zwykły lub na całą szerokość.
- **Gdy agent skończy** — baner i dalsza gra, pauza z banerem albo od razu powrót do agenta.
- **Gdy agent poprosi o zgodę** — te same trzy opcje.
- **Gdy otwiera się przeglądarka** (Claude Desktop) — zamykanie menu Arcade, żeby przeglądarka miała całą wysokość, albo pozostawienie menu nad nią.
- **Agent skończył, gdy oglądasz** (Claude Desktop) — zamknięcie karty, którą Arcade otworzył dla filmu, transmisji, TikToka, artykułu lub odcinka, żeby czat z Claude znów był przed tobą, albo tylko powiadomienie.
- **Powiadomienia podczas gry w oknie.**
- **Powiadomienia o wiadomościach** — karta w lewym dolnym rogu, gdy znajoma osoba pisze na czacie (w macOS i Linuksie — powiadomienie systemowe).
- **Sesja czeka na zgodę lub odpowiedź** i **W sesji Claude skończył odpowiadać** — komunikat w panelu Arcade o innych sesjach na tym komputerze i powiadomienie systemowe o każdej z nich (zobacz [Agenci](#agenci)); pierwszy jest domyślnie włączony, drugi wyłączony.
- **Powiadomienie systemowe o sesjach** — samo to powiadomienie, widoczne nawet przy zminimalizowanym Claude Code; domyślnie włączone.
- **Dźwięk powiadomień o sesjach** — „czeka na ciebie” i „skończył” brzmią inaczej; domyślnie włączony.
- **Głośność i dźwięki** — jak głośno grają te dźwięki, od 10 do 100%, i jaki dźwięk gra przy „czeka na ciebie” i przy „skończył odpowiadać”: standardowy, jeden z pięciu zrobionych dla Arcade, dźwięk systemu albo plik `.wav` lub `.mp3` do 5 MB wrzucony do `~/.claude/arcade/sounds` (w macOS także `.aiff` i `.m4a`); *Otwórz folder* otwiera ten folder. *Odsłuchaj* pozwala usłyszeć wybór. Dźwięk gra najwyżej 10 sekund; gdy pliku już nie ma albo się nie odtwarza, gra standardowy. *Powtarzaj „czeka na ciebie”* (domyślnie wyłączone) gra dźwięk ponownie co 5, 10, 30 albo 60 sekund, dopóki sesja czeka, najwyżej 10 razy, i cichnie, gdy odpowiesz albo ukryjesz sesję; w Windows przywraca też kartę, jeśli zniknęła sama, a zamknięcie karty zatrzymuje powtórkę. *Dźwięk powiadomień o sesjach* nadal wyłącza je wszystkie.
- **Limit Claude przy 80 i 90%** — komunikat w panelu Arcade, gdy okno limitu dojdzie do 80% i do 90% (zobacz [Limity](#limity)); domyślnie włączony. Ten sam przełącznik obejmuje komunikat o tym, że w obecnym tempie okno skończy się za mniej niż 20 minut.
- **Powiadomienia na telefon** — gdy sesja Claude Code czeka na twoją odpowiedź dłużej niż 2 minuty, strona Arcade wysyła powiadomienie na twój telefon: *Sesja „api” czeka na ciebie*. Tak samo, gdy kolejka na tablicy się zakończyła lub zatrzymała, a nie ma cię przez 2 minuty: *Kolejka na tablicy „Sprint” się zakończyła, karty: 2* albo *Kolejka na tablicy „Sprint” się zatrzymała: limit Claude do 14:30*; jeśli kolejkę zatrzymano ręcznie, nic nie przychodzi. Powiadomienie zawiera tylko nazwę sesji lub tablicy, liczbę zrobionych kart albo powód zatrzymania kolejki, bez treści pytania, tytułów kart i kodu, przychodzi najwyżej raz na 5 minut i 30 razy dziennie, a wysyła je tylko jedna sesja na komputerze. *Połącz telefon* pokazuje jednorazowy kod: otwórz w przeglądarce telefonu podstronę `/push` strony Arcade i wpisz go tam, bez logowania na telefonie. Android Chrome działa od razu; na iPhonie najpierw dodaj tę podstronę do ekranu początkowego i tam wpisz kod (iOS 16.4 lub nowszy). Dotknięcie powiadomienia otwiera tę podstronę; z telefonu nie da się odpowiedzieć. Potrzebne jest logowanie przez GitHub na komputerze; domyślnie wyłączone. *Wysyłaj z tego komputera* włącza je lub wyłącza dla jednego komputera, *Wyłącz na wszystkich telefonach* zapomina wszystkie telefony, a podstrona `/push` wyłącza je na tym telefonie.
- **Test klawiszy i zmiana przypisań** (terminal).
- **Warunki i prywatność** — Warunki korzystania i Polityka prywatności strony, w twojej zwykłej przeglądarce.

## Co wtyczka robi na twoim komputerze

Arcade działa wewnątrz Claude Code z takim dostępem, jaki Claude Code daje wtyczkom. Cały jego kod jest w tym repozytorium, a `claude plugin validate ./mod` wymienia każde zdarzenie, pod które się podpina, i każde wywołanie, które robi. W skrócie:

- **Narzędzia agenta.** Arcade widzi, kiedy narzędzie się zaczyna i kończy oraz kiedy agent prosi o zgodę — tak wie, kiedy pokazać baner. Żeby zauważyć prośbę o zgodę, pyta Claude Code o decyzję w sprawie wywołania agenta: takie sprawdzenie niczego nie uruchamia i nie otwiera żadnego okna. Arcade nigdy nie zmienia ani nie blokuje wywołań narzędzi agenta i sam żadnego nie zatwierdza. Jego własne narzędzia — `mcp__arcade__notes` (zmienia tylko notatnik i niczego nie usuwa) oraz `mcp__arcade__calendar` (zmienia tylko kalendarz) — i otwarcie gry we wbudowanej przeglądarce Desktop przechodzą zwykłe sprawdzenie uprawnień Claude Code jak każde inne wywołanie, więc Claude Code może zapytać ciebie, zanim Claude z nich skorzysta. Twoje reguły zezwalania i odmowy działają bez zmian. Jeśli Claude ma korzystać z notatnika i kalendarza bez pytania, dodaj `mcp__arcade__notes` i `mcp__arcade__calendar` do `permissions.allow` w `~/.claude/settings.json`; Arcade nigdy sam nie zapisuje tego ustawienia.
- **Przerwanie agenta.** Tylko w Claude Desktop, gdy otwierasz coś we wbudowanej przeglądarce, kiedy agent pracuje: Desktop nie pozwala wtyczce samej otworzyć przeglądarki. Arcade czeka, aż skończy się bieżące narzędzie (po 10 sekundach je przerywa, ale czeka, dopóki na ekranie jest pytanie o zgodę), przerywa agenta i prosi Claude, żeby otworzył stronę i wrócił do pracy. Żeby tego uniknąć, wybierz okno przeglądarki w *Ustawienia → Otwieranie gier*.
- **Twoja rozmowa.** Do tematów Haiku w twojej własnej sesji dostaje końcówkę rozmowy, kilka tysięcy znaków; to wlicza się do twojego użycia Claude. Strona Arcade nigdy nie widzi rozmowy. Arcade pisze w polu wpisywania Claude lub je wysyła tylko na twoją prośbę — na przykład *Wyślij do Claude* w notatniku, następną kartę z kolejki uruchomionej przez ciebie przyciskiem *Kolejka dla Claude* albo zadanie wydarzenia z *Wyślij do Claude* o jego porze — albo żeby otworzyć stronę, jak opisano wyżej. Gdy sesja kończy odpowiadać, początek odpowiedzi Claude, do ok. 160 znaków, trafia do małego pliku sesji w `~/.claude/arcade/agents` dla *Agentów* i *Dzisiaj*, tylko na tym komputerze; żaden model nie jest do tego wywoływany.
- **Limity.** Po każdej odpowiedzi Claude i co pół minuty Arcade pyta Claude Code o jego własny pomiar limitów, kontekstu i kosztu — to, co pokazuje linia statusu. To nic nie kosztuje i nie wlicza się do twojego użycia Claude.
- **Programy.** Twoja przeglądarka dla okna Arcade (w Windows z osobnym profilem w `%LOCALAPPDATA%\claude-arcade`); twoja zwykła przeglądarka dla linku — TikTok poza Desktop, logowanie przez GitHub, strona aplikacji podlinkowana z notatnika, *Wesprzyj projekt*, *Warunki i prywatność* (PowerShell `Start-Process` w Windows, `open` w macOS, `xdg-open` w Linuksie, tylko dla adresów internetowych na https); powiadomienia, w tym przypomnienia kalendarza, powiadomienia o sesjach i karta nowej wiadomości na czacie — PowerShell w Windows, `osascript` w macOS, `notify-send` w Linuksie; schowek systemowy dla *Kopiuj* w Desktop — PowerShell `Set-Clipboard` w Windows, `pbcopy` w macOS, `wl-copy`, `xclip` lub `xsel` w Linuksie, z tekstem na standardowym wejściu; sprawdzenie, jakie przeglądarki są zainstalowane (Windows) albo jaki to system (`uname`). Do tego `git` tylko do odczytu (`rev-parse`, `status` i `diff --numstat`) w folderze każdej sesji, przy jej starcie i po każdej odpowiedzi Claude, dla *Agentów*. Dla *Przeglądu* karty także `git` tylko do odczytu (`rev-parse`, `status`, `diff` i `log`) w folderze sesji, gdy karta trafia do Claude i gdy dochodzi do ostatniej kolumny. Także polecenie z pola *Sprawdzenie między kartami* tablicy, jeśli jest, w folderze sesji, gdy karta z kolejki dojdzie do ostatniej kolumny. Do dźwięków powiadomień o sesjach i *Odsłuchaj* w *Głośność i dźwięki*: PowerShell w Windows, `afplay` w macOS, `paplay` w Linuksie (przerywany przez `timeout` po 10 sekundach), z plikiem dźwięku jako argumentem lub w zmiennej środowiskowej; do *Otwórz folder*: `explorer.exe` w Windows, `open` w macOS, `xdg-open` w Linuksie.
- **Pliki.** Zapisuje tylko w `~/.claude/arcade`: ROM-y, które dodajesz przez `/arcade-add`, jako `roms/<sha256>.b64`; mały znacznik każdej sesji dla *Agentów* i *Limitów*, `agents/s<N>.json`, oraz odpowiedzi wysłane z *Agentów*, `agents/a<N>.json`; odroczenie *Nie teraz* wiersza „zagrasz?”, `ask-later.json`, oraz to, które uruchomienie Claude Code jest bieżące, `ask-later-run.json`. Dla *Przeglądu* karty zapisuje też szczegóły — nazwy plików, diffy i tematy commitów — w `review/r<N>.json`, dla ostatnich 40 kart. Żaden z nich nie jest plikiem budowania, startowym, ustawień ani instrukcji i nic ich nie uruchamia. Czyta tylko plik wskazany w `/arcade-add`, te pliki i własne. Dla *Przeglądu* karty czyta też pliki w folderze sesji, które były już zmienione, gdy karta trafiła do Claude (do 256 KB każdy), żeby liczyły się tylko późniejsze zmiany. Ustawienia, notatnik, kalendarz i ulubione są w magazynie wtyczek Claude Code. Czyta też pliki dźwięków wrzucone do `~/.claude/arcade/sounds`, a w Windows listę dźwięków z `C:\Windows\Media`; jeśli `~/.claude/arcade/sounds` jeszcze nie ma, *Otwórz folder* tworzy go z plikiem `README.txt` w środku — notką, jakie pliki tam wrzucać.
- **Zmienne środowiskowe.** Czyta `HOME` lub `USERPROFILE`, `LANG`, `LC_ALL`, `LC_MESSAGES`, `LOCALAPPDATA`, `OS` i `WINDIR`; żadnej nie zmienia.
- **Sieć.** Sama wtyczka łączy się tylko ze stroną Arcade (`agent-arcade.fefaodessa.workers.dev`), z feedami RSS kanałów YouTube oraz blogów i podcastów, które pokazuje — listę tych blogów i podcastów dostarcza strona Arcade, a jej kopia jest we wtyczce. Obrazki w panelu Desktop, na przykład awatary Twitcha, ładują się prosto z tych serwisów. Gry, książki i filmy ładuje strona otwarta w przeglądarce.

## Prywatność

Szczegóły są w [Polityce prywatności](https://agent-arcade.fefaodessa.workers.dev/privacy) i [Warunkach korzystania](https://agent-arcade.fefaodessa.workers.dev/terms) strony; we wtyczce znajdziesz je w *Ustawienia → Warunki i prywatność*. W skrócie:

- Bez reklam, bez analityki, bez śledzenia. Gry, które przyszły z kodem analitycznym, zostały z niego oczyszczone (zobacz `NOTICE` każdej gry).
- Twoje ROM-y, WAD-y, książki i pliki audio nigdy nie opuszczają twojego komputera ani przeglądarki.
- Listy książek i audiobooków oraz książki z Project Gutenberg idą przez stronę Arcade, która pobiera je z Project Gutenberg, Wikiźródeł i archive.org i trzyma tylko w pamięci podręcznej Cloudflare — listy przez sześć godzin, książkę przez tydzień. Strony Wikiźródeł i nagrania LibriVox okno pobiera prosto z tych serwisów.
- Gra online idzie przez serwer Arcade na Cloudflare: wiadomości są przekazywane między graczami w pokoju i nie są przechowywane — z wyjątkiem ruchów w grach planszowych, które zostają, żeby można było wrócić; partia nieruszana przez miesiąc jest usuwana.
- Tematy proponuje Haiku w twojej własnej sesji Claude Code; strona Arcade nigdy nie widzi twojej rozmowy — tylko krótkie angielskie zapytanie wyszukiwania, gdy używasz *Własny temat*. Adres artykułu stoi po `#`, więc nigdy nie trafia na serwer Arcade.
- Wyszukiwanie w *Własny temat* idzie przez YouTube API Services, a filmy odtwarza odtwarzacz samego YouTube, więc obowiązują też [Warunki korzystania z YouTube](https://www.youtube.com/t/terms) i [Polityka prywatności Google](https://policies.google.com/privacy). Do sześciu filmów wybiera Haiku w twojej własnej sesji — na podstawie tytułów i krótkich opisów; strona Arcade trzyma wyniki wyszukiwania we wspólnej pamięci podręcznej przez dobę.
- Po zalogowaniu strona przechowuje twoje zsynchronizowane ustawienia, ulubione, @nick, znajomych, czaty i wspólne tablice, a zaproszenia do gry — przez 10 minut. Kto jest online, trzyma tylko w pamięci, przez półtorej minuty. Klucz sesji jest wysyłany tylko do strony Arcade.
- Powiadomienia na telefon, jeśli je włączysz, zawierają tylko nazwę czekającej sesji albo tablicy, na której kolejka się zakończyła lub zatrzymała, z liczbą kart albo powodem z krótkiej stałej listy (limit, błąd, nieudane sprawdzenie, karta nie w ostatniej kolumnie, tablicę usunięto) — nigdy treści pytania, tytułów kart, kodu ani nazw plików. Strona Arcade wysyła je zaszyfrowane przez usługę push przeglądarki w twoim telefonie (Google, Apple, Mozilla lub Microsoft), która widzi godzinę, ale nie treść. Dla każdego telefonu (najwyżej 5) strona przechowuje subskrypcję push utworzoną przez jego przeglądarkę i czas połączenia, a na potrzeby limitów — dzisiejszą liczbę powiadomień i godzinę ostatniego, dopóki ich nie wyłączysz.
- Notatnik i kalendarz zostają na twoim komputerze. Wspólne tablice są przechowywane na stronie Arcade i nie są szyfrowane — tak jak czaty. Strony notatnika trafiają do Notion lub innej aplikacji tylko wtedy, gdy o to poprosisz, przez twoje własne konektory Claude; zgłoszenia i komentarze w trackerach też — Arcade nigdy nie łączy się bezpośrednio z GitHubem, Linearem, Jirą ani innymi trackerami.
- Strona oznaczona jako notatki projektu trafia tylko do promptu nowych sesji Claude Code w jej folderze — do Claude, jak wszystko, co tam piszesz. Który folder ma którą stronę i kopia, którą dostała każda sesja, są przechowywane w magazynie wtyczek Claude Code na tym komputerze; nie są synchronizowane i nigdy nie trafiają na stronę Arcade. Tytuł strony trafia też do pliku sesji dla *Agentów*.
- *Agenci* widzą twoje inne sesje dzięki małym plikom w `~/.claude/arcade/agents` — folder, stan i karta każdej sesji, tekst pytania lub prośby o zgodę, na które czeka, z poleceniem, a także jej kontekst, koszt i okna limitów. Odpowiedzi z *Agentów* leżą obok. Zostają one na tym komputerze i nigdy nie trafiają na stronę Arcade; na wspólnej tablicy znajomi widzą tylko „w toku u @nick”, jak dotąd. W folderze z git plik sesji zawiera też jej gałąź i nazwy zmienionych plików z liczbą linii — czyta je git w folderze tej samej sesji i nigdzie ich nie wysyła; Arcade niczego nie commituje, nie cofa i nie chowa do stasha. W tych samych plikach jest początek ostatniej odpowiedzi Claude w każdej sesji, wzięty tak, jak jest, bez modelu; on też zostaje na tym komputerze.
- *Przegląd* karty — nazwy zmienionych plików, liczby wierszy, diffy i tematy commitów — zostaje na tym komputerze: liczby w magazynie wtyczek Claude Code, diffy w `~/.claude/arcade/review` dla ostatnich 40 kart. Nic z tego nie trafia na stronę Arcade; na wspólnej tablicy inni widzą tylko ✓ lub ↩ i twój komentarz.
- Zgłoszenie błędu zawiera twój tekst, wersję Arcade, miejsce, w którym jest otwarty, język interfejsu i system operacyjny — nic więcej; bez logowania idzie bez podpisu, a strona nie przechowuje żadnego adresu.
- Niektóre gry łączą się z internetem tylko na twoje życzenie — na przykład opcjonalna ankieta OpenTTD i jego przycisk *Online Content*.

## Platformy i status

Arcade jest w wersji **beta**: funkcje są na miejscu, a praca trwa nad szczegółami — zobacz [dziennik zmian](CHANGELOG.md).

- Sprawdzony w praktyce na Windows, macOS i Linux.
- Działa w terminalu, w VS Code i w Claude Desktop.

## Licencje

- **Gry:** każda gra ma własną wolną licencję (MIT, GPL, BSD, Apache, Creative Commons i inne) — tekst licencji i kod źródłowy leżą obok gry, a link do nich jest na jej karcie.
- **Książki i audiobooki:** domena publiczna; Arcade ich nie przechowuje — książki przychodzą z Project Gutenberg i Wikiźródeł, nagrania z LibriVox (archive.org), w chwili, gdy je otwierasz.
- **Emulatory i silniki:** JSNES (Apache-2.0), EmulatorJS (GPL-3.0) z rdzeniami, PrBoom (GPL-2.0), doom-wasm od Cloudflare i Chocolate Doom/Heretic (GPL-2.0), OpenTTD (GPL-2.0), micropolisJS (GPL-3.0 z dodatkowymi warunkami), ScummVM (GPL-3.0-or-later), Stockfish (GPL-3.0) — przeciwnik w szachach. Rdzeń Genesis Plus GX używany dla Sega i Master System jest przeznaczony tylko do użytku niekomercyjnego.
- **W samej wtyczce:** emulator JSNES 2.1.0 (Apache-2.0) i trzy amatorskie gry na NES do grania offline — *Thwaite* i *Concentration Room* autorstwa Damiana Yerricka (GPL-3.0-or-later) oraz *robotfindskitten* autorstwa Damiana Yerricka na podstawie gry Leonarda Richardsona (zlib). Gry są zapisane jako dane w `mod/hooks/roms/`, a ich kod źródłowy (`.tar.gz`) i teksty licencji — w `mod/third_party/`.
- **Własny kod Arcade** (wtyczka i strona) — **GNU AGPL-3.0** ([LICENSE](LICENSE)), © 2026 Max Arbakov. Możesz go swobodnie używać, badać i zmieniać. Jeśli rozpowszechniasz zmienioną wersję — albo uruchamiasz ją jako usługę online dla innych osób — musisz opublikować cały swój kod źródłowy na tej samej licencji i zachować informacje o prawach autorskich. Komponenty zewnętrzne zachowują własne licencje. Logo Arcade, będące też ikoną wtyczki, nie jest objęte tą licencją: można go używać wyłącznie do odwoływania się do projektu Arcade.

## Wesprzyj projekt

Arcade jest darmowy. Jeśli umila ci czekanie, możesz postawić projektowi kawę — całkowicie dobrowolnie: **[ko-fi.com/agentarcade](https://ko-fi.com/agentarcade)**. Ten sam link jest na dole menu `/arcade` (*☕ Wesprzyj projekt*) i w oknie Arcade. Nic w Arcade od tego nie zależy i nigdy nie przerywa to gry.

## Opinie

Coś nie działa? Najszybciej zgłosisz błąd bezpośrednio w Arcade: **Więcej → 🐞 Zgłoś błąd**. Opisz, co się zepsuło, a zgłoszenie trafi prosto do autora Arcade razem z wersją, środowiskiem, językiem i systemem operacyjnym.

Możesz też otworzyć [issue](https://github.com/ArbakovMaxim/agent-arcade/issues) — z błędami i z pomysłami. Podaj system operacyjny, środowisko Claude Code (terminal, VS Code lub Desktop) i grę.

Pull requesty są mile widziane. Wysyłając taki, zgadzasz się, że twój wkład będzie objęty licencją AGPL-3.0 i że autor może też oferować Arcade na innych warunkach (na przykład na licencji komercyjnej).

## Autor

Arcade tworzy Max Arbakov — [studio webowe Luar](https://www.luar.it.com/en): strony internetowe, aplikacje mobilne i systemy CRM.

## Dla programistów

```
mod/     wtyczka Claude Code (hooki, interfejs panelu, testy)
site/    strona na Cloudflare Workers: katalog, okno Arcade, pokoje sieciowe, konta, znajomi, czaty, zgłoszenia błędów
tools/   narzędzia do budowania: tłumaczenia, heretic-wasm
.github/ GitHub Actions, które budują doom-wasm, heretic-wasm, OpenTTD i ScummVM dla przeglądarki
```

- Uruchomienie wtyczki z repozytorium: `claude --plugin-dir ./mod`
- Testy wtyczki: `claude plugin validate ./mod`, potem `claude plugin test` w `mod/`
- Testy strony: `npm test` w `site/`; build: `node build.mjs`; wdrożenie odbywa się automatycznie z `main` przez Cloudflare Workers Builds.
- Prace toczą się w `main` i tam też kieruj pull requesty. Domyślna gałąź `plugin` to kopia `main` bez `site/`, którą GitHub Action aktualizuje przy każdym pushu: marketplace wtyczek pobiera ją zamiast całego repozytorium.
- Tłumaczenia: `node tools/i18n/collect.mjs`, potem `node tools/i18n/check.mjs` — zobacz [tools/i18n/README.md](tools/i18n/README.md).

Szczegółowa dokumentacja (po rosyjsku): [mod/docs/README.ru.md](mod/docs/README.ru.md) — wtyczka, [site/README.md](https://github.com/ArbakovMaxim/agent-arcade/tree/main/site/README.md) — strona, dodawanie gier i gra sieciowa.
