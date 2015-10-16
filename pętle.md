### Zajęcia 3

#### Wstęp
* kartkóweczka
* wątpliwości i pytania słowem nie do opisania

#### struktury (EEG)
* uruchamianie eeglaba
* nawigowanie po folderach z poziomu matlaba
* import danych eeg
  pop_loadset()
* poznajemy struktury

#### ERP
* jak zrobić ERPa
  - z wykorzystaniem interfejsu i `eegh`
  - za pomocą `mean()`
* robimy funkcję, która plotuje ładnie erpa z danych

#### automatyzacja - pętle

* teraz chcielibyśmy z automatu zrobić to samo dla wszystkich osób badanych:
  - wczytać dane
  - policzyć erpa
  - wyświetlić

* pętla nas wybawi! (hymn samobójców)

najprostszy przykład:
```matlab
i = 5;
i
i = 6;
i
```

Jak to zautomatyzować?
```matlab
for i = 1:10
	i
end
```

Dlaczego pętla (loop)?
Powtarzamy te same instrukcje zmieniając jeden parametr - instrukcje są więc zapętlone.

Możemy wykorzystać `i` w pętli również nieco sprytniej!
Zauważmy co się dzieje tutaj:

```matlab
A = [5, 10, 15];
length(A)
```

Wykorzystamy to tak:
```matlab
for i = 1:length(A)
	A(i)
end
```

Gdybyśmy tylko mieli liste plików moglibyśmy zrobić to, co chcemy pętlą!
```matlab
% stwórzmy najpierw hipotetyczną listę plików
lista(1).name = 'plik1.set';
lista(2).name = 'plik2.set';
lista(3).name = 'plik3.set';

% zauważmy że length działa także dla struktur:
length(lista)

% teraz możemy to zrobić tak
for s = 1:length(lista)
	lista(s).name
end
```

Zobaczmy co daje nam funkcja `dir`
