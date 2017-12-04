## TODO

1. przejrzenie przykładowych grafów ze zbioru _SteinLib_, wybrać kilka do testów i weryfikacji algorytmów (przetwarzane grafy narzucają typ reprezentacji i używanych algorytmów!)
2. wybrać reprezentację grafów: lista sąsiedztwa, macierz incydencji, coś innego? Sprawdzić co oferuje _GraphStream_.
3. wybrać algorytm MST: **Kruskal czy Prim?**
4. zakodzenie wczytywania plików typu **STP** (format używany przez bibliotekę _Steinlib_)
5. zakodzenie reprezentacji grafu (wykorzystanie interfejsów/klas/implementacji _GraphStream_?)
6. zakodzenie wizualizacji wczytanych grafów?
7. zapis prostych przykładów grafów do formatu STP **[ZROBIONE (prawie)]**, przetestowanie wizualizacji
8. ustalić strukturę danych wyrzucanych przez algorytmy MST i Dijkstry, etc.
9. zakodzenie algorytmu na **MST (Kruskal/Prim)**
10. zakodzenie algorytmu **Dijkstry**
11. zakodzenie algorytmu **Hakimi**
12. zakodzenie algorytmu **KMB**
13. testowanie i weryfikacja algorytmów na własnych, prostych przykładach
14. badanie szybkości działania i weryfikacja generowanych wyników dla steinlibowych grafów

## Pytania, problemy, wątpliwości:

* używamy wielowątkowości (tam, gdzie oczywiście się da; _GraphStream_ jakoś to wspiera chyba)?
* używamy gotowej implementacji reprezentacji grafów z _GraphStream_ czy implementujemy własną, wykorzystując interfejsy / klasy abstrakcyjne z _GraphStream_?
* ile i jakie grafy ze steinliba bierzmy do testów/badań/weryfikacji algorytmów?

# Kmina projektowa, etc.

## Elementy/moduły do wyodrębnienia:

- wczytywanie/zapis plików z grafami
- reprezentacja i wizualizacja grafów
- algorytm MST
- algorytm Dijkstry
- przetwarzanie wstępne grafu (?)
- algorytm Hakimi:
    - wykorzystuje moduł algorytmu MST
    - potrzebuje modułu, który daje podgraf indukowany danego grafu o podanym zbiorze wierzchołków
    - potrzebuje modułu, który generuje listę wszystkich podzbiorów danego zbioru wierzchołków
- algorytm aproksymacyjny KMB:
    - wykorzystuje moduł algorytmu Dijkstry
    - wykorzystuje moduł algorytmu MST

[[https://github.com/dawid-woj/steiner-tree/blob/master/projekt/zarys-architektury.png|alt=zarys]]

## _GraphStream_

3 moduly:
- **core**: reprezentacja grafów i jego elementów, zdarzenia, etc.
- **algorithm**: interfejsy i implementacje algorytmów grafowych, etc.
- **ui**: renderowanie grafów, GraphStream viewer, etc.

- implementacja algorytmów grafowych -> interfejs `Algorithm` (dynamiczne algorytmy, oparte na zdarzeniach -> `DynamicAlgorithm`)
- algorytmiczne generowanie grafu na podstawie zadanych kryteriów -> interfejs `Generator` (+ ew. klasa `SourceBase` do generowania zdarzeń powiązanych z rozbudową grafu)
- automatyczne generatory różnych grafów (może się przyda do generacji danych testowych?): http://graphstream-project.org/doc/Generators/Overview-of-generators/
- elementy grafów:
    - strukturalne: `Element` (klasa bazowa), `Node` (wierzchołek), `Edge` (krawędź), `Graph` (graf, zbiór wierzchołków i/lub krawędzi)
    - zdarzeniowe: node addition, node removal, edge addition, edge removal, etc. (zdarzenia generują źródła - 'sources' - a odbierają ujścia - 'sinks'; gdy element generuje i odbiera eventy -> jest to 'pipe')
- implementacje grafów:
    - **`DefaultGraph` = `SingleGraph`**: podstawowa klasa grafu nieskierowanego, nie wiem czym się różni implementacja od `AdjacencyListGraph`, z którego dziedziczy
    - **`AdjacencyListGraph`**: klasa grafu oparta na liście sąsiedztwa, przeznaczona do reprezentacji dużych grafów (mniejsza zajętość pamięci, prawie dwukrotna w stosunku do `DefaultGraph`)
- obsługiwane formatu plików z grafami: DGS, DOT, GML, TLP, NET, GraphML, GEXF
- klasa reprezentująca plik: `FileSource`, `FileSourceFactory`
- interesujące nas algorytmy i ich interfejsy:
    - `Prim` <- `SpanningTree`
    - `Kruskal` <- `SpanningTree`
    - `Dijkstra` <- `SpanningTree`
    - `AbstractSpanningTree` <- `SpanningTree`
    - `SpanningTree` <- `Algorithm` (podstawowy interfejs dla algorytmów MST)