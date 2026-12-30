# FM26 Transfer Lab

**AI clubs that really bid for your players in Football Manager 26.**
**Kluby AI, które naprawdę składają oferty za Twoich piłkarzy w Football Manager 26.**

[English](#english) · [Polski](#polski) · [⬇ Download / Pobierz](../../releases/latest)

> **Public beta / publiczna beta: 0.9.111.** Back up your save first. / Najpierw zrób kopię zapisu gry.
https://www.patreon.com/cw/Pawelkubinski
---

## English

### What it does

In FM26 a player in great form often gets no offers at all. This mod changes how AI clubs decide, so they make real offers through the game's own transfer system. You negotiate and accept them in FM as usual.

- Cheap players in great form can get big bids.
- Clubs can spread the fee over instalments when they cannot pay it all at once.
- You choose how generous the market is, from "off" to "unleashed".
- Tags in the panel and lists in FM stay in sync, both ways.

It affects offers for **your** players. If you tag a player Sell, the mod can also make him more willing to leave (see the modes below).

### What's new in 0.9.111

- **A new panel.** Everything about one player is now in one place: who is bidding, how far above or below his value, and why other clubs said no
- **Your colours:** two sliders change the background and the accent of the panel
- **The Transfer Gazette:** a newspaper front page about your transfer window, ready to share
- **Over my dead body:** pick clubs the mod will never help to buy your players
- Your transfers are remembered after you close the game

![The panel](grafiki/panel_en.png)

![The Transfer Gazette](grafiki/gazette.png)

All versions: [Releases](../../releases)

### What you need

- Football Manager 26 on Windows from **Steam, version 26.3.2**. Epic, Game Pass and Mac have not been tested.
- **BepInEx 6 (Unity IL2CPP, win-x64)**. The mod is built and tested with build **6.0.0-be.755**.

BepInEx is the small loader that lets the game run mods. It is a separate project by other authors and is **not included** here. The installer downloads it for you.

### Install

**Before you start:** close the game and back up your save.

#### The easy way: the installer

1. Download the zip from [Releases](../../releases/latest) and extract **all of it** to any folder, for example your desktop.
2. Double-click **`INSTALUJ - INSTALL.cmd`**. It finds the game, downloads BepInEx from its authors if you do not have it, and installs the mod.
3. Start the game and wait. The first start can take a few minutes and a black window with text is normal.
4. Load your career, press **F6** and pick a level in the Market tab. The mod starts switched off.

**Windows may show a warning**, because the installer is not signed with a paid certificate. Click *More info* → *Run anyway*. It is plain text: open `instalator\instalator.ps1` in Notepad first if you want to see what it does. It never touches your saves or other mods.

#### Prefer to do it by hand?

<details><summary>Manual steps</summary>

#### Step 1. Install BepInEx (only once)

Already have a `BepInEx` folder and a `winhttp.dll` file next to `fm.exe`? Skip to step 2.

1. **Download BepInEx:** [click here, the download starts straight away](https://builds.bepinex.dev/projects/bepinex_be/755/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.755%2B3fab71a.zip). This is build 755, the one the mod was tested with.
2. **Open the game folder.** In Steam, right-click Football Manager 26 → **Manage** → **Browse local files**. You are in the right place if you can see `fm.exe`.
3. **Unpack it.** Open the downloaded zip, select **everything** inside (Ctrl+A) and drag it into the game folder.
4. **Check.** Next to `fm.exe` you should now have:
   ```
   Football Manager 26\
     fm.exe
     winhttp.dll          <- new
     doorstop_config.ini  <- new
     BepInEx\             <- new folder
     dotnet\              <- new folder
   ```
5. **Start the game once and wait.** A black window with text appears. That is normal. The first start can take a few minutes, so do not close it. When you reach the main menu, quit the game.

#### Step 2. Install the mod

1. Download `FM26_TransferLab_….zip` from [Releases](../../releases/latest).
2. Unpack it the same way, into the same game folder. If Windows asks to merge or replace, say yes.
3. **Check.** You should have three DLL files here:
   ```
   Football Manager 26\BepInEx\plugins\FM26.TransferLab\
   ```

#### Step 3. Turn it on

1. Start the game, load your career and press **F6**. Click **PL** at the bottom of the panel to switch to English.
2. **The mod starts switched off.** Pick a level in the Market tab and press Continue for at least one day. Done!

#### Something went wrong?

| Problem | Fix |
|---|---|
| No black window, nothing changed | The files are one folder too deep. `winhttp.dll` must be right next to `fm.exe`, not in a subfolder |
| Black window, but F6 does nothing | Load a career first. Then check the three DLL files from step 2 |
| The first start takes very long | Give it up to 10 minutes. It needs internet the first time |
| The game froze after you clicked the black window | Click that window and press Enter |
| Wrong download | You need the file with **IL2CPP-win-x64** in its name, not Mono and not x86 |

</details>

### Update

Close the game, back up your save, extract the new zip to any folder and run **`INSTALUJ - INSTALL.cmd`**. You can also extract it over the old files by hand. Your settings and tags stay. Do not delete `BepInEx\config`.

### How to use it

| Level | What to expect |
|---|---|
| 0 Off | The game behaves as without the mod |
| 1 Realistic | Fewer offers, lower fees. A good start |
| 2 Generous | More clubs, more money |
| 3 Unleashed | The highest fees |
| "Many bids, game fees" setting | Many offers, for the money the game itself would pay |
| My profile | Five sliders: clubs, decisions, fees, instalments, wages |

**Players without a tag** who are in poor form (0–39 points) have their own switch: Off, Mild, Active, Hyper.

A separate switch, **Will a tagged player agree to leave**, decides what a player **you tagged yourself** does once you accept an offer for him:

| Setting | Tagged player |
|---|---|
| Decides himself | As in the normal game, he can refuse |
| Refuses once | He can break off talks once. After that, or once three clubs have made offers, he agrees to the next one |
| Agrees | Agrees straight away, even a star |

Until you click it, it follows the switch for players without a tag. Too low a wage or league rules can still stop a move, and some players may get no offers at all.

**Tags:** open a player in the Players tab and click one of three buttons:

| Tag | Effect |
|---|---|
| Sell | Puts the player on the transfer list in FM. **The game may accept an offer without asking you** |
| Loan out | Puts him on the loan list. The mod does not help with purchases then |
| Untouchable | The mod does not help clubs buy him |

**Tips**
- Answer all waiting offers. A player usually leaves only when no other offer for him is waiting.
- In the Offers tab, offers waiting for your reply are at the top, first from clubs the player wants to join. If he refuses a club, more money will not change that. Tag him Sell and choose Refuses once or Agrees if you want him gone.
- **The Transfer Gazette:** in the Players tab choose *Window summary*, then *Open the Transfer Gazette*. It opens in your browser. When the window closes, an edition is saved in `FM26_TransferLab_Logs\Reports`.
- **Over my dead body:** in the Offers or Refusals tab click a club, then *Over my dead body*. The mod stops helping that club, but it can still make an offer on its own. You can lift the ban in the Market tab.
- **Colours:** in the Market tab, under *Panel colours*. *Restore defaults* brings the original look back.
- Do not go on holiday while you wait for offers: the game may answer them for you.
- If the agent asks for a payoff to complete the deal, refusing it can end the transfer. That is a normal FM mechanic.

### Known limits

- After a game update the mod may stop working until it is updated. It is meant to switch itself off and say so in the panel.
- Most testing was done on a few saves and in the summer window. The winter window was checked several times, but on one save. One test ran for 14 months of game time without errors in the mod, but it says little about transfers in later seasons.

### Problems and uninstalling

- **F6 does nothing:** check that the three DLL files are in `BepInEx\plugins\FM26.TransferLab` and that BepInEx is installed.
- **Reporting a bug:** open an [issue](../../issues) and attach `BepInEx\LogOutput.log` and the file from the panel's "Save report" button. Look inside first, they can contain your Windows account name.
- **Uninstall:** remove the tags in the panel if you do not want players to stay listed, close the game and run `ODINSTALUJ - UNINSTALL.cmd`, or delete `BepInEx\plugins\FM26.TransferLab`.

The mod sends nothing over the internet. It writes its logs only to `FM26_TransferLab_Logs` in the game folder (about 300 MB).

---

## Polski

### Co robi ten mod

W FM26 piłkarz w świetnej formie często nie dostaje żadnych ofert. Mod zmienia sposób, w jaki decydują kluby prowadzone przez komputer, więc składają prawdziwe oferty w systemie transferowym gry. Negocjujesz je i przyjmujesz w FM tak jak zawsze.

- Tani piłkarze w świetnej formie mogą dostać wysokie oferty.
- Klub może rozłożyć cenę na raty, gdy nie stać go na całość od razu.
- Sam wybierasz, jak hojny jest rynek: od wyłączonego po „bez hamulców”.
- Oznaczenia w panelu i listy w FM zgadzają się ze sobą w obie strony.

Mod dotyczy ofert za **Twoich** piłkarzy. Gdy oznaczysz kogoś „Sprzedaj”, mod może też sprawić, że chętniej odejdzie (patrz tryby niżej).

### Co nowego w 0.9.111

- **Nowy panel.** Wszystko o jednym piłkarzu jest w jednym miejscu: kto daje ile, jak ma się to do jego wartości i dlaczego inni zrezygnowali
- **Twoje kolory:** dwa suwaki zmieniają tło i kolor akcentu panelu
- **Gazeta transferowa:** pierwsza strona o Twoim oknie, gotowa do pokazania znajomym
- **Po moim trupie:** wybierz kluby, którym mod nigdy nie pomoże kupić Twoich piłkarzy
- Mod pamięta transfery także po wyłączeniu gry

![Panel](grafiki/panel_pl.png)

![Gazeta transferowa](grafiki/gazeta.png)

Wszystkie wersje: [Releases](../../releases)

### Czego potrzebujesz

- Football Manager 26 na Windows ze **Steam, wersja 26.3.2**. Epic, Game Pass i Mac nie były sprawdzane.
- **BepInEx 6 (Unity IL2CPP, win-x64)**. Mod powstał i był sprawdzany na wersji **6.0.0-be.755**.

BepInEx to mały program, dzięki któremu gra może uruchamiać mody. To osobny projekt innych autorów i **nie ma go w tej paczce**. Instalator pobierze go za Ciebie.

### Instalacja

**Zanim zaczniesz:** zamknij grę i zrób kopię zapisu.

#### Najprościej: instalator

1. Pobierz zip z [Releases](../../releases/latest) i rozpakuj **całość** do dowolnego folderu, np. na pulpit.
2. Kliknij dwa razy **`INSTALUJ - INSTALL.cmd`**. Sam znajdzie grę, pobierze BepInEx od jego autorów, jeśli go nie masz, i wgra moda.
3. Uruchom grę i poczekaj. Pierwszy start może potrwać kilka minut, a czarne okno z tekstem jest normalne.
4. Wczytaj karierę, naciśnij **F6** i wybierz poziom w zakładce Rynek. Mod startuje wyłączony.

**Windows może pokazać ostrzeżenie**, bo instalator nie jest podpisany płatnym certyfikatem. Kliknij *Więcej informacji* → *Uruchom mimo to*. To zwykły tekst: możesz najpierw otworzyć `instalator\instalator.ps1` w Notatniku i zobaczyć, co robi. Nie rusza zapisów gry ani innych modów.

#### Wolisz ręcznie?

<details><summary>Instalacja krok po kroku</summary>

#### Krok 1. Zainstaluj BepInEx (tylko raz)

Masz już folder `BepInEx` i plik `winhttp.dll` obok `fm.exe`? Przejdź do kroku 2.

1. **Pobierz BepInEx:** [kliknij tutaj, pobieranie zacznie się od razu](https://builds.bepinex.dev/projects/bepinex_be/755/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.755%2B3fab71a.zip). To wersja 755, na której mod był sprawdzany.
2. **Otwórz folder gry.** W Steam kliknij prawym przyciskiem Football Manager 26 → **Zarządzaj** → **Przeglądaj pliki lokalne**. Jesteś w dobrym miejscu, jeśli widzisz `fm.exe`.
3. **Rozpakuj.** Otwórz pobrany zip, zaznacz **wszystko** w środku (Ctrl+A) i przeciągnij do folderu gry.
4. **Sprawdź.** Obok `fm.exe` powinny teraz być:
   ```
   Football Manager 26\
     fm.exe
     winhttp.dll          <- nowe
     doorstop_config.ini  <- nowe
     BepInEx\             <- nowy folder
     dotnet\              <- nowy folder
   ```
5. **Uruchom grę raz i poczekaj.** Pojawi się czarne okno z tekstem. Tak ma być. Pierwszy start może potrwać kilka minut, więc go nie zamykaj. Gdy zobaczysz menu główne, wyłącz grę.

#### Krok 2. Zainstaluj moda

1. Pobierz `FM26_TransferLab_….zip` z [Releases](../../releases/latest).
2. Rozpakuj go tak samo, do tego samego folderu gry. Gdy Windows zapyta o scalenie albo zastąpienie, zgódź się.
3. **Sprawdź.** Tutaj powinny być trzy pliki DLL:
   ```
   Football Manager 26\BepInEx\plugins\FM26.TransferLab\
   ```

#### Krok 3. Włącz moda

1. Uruchom grę, wczytaj karierę i naciśnij **F6**.
2. **Mod startuje wyłączony.** Wybierz poziom w zakładce Rynek i kliknij „Kontynuuj” choć jeden dzień. Gotowe!

#### Coś nie działa?

| Problem | Rozwiązanie |
|---|---|
| Nie ma czarnego okna i nic się nie zmieniło | Pliki są o jeden folder za głęboko. `winhttp.dll` musi leżeć tuż obok `fm.exe`, a nie w podfolderze |
| Jest czarne okno, ale F6 nic nie robi | Najpierw wczytaj karierę. Potem sprawdź trzy pliki DLL z kroku 2 |
| Pierwszy start trwa bardzo długo | Daj mu do 10 minut. Za pierwszym razem potrzebuje internetu |
| Gra zamarła po kliknięciu w czarne okno | Kliknij to okno i naciśnij Enter |
| Pobrał się zły plik | Potrzebujesz pliku z **IL2CPP-win-x64** w nazwie, a nie Mono ani x86 |

</details>

### Aktualizacja

Zamknij grę, zrób kopię zapisu, rozpakuj nowy zip do dowolnego folderu i kliknij **`INSTALUJ - INSTALL.cmd`**. Możesz też ręcznie rozpakować go na stare pliki. Ustawienia i oznaczenia zostają. Nie usuwaj `BepInEx\config`.

### Obsługa

| Poziom | Czego się spodziewać |
|---|---|
| 0 Wyłączony | Gra działa jak bez moda |
| 1 Realistyczny | Mniej ofert, niższe kwoty. Dobry na początek |
| 2 Hojny | Więcej chętnych i pieniędzy |
| 3 Bez hamulców | Najwyższe kwoty |
| Ustawienie „Dużo ofert, ceny gry” | Dużo ofert za takie pieniądze, jakie dałaby sama gra |
| Mój profil | Pięć suwaków: kluby, decyzje, ceny, raty, pensje |

**Piłkarze bez oznaczenia** w słabej formie (0–39 punktów) mają osobny przełącznik: Wyłączona, Łagodna, Aktywna, Hyper.

Osobny przełącznik **Czy oznaczony piłkarz zgodzi się odejść** decyduje, co zrobi piłkarz, **którego sam oznaczysz**, gdy przyjmiesz za niego ofertę:

| Ustawienie | Oznaczony piłkarz |
|---|---|
| Decyduje sam | Jak w zwykłej grze, może odmówić |
| Raz odmówi | Może raz zerwać rozmowy. Potem, albo gdy oferty złożyły już trzy kluby, godzi się na następny |
| Godzi się | Zgadza się od razu, także gwiazda |

Dopóki go nie klikniesz, działa tak jak przełącznik piłkarzy bez oznaczenia. Za niska pensja albo zasady ligi dalej mogą zatrzymać transfer, a część piłkarzy może nie dostać żadnej oferty.

**Oznaczenia:** otwórz piłkarza w zakładce Piłkarze i kliknij jeden z trzech przycisków:

| Oznaczenie | Skutek |
|---|---|
| Sprzedaj | Wystawia piłkarza na listę transferową w FM. **Gra może przyjąć ofertę bez pytania** |
| Wypożycz | Wystawia na listę wypożyczeń. Mod nie pomaga wtedy w kupnie |
| Nietykalny | Mod nie pomaga klubom go kupić |

**Wskazówki**
- Odpowiadaj na wszystkie czekające oferty. Piłkarz zwykle odchodzi dopiero wtedy, gdy nie czeka już żadna inna.
- W zakładce Oferty na górze są te, które czekają na Twoją odpowiedź, najpierw od klubów, do których piłkarz chce iść. Gdy klubowi odmawia, większa kwota tego nie zmieni. Jeśli chcesz się go pozbyć, oznacz go „Sprzedaj” i wybierz „Raz odmówi” albo „Godzi się”.
- **Gazeta transferowa:** w zakładce Piłkarze wybierz *Podsumowanie okna* i kliknij *Otwórz gazetę transferową*. Otworzy się w przeglądarce. Po zamknięciu okna wydanie zapisuje się w `FM26_TransferLab_Logs\Reports`.
- **Po moim trupie:** w zakładce Oferty albo Odmowy kliknij klub, a potem *Po moim trupie*. Mod przestaje mu pomagać, ale klub nadal może złożyć ofertę sam z siebie. Zakaz zdejmiesz w zakładce Rynek.
- **Kolory:** w zakładce Rynek, pod *Wygląd panelu*. *Przywróć domyślne* wraca do pierwotnego wyglądu.
- Nie jedź na urlop, gdy czekasz na oferty: gra może odpowiedzieć na nie za Ciebie.
- Gdy agent prosi o odprawę, żeby dopiąć transfer, odmowa może go zerwać. To zwykła mechanika FM.

### Znane ograniczenia

- Po aktualizacji gry mod może przestać działać, dopóki sam nie zostanie zaktualizowany. Powinien się wtedy wyłączyć i napisać o tym w panelu.
- Większość testów była na kilku zapisach i w letnim oknie. Zimowe okno sprawdziliśmy kilka razy, ale na jednym zapisie, a jeden test trwał 14 miesięcy czasu gry bez błędów moda. O transferach w kolejnych sezonach mówi jednak niewiele.

### Problemy i odinstalowanie

- **F6 nic nie robi:** sprawdź, czy trzy pliki DLL są w `BepInEx\plugins\FM26.TransferLab` i czy masz BepInEx.
- **Zgłaszanie błędu:** otwórz [issue](../../issues) i dołącz `BepInEx\LogOutput.log` oraz plik z przycisku „Zapisz raport”. Zajrzyj do nich najpierw, mogą zawierać nazwę Twojego konta Windows.
- **Odinstalowanie:** zdejmij oznaczenia w panelu, jeśli piłkarze nie mają zostać na listach, zamknij grę i kliknij `ODINSTALUJ - UNINSTALL.cmd` albo usuń `BepInEx\plugins\FM26.TransferLab`.

Mod niczego nie wysyła do internetu. Zapisuje logi tylko w folderze `FM26_TransferLab_Logs` w folderze gry (ok. 300 MB).

---

## License and credits / Licencja i podziękowania

Copyright (c) 2026 pabloski1223 znany jako Paweł Kubiński. Wszelkie prawa zastrzeżone / All rights reserved.

| | EN | PL |
|---|---|---|
| ✅ | Free to use, for yourself | Używanie za darmo, na własny użytek |
| ✅ | Showing it in videos and streams, also monetised | Pokazywanie w filmach i na streamach, także zarobkowo |
| ✅ | Sharing a link to this page | Podawanie linku do tej strony |
| ❌ | Selling it, re-uploading the files or adding them to other packs | Sprzedaż, wrzucanie plików gdzie indziej i do innych paczek |
| ❌ | Publishing modified versions or reusing the code without written permission | Publikowanie przeróbek i używanie kodu bez pisemnej zgody |

Full text / pełny tekst: [LICENSE.txt](LICENSE.txt). This is not an open-source project. / To nie jest projekt open source.

The mod runs on [BepInEx](https://github.com/BepInEx/BepInEx) (LGPL-2.1), which belongs to its authors and is not distributed here. / Mod działa na [BepInEx](https://github.com/BepInEx/BepInEx) (LGPL-2.1), który należy do swoich autorów i nie jest tu rozpowszechniany.

Unofficial fan project, not affiliated with or endorsed by SEGA or Sports Interactive. Football Manager is a trademark of its owners. No game files are included. / Nieoficjalny projekt fanowski, niezwiązany z SEGA ani Sports Interactive. Football Manager jest znakiem towarowym swoich właścicieli. Paczka nie zawiera plików gry.
