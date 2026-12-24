# FM26 Transfer Lab

**AI clubs that really bid for your players in Football Manager 26.**
**Kluby AI, które naprawdę składają oferty za Twoich piłkarzy w Football Manager 26.**

[English](#english) · [Polski](#polski) · [⬇ Download / Pobierz](../../releases/latest)

> **Public beta / publiczna beta: 0.9.93.** Back up your save first. / Najpierw zrób kopię zapisu gry.
https://www.patreon.com/cw/Pawelkubinski
---

## English

### What it does

In FM26 a player in great form often gets no offers at all. This mod changes how AI clubs decide, so they make real offers through the game's own transfer system. You negotiate and accept them in FM as usual.

- Cheap players in great form can get big bids.
- Clubs can spread the fee over instalments when they cannot pay it all at once.
- You choose how generous the market is, from "off" to "unleashed".
- Tags in the panel and lists in FM stay in sync, both ways.

It affects offers for **your** players. If you tag a player For sale, the mod can also make him more willing to leave (see the modes below).

### What you need

- Football Manager 26 on Windows from **Steam, version 26.3.2**. Epic, Game Pass and Mac have not been tested.
- **BepInEx 6 (Unity IL2CPP, win-x64)**. The mod is built and tested with build **6.0.0-be.755**.

BepInEx is a separate project by other authors and is **not included** here. Get it from the [official BepInEx builds](https://builds.bepinex.dev/projects/bepinex_be): find build 755 and download `BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.755…zip`.

### Install

1. Close the game and back up your save.
2. **BepInEx, if you do not have it yet:** extract its zip into the game folder, so that `winhttp.dll` sits next to `fm.exe`. Start the game once and wait. The first start can take a few minutes. Then close the game.
   To find the game folder in Steam: right-click FM26 → Manage → Browse local files.
3. Download the mod zip from [Releases](../../releases/latest) and extract it into the same folder. You should get:
   ```
   Football Manager 26\BepInEx\plugins\FM26.TransferLab\   (three DLL files)
   ```
4. Start the game, load your career and press **F6**. Click **PL** at the top of the panel to switch to English.
5. **The mod starts switched off.** Pick a level in the MARKET tab and press Continue for at least one day.

### Update

Close the game, back up your save and extract the new zip over the old files. Your settings and tags stay. Do not delete `BepInEx\config`.

### How to use it

| Level | What to expect |
|---|---|
| 0 Off | The game behaves as without the mod |
| 1 Realistic | Fewer offers, lower fees. A good start |
| 2 Generous | More clubs, more money |
| 3 Unleashed | The highest fees |
| "Game fees" preset | Many offers, for the money the game itself would pay |
| Custom | Five sliders: clubs, decisions, fees, instalments, wages |

**Regular players** (poor form, 0–39 points) have their own switch: Off, Mild, Active, Hyper.

The same switch decides how easily **any player tagged For sale** agrees to a club once you accept its offer:

| Mode | For sale player |
|---|---|
| Off, Mild | Decides for himself, as in the normal game |
| Active | Can break off talks once, then agrees to the next club |
| Hyper | Agrees straight away |

Too low a wage or league rules can still stop a move, and some players may get no offers at all.

**Tags** in the SQUAD tab:

| Tag | Effect |
|---|---|
| For sale | Puts the player on the transfer list in FM. **The game may accept an offer without asking you** |
| For loan | Puts him on the loan list. The mod does not help with purchases then |
| Untouchable | The mod does not help clubs buy him |

**Tips**
- Answer all waiting offers. A player usually leaves only when no other offer for him is waiting.
- In the OFFERS tab, offers from clubs the player wants to join are at the top. If he refuses a club, more money will not change that. Tag him For sale and use Active or Hyper if you want him gone.
- Do not go on holiday while you wait for offers: the game may answer them for you.
- If the agent asks for a payoff to complete the deal, refusing it can end the transfer. That is a normal FM mechanic.

### Known limits

- After a game update the mod may stop working until it is updated. It is meant to switch itself off and say so in the panel.
- Most testing was done on a few saves, in the summer window and on level 3. The winter window was checked only briefly, and several seasons in a row have not been checked.

### Problems and uninstalling

- **F6 does nothing:** check that the three DLL files are in the folder shown above and that BepInEx is installed.
- **Reporting a bug:** open an [issue](../../issues) and attach `BepInEx\LogOutput.log` and the file from the panel's "Report" button. Look inside first, they can contain your Windows account name.
- **Uninstall:** remove the tags in the panel if you do not want players to stay listed, close the game and delete `BepInEx\plugins\FM26.TransferLab`.

The mod sends nothing over the internet. It writes its logs only to `FM26_TransferLab_Logs` in the game folder (about 300 MB).

---

## Polski

### Co robi ten mod

W FM26 piłkarz w świetnej formie często nie dostaje żadnych ofert. Mod zmienia sposób, w jaki decydują kluby prowadzone przez komputer, więc składają prawdziwe oferty w systemie transferowym gry. Negocjujesz je i przyjmujesz w FM tak jak zawsze.

- Tani piłkarze w świetnej formie mogą dostać wysokie oferty.
- Klub może rozłożyć cenę na raty, gdy nie stać go na całość od razu.
- Sam wybierasz, jak hojny jest rynek: od wyłączonego po „bez hamulców”.
- Oznaczenia w panelu i listy w FM zgadzają się ze sobą w obie strony.

Mod dotyczy ofert za **Twoich** piłkarzy. Gdy oznaczysz kogoś SPRZEDAJ, mod może też sprawić, że chętniej odejdzie (patrz tryby niżej).

### Czego potrzebujesz

- Football Manager 26 na Windows ze **Steam, wersja 26.3.2**. Epic, Game Pass i Mac nie były sprawdzane.
- **BepInEx 6 (Unity IL2CPP, win-x64)**. Mod powstał i był sprawdzany na wersji **6.0.0-be.755**.

BepInEx to osobny projekt innych autorów i **nie ma go w tej paczce**. Pobierz go z [oficjalnej strony BepInEx](https://builds.bepinex.dev/projects/bepinex_be): znajdź wersję 755 i plik `BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.755…zip`.

### Instalacja

1. Zamknij grę i zrób kopię zapisu.
2. **BepInEx, jeśli jeszcze go nie masz:** rozpakuj jego zip do folderu gry, tak żeby `winhttp.dll` leżał obok `fm.exe`. Uruchom grę raz i poczekaj, bo pierwszy start może potrwać kilka minut. Potem zamknij grę.
   Folder gry w Steam: prawy klik na FM26 → Zarządzaj → Przeglądaj pliki lokalne.
3. Pobierz zip moda z [Releases](../../releases/latest) i rozpakuj go do tego samego folderu. Ma wyjść:
   ```
   Football Manager 26\BepInEx\plugins\FM26.TransferLab\   (trzy pliki DLL)
   ```
4. Uruchom grę, wczytaj karierę i naciśnij **F6**.
5. **Mod startuje wyłączony.** Wybierz poziom w zakładce RYNEK i kliknij „Kontynuuj” choć jeden dzień.

### Aktualizacja

Zamknij grę, zrób kopię zapisu i rozpakuj nowy zip na stare pliki. Ustawienia i oznaczenia zostają. Nie usuwaj `BepInEx\config`.

### Obsługa

| Poziom | Czego się spodziewać |
|---|---|
| 0 Wyłączony | Gra działa jak bez moda |
| 1 Realistyczny | Mniej ofert, niższe kwoty. Dobry na początek |
| 2 Hojny | Więcej chętnych i pieniędzy |
| 3 Bez hamulców | Najwyższe kwoty |
| Profil „Ceny gry” | Dużo ofert za takie pieniądze, jakie dałaby sama gra |
| Własny | Pięć suwaków: kluby, decyzje, ceny, raty, pensje |

**Zwykli piłkarze** (słaba forma, 0–39 punktów) mają osobny przełącznik: Wyłączona, Łagodna, Aktywna, Hyper.

Ten sam przełącznik decyduje, jak łatwo **każdy piłkarz oznaczony SPRZEDAJ** zgodzi się na klub, którego ofertę przyjmiesz:

| Tryb | Piłkarz z oznaczeniem SPRZEDAJ |
|---|---|
| Wyłączona, Łagodna | Decyduje sam, jak w zwykłej grze |
| Aktywna | Może raz zerwać rozmowy, a na następny klub się godzi |
| Hyper | Godzi się od razu |

Za niska pensja albo zasady ligi dalej mogą zatrzymać transfer, a część piłkarzy może nie dostać żadnej oferty.

**Oznaczenia** w zakładce KADRA:

| Oznaczenie | Skutek |
|---|---|
| SPRZEDAJ | Wystawia piłkarza na listę transferową w FM. **Gra może przyjąć ofertę bez pytania** |
| WYPOŻYCZ | Wystawia na listę wypożyczeń. Mod nie pomaga wtedy w kupnie |
| NIETYKALNY | Mod nie pomaga klubom go kupić |

**Wskazówki**
- Odpowiadaj na wszystkie czekające oferty. Piłkarz zwykle odchodzi dopiero wtedy, gdy nie czeka już żadna inna.
- W zakładce OFERTY na górze są kluby, do których piłkarz chce iść. Gdy klubowi odmawia, większa kwota tego nie zmieni. Jeśli chcesz się go pozbyć, oznacz go SPRZEDAJ i ustaw tryb Aktywna albo Hyper.
- Nie jedź na urlop, gdy czekasz na oferty: gra może odpowiedzieć na nie za Ciebie.
- Gdy agent prosi o odprawę, żeby dopiąć transfer, odmowa może go zerwać. To zwykła mechanika FM.

### Znane ograniczenia

- Po aktualizacji gry mod może przestać działać, dopóki sam nie zostanie zaktualizowany. Powinien się wtedy wyłączyć i napisać o tym w panelu.
- Większość testów była na kilku zapisach, w letnim oknie i na poziomie 3. Zimowe okno sprawdziliśmy tylko krótko, a kilku sezonów z rzędu wcale.

### Problemy i odinstalowanie

- **F6 nic nie robi:** sprawdź, czy trzy pliki DLL są w folderze podanym wyżej i czy masz BepInEx.
- **Zgłaszanie błędu:** otwórz [issue](../../issues) i dołącz `BepInEx\LogOutput.log` oraz plik z przycisku „Raport”. Zajrzyj do nich najpierw, mogą zawierać nazwę Twojego konta Windows.
- **Odinstalowanie:** zdejmij oznaczenia w panelu, jeśli piłkarze nie mają zostać na listach, zamknij grę i usuń `BepInEx\plugins\FM26.TransferLab`.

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
