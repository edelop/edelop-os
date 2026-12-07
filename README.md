# Twój system na pracę i życie. Budowany rozmową.

To jest folder-starter, z którego zbudujesz WŁASNY system do ogarniania projektów, celów i codziennych spraw - nie klikając w żadnej aplikacji, tylko rozmawiając z AI. Twój asystent poprowadzi Cię przez onboarding krok po kroku: Ty mówisz, co masz na głowie, a system rośnie razem z Tobą. Na końcu masz własny **Edelop OS**: jeden widok na projekty, cele i codzienne sprawy - i system, który pamięta za Ciebie. Działa jak dźwignia: Ty myślisz o jednej rzeczy naraz, a system pilnuje dwudziestu.

To są zwykłe pliki tekstowe w zwykłym folderze. Nie wymagają żadnej aplikacji i zostają Twoje, nawet gdy zmienisz narzędzia albo asystenta.

## Dla kogo

Dla każdego, kto ma za dużo w głowie: projekty, klientów, sprawy domowe, cele, notatki porozrzucane po pięciu miejscach.

Nie musisz umieć programować. Serio. Jedyne, co będziesz robić, to pisać po polsku w okienku - tak jak piszesz wiadomości. Cała "techniczna" część sprowadza się do zainstalowania jednego programu i pobrania tego folderu, a instrukcja prowadzi Cię za rękę.

## Który asystent

Edelop OS supports **Claude** and **Codex** through shared rules in `AGENTS.md`. Codex reads that file directly; `CLAUDE.md` directs Claude to it and adds only Claude-specific guidance. The folder and shared rules stay the same when you change assistants.

Obie ścieżki są opisane krok po kroku w [START-TUTAJ.md](START-TUTAJ.md). Instalujesz zwykłą aplikację - bez terminala.

## Jak to działa

1. **Zainstaluj asystenta** według instrukcji w [START-TUTAJ.md](START-TUTAJ.md) - zajmie Ci to kilka minut.
2. **Pobierz kit startowy**: na [github.com/edelop/edelop-os](https://github.com/edelop/edelop-os) kliknij zielony przycisk **Code**, a potem **Download ZIP**. Rozpakuj paczkę tam, gdzie trzymasz dokumenty. (Konto na GitHubie nie jest potrzebne - repozytorium jest publiczne.)
3. **Otwórz ten folder w swoim asystencie** i napisz: **zaczynajmy**. Od tego momentu prowadzi Cię asystent.

## Czego się spodziewać

Onboarding to około 5 dni po 20-40 minut dziennie. Nie musisz robić wszystkiego na raz - asystent pamięta, gdzie skończyliście, i za każdym razem podejmuje wątek.

- **Etap 0 - Start: poznajmy się.** Krótki wywiad: czym się zajmujesz, co Cię boli, co budujemy najpierw.
- **Etap 1 - Pierwsza baza wiedzy.** Zakładasz pierwsze strony swojego systemu na realnym projekcie z Twojego życia.
- **Etap 2 - Codzienny workflow.** Uczysz się krótkich fraz, którymi dopisujesz taski, sprawdzasz status i pytasz "co mam dziś do zrobienia?".
- **Etap 3 - Obszary życia.** Do systemu wchodzą sprawy bez deadline'u (zdrowie, finanse, dom) oraz cele, kontakty, decyzje i rozkminy - to, co pasuje do Twojego życia.
- **Etap 4 - Moduły specjalne (opcjonalny).** Rozszerzenia pod Ciebie: P&L / budżet, kalendarz treści, mini-CRM, przegląd tygodnia.
- **Etap 5 - Dashboard i samodzielność.** Jeden widok na wszystko i pełna instrukcja - od tego dnia system jest Twój.
- **Etap 6 - Bonus: kokpit w przeglądarce (opcjonalny).** Twój system jako kolorowa, klikalna strona otwierana dwuklikiem - centrum dowodzenia bez instalowania czegokolwiek.

## FAQ

**Czy muszę umieć programować?**
Nie. Wszystko dzieje się przez rozmowę po polsku, w zwykłej aplikacji - tak jak w każdym innym programie. Terminal jest opisany w [START-TUTAJ.md](START-TUTAJ.md) jako droga alternatywna dla tych, którzy go lubią, i nie jest do niczego potrzebny.

**Ile to kosztuje?**
Sam ten starter jest darmowy. Płatny jest asystent, którego wybierzesz: **Claude** wymaga planu Pro, Max, Team albo Enterprise na claude.ai, **Codex** - planu Plus, Pro, Business, Enterprise albo Edu na koncie ChatGPT. Darmowe konta nie obejmują żadnego z nich.

**Czy moje dane gdzieś lecą?**
Twój system to zwykłe pliki tekstowe na Twoim dysku, w tym folderze - nikt ich nigdzie nie publikuje. (Jeśli trzymasz folder w Dokumentach na OneDrive, iCloud albo Dropbox, to synchronizuje je ta usługa, tak samo jak resztę Twoich dokumentów.) Ale pamiętaj: żeby Ci pomóc, asystent czyta te pliki, więc ich treść trafia do rozmowy - tak samo jak to, co sama/sam napiszesz. Przetwarza ją dostawca, którego wybrałaś/eś: [Anthropic](https://www.anthropic.com/legal/privacy) w przypadku Claude, [OpenAI](https://openai.com/policies/privacy-policy) w przypadku Codex. Jeśli zamierzasz trzymać w systemie wrażliwe sprawy, zajrzyj w ustawieniach swojego konta, co dostawca robi z treścią rozmów.

**Co jeśli coś zepsuję?**
Nic strasznego się nie stanie. To tylko pliki tekstowe: każdą zmianę widzisz w aplikacji, przed skasowaniem albo nadpisaniem czegoś dużego asystent pyta wprost, a podczas onboardingu zaproponuje Ci automatyczne kopie zapasowe (migawki). Jeśli wolisz zatwierdzać każdą zmianę osobiście, przełączasz aplikację w tryb ręczny - instrukcja w [START-TUTAJ.md](START-TUTAJ.md), Krok 5. W najgorszym razie poprosisz: "napraw to" - i naprawi.

---

Metoda, na której stoi ten system, to **LLM Wiki** Andreja Karpathy'ego: Ty myślisz i decydujesz, a asystent przejmuje całą "księgowość" bazy wiedzy - indeksy, linki, spójność. Oryginalny opis: [gist Karpathy'ego](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

Adres tego repozytorium (kod źródłowy): https://github.com/edelop/edelop-os
Gotową paczkę dla znajomych pobiera się stamtąd przyciskiem **Code** > **Download ZIP**.

## Licencja

- Skrypty, workflowy i kod - pliki w `.github/` oraz pliki `*.sh`, `*.py`, `*.yml` i `*.html` (np. `procedury/onboarding/szablony/kokpit.html`) - są na licencji MIT: [LICENSE](LICENSE).
- Treść w markdown (procedury, szablony, przewodniki, ten plik) jest na licencji Creative Commons Attribution 4.0 International (CC BY 4.0): [LICENSE-CONTENT](LICENSE-CONTENT).
- Jeśli plik pasuje do obu opisów (np. plik `.md` w `.github/`) albo do żadnego, obowiązuje licencja treści CC BY 4.0.

Korzystając z treści na CC BY 4.0, podaj autora (Edelop), dodaj link do licencji i zaznacz, jeśli coś zmieniłaś/eś.
