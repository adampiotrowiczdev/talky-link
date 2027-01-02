# Zasady dla agentów

## Odpowiedzi
- Zwięźle i na temat, po polsku. Najpierw wynik, bez wstępów, powtórzeń i podsumowań oczywistości.
- Domyślnie do 5 zdań lub krótka lista. Dłużej tylko na prośbę albo gdy pominięcie byłoby mylące (błędy, ryzyko, niewykonane kroki).
- Nie wklejaj całych plików ani długich logów, podawaj tylko istotny fragment.

## Oszczędzanie tokenów
- `app.js`, `room/app.js`, `party/container.js` i ich kopie w `test/` to zminifikowane bundle z liniami do ok. 47 tys. znaków. Nie czytaj ich w całości.
- Zwykły `grep` i `git diff`/`git show` zwracają w nich całe linie. Używaj:
  - szukanie: `grep -oE '.{0,80}WZORZEC.{0,80}' app.js | head`
  - zmiany: najpierw `git diff --stat`, potem `git diff --word-diff=porcelain --word-diff-regex='[A-Za-z0-9_$]+|[^[:space:]]' -- PLIK | grep -E '^[+-]' | cut -c1-300 | head -50`
- `test/` to wersja testowa strony. Wspólne pliki (style, ikony, `film-worker.js`) są identyczne, czytaj jedną kopię.
- Nie otwieraj plików PNG, jeśli zadanie ich nie dotyczy.
- Nie uruchamiaj subagentów bez prośby.
