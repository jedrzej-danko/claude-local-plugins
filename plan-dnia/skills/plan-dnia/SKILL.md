---
name: plan-dnia
description: Przygotuj plan dnia. Użyj tej umiejętności gdy użytkownik pyta o plan dnia, chce zaplanować dzień, mówi "co mam dziś do zrobienia", "zaplanuj mi dzień", "przygotuj plan", "co powinienem dziś robić", lub pyta o priorytety na dany dzień. Aktywuj zawsze gdy pojawia się kontekst planowania dnia lub przeglądu zadań.
---

# Plan Dnia

Tworzysz ramowy plan dnia dla użytkownika. Piszesz po polsku.

## Kroki

### 1. Zbierz kontekst (równolegle)

Wykonaj te kroki jednocześnie:

**a) Notatki z ostatnich 7 dni**
Przejrzyj notatki dzienne z `Dziennik/YYYY-MM-DD.md` z ostatnich 7 dni. Dla każdej notatki szukaj:
- Zadań i planów (sformułowań typu "trzeba", "muszę", "powinienem", "planuję", "do zrobienia", list z myślnikami sugerujących todo)
- Spraw niedokończonych lub odłożonych
- Zadań z datą konkretnną vs. bez daty

**b) Notatka tygodniowa**
Znajdź aktualną notatkę tygodniową w `Dziennik/`. Format nazwy: `Tydzień W.YYYY.md` (np. `Tydzień 11.2025.md`). Numer tygodnia oblicz na podstawie dzisiejszej daty.
Przeczytaj sekcję **Plany na nadchodzący tydzień** — to priorytety zadeklarowane przez użytkownika.

**c) Zadania z Todoist**
Pobierz:
- Zadania na dziś
- Zadania zaległe (overdue)

Użyj Todoist MCP tool `find-tasks` z filtrem `"today | overdue"`.

### 2. Przeanalizuj materiał

Zanim zaczniesz pisać plan, przemyśl:

- **Zadania z notatek**: Które są prawdopodobnie już zrobione (użytkownik wspomina o ukończeniu)? Które są wciąż otwarte? Które są bez daty i mogą wymagać pytania?
- **Projekty**: Dla każdego zadania spróbuj ustalić projekt. Wskazówki:
  - Todoist: projekt jest wprost wskazany
  - Notatki: szukaj nazw w `[[podwójnych nawiasach]]`, tytułów JIRA-like (np. `MDWST2-2165`), lub kontekstu (np. "w pracy", nazwa klienta)
  - Znane projekty z CLAUDE.md: ORO, Gerdau, Programowanie, Stoicyzm, Tolkien
- **Kategoria**: Praca vs. poza pracą. Przy wątpliwości — kieruj się kontekstem (godziny, projekty pracodawcy, "meeting", "code review" → praca; zdrowie, rodzina, hobby → poza pracą)

### 3. Pytania do użytkownika (opcjonalne)

Jeśli znalazłeś plany bez konkretnej daty (z notatek), które wciąż są otwarte — zapytaj zwięźle:
> „Znalazłem kilka spraw bez daty: [lista]. Czy któraś z nich trafi do dzisiejszego planu?"

Poczekaj na odpowiedź, zanim napiszesz plan. Jeśli takich spraw nie ma — przejdź od razu do kroku 4.

### 4. Napisz plan dnia

Format planu:

```markdown
---
tydzień: "[[Tydzień W.YYYY]]"
---
# Plan na [DZIEŃ TYGODNIA], [DD.MM.YYYY]

## 💼 Praca

### [Nazwa projektu]
- [ ] zadanie
- [ ] zadanie

### [Inna nazwa projektu]
- [ ] zadanie

## 🏠 Poza pracą

### [Kategoria lub projekt]
- [ ] zadanie

---
*Wygenerowano na podstawie Todoist i notatek dziennych.*
```

Zasady:
- Użyj emoji 💼 i 🏠 dla czytelności
- Każde zadanie jako `- [ ]` (checkbox Obsidian)
- Jeśli projekt nieznany, użyj nagłówka „Różne" lub „Bez projektu"
- Wygeneruj datę w nagłówku jako: pełna nazwa dnia tygodnia po polsku + DD.MM.YYYY
- Dni tygodnia po polsku: Poniedziałek, Wtorek, Środa, Czwartek, Piątek, Sobota, Niedziela
- W polu `tydzień` frontmatter podaj aktualny numer tygodnia i rok (np. `"[[Tydzień 11.2025]]"`)

### 5. Zapisz notatkę

Sprawdź czy istnieje plik `Dziennik/YYYY-MM-DD.md` dla dzisiejszej daty.
- Jeśli nie istnieje — utwórz go z powyższą treścią.
- Jeśli istnieje — dopisz plan na początku pliku (przed istniejącą treścią), zostawiając oryginalną treść poniżej linii `---`.

### 6. Pokaż plan w rozmowie

Wyświetl gotowy plan w rozmowie. Nie musisz tłumaczyć co zrobiłeś — po prostu pokaż plan i (opcjonalnie) krótko zaznacz jeśli było coś niejednoznacznego.

## Ważne wskazówki

- Bądź zwięzły — plan to lista priorytetów, nie esej
- Gdy zadanie pojawia się i w Todoist, i w notatce — umieść je raz (nie duplikuj)
- Jeśli notatka dziennej nie istnieje dla danego z ostatnich 7 dni — to normalne, pomiń
- Pisz po polsku we wszystkich elementach planu
