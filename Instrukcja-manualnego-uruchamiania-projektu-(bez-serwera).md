### Przygotowanie
Aby manualnie testować działanie projektu należy samodzielnie wykonać akcje przygotowujące program do działania. Przykładowe zasady do gry ```Cell Puzzle``` (która 'nie do końca' działa) znajdują się w pliku ```CellPuzzle.pl```.

Na samym początku trzeba utworzyć plik ```config/parameters.json```. Dobrym pomysłem jest skopiowanie zawartości ```config/parameters.json.dist```, zawierającego domyślne wartości.

### Uruchamianie projektu

1) Należy zaimportować moduły:
```
?- [game], [db], [rules], [state], [botLoader].
```

2) Załadować zasady i bota:
```
?- rules:loadRulesFile('../CellPuzzle.pl').
?- botLoader:load('bot', 'random').
```

3) Ustawić stan początkowy:
```
?- state:setInitial.
```

4) Ustawić swoją rolę:
```
?- findRoles([R]), db:add(game_role(R)).
```

5) Teraz można korzystać z funkcji oferowanych przez moduł ```game``` i ```db```, badać stan gry, dostępne akcje, etc.

6) Aby zasymulować ruch bota:
```
?- bot:play(P).
```
```P``` zwróci znaleziony ruch .

7) Aby uaktualnić stan gry:
```
?- state:saveState(State).
```
```State``` jest <strong>listą</strong> faktów! Np.:
```
?- game:findCurrentState(CurrentState), game:findRoles(Roles), bot:play(P), game:findNext(Roles, [P], CurrentState, NextState), state:saveState(NextState).
```

8) Uaktualnianie stanu a także akcja wybrana przez bota logowane są do plików, znajdujących się w folderze ```log```. Można programowo 'wyczyścić' plik poprzez:
```
?- [logger].
?- logger:clear('<kanał>').
```
```<kanał>``` odpowiada nazwie pliku z logiem, bez rozszerzenia. Np.
```states``` dla pliku ```states.pl```.