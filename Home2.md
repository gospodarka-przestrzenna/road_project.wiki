# Road project

Celem projektu jest napisanie pluginu do QGIS wspomagającego działania podejmowane podczas planowania miasta.

np:    
- zamiana osi dróg na gometrię (poligon) z określoną szerokością/grubością  (zależną od klasy)
- łączenie gróg tej samej klasy w ciąg (jedną geometrię)
- tworzenie (dodanie) trójkątów widoczności w odpowiednich drogach opowiednie do potrzeb (5m ,10m)
- wycinanie obiektów w pasie (v2.0)
- promienie skrętu dróg

Szczegółowe wytyczne będą dopracowane w trakcie etapów projektu.
Jako model rozwoju oprogramowania proponujemy model przyrostowy.

## Platforma i technologia

### GIT (Github)
- podstawowa platforma przechowywania projektów 
- strona domowa projektu
- Bugtracker projektu
- Wiki projektu

#### Koncepja (nauka) GIT
- http://leniwy.eu/news,18,Git-poradnik-poczatkujacego.html
- http://konkretny.pl/jak-korzystac-z-gita-poradnik.html
- http://rogerdudler.github.io/git-guide/index.pl.html
- (bazowa dok GITa) https://git-scm.com/book/pl/v1/Podstawy-Gita-Praca-ze-zdalnym-repozytorium

#### Aby zacząć pracę przy projekcie
- Potrzeba założenia konta na Githubie
- Generowanie klucza publicznego i prywatnego https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/#platform-linux (tylko generowanie klucza bez hasła wystarczy)
- dodanie klucza do konta https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/#platform-linu- - wysłać nazwę użytkownika abym mógł dołączyć go contributorów

#### Dokumentacja wtyczek do QGIS
- Jest średnia więc google przyjacielem (może ktoś miał podobny metaproblem) 
- pamiętajmy, że dir(object) pokazuje "co umie" objekt.
- PyQt (w którym tworzymy UI i w którym jaest napisane QGIS jaest często przywoływane (przez tę bibliotekę zachodzi wymiana) http://pyqt.sourceforge.net/Docs/PyQt4/index.html
- http://docs.qgis.org/testing/en/docs/pyqgis_developer_cookbook/index.html 
    - jako podstrony w szczegółności
    - http://docs.qgis.org/testing/en/docs/pyqgis_developer_cookbook/plugins.html
    - http://docs.qgis.org/testing/en/docs/pyqgis_developer_cookbook/vector.html
-     

#### Główne kamienie milowe
- wstepne
    - Przeczytać warstwę linii (geometria , attrybuty)
    - Dostać się do jej attrybutów (czytanie nazw attrybutów )
    - Odpowiedzialność za komentarze !!
    - Odpowiedzialność za dokumentację
    - stworzenie prostej sieci testowej (4 klasy dróg od najmniejszych) ()
    - Zrobienie ikonki (Niebanalne)
    - Opisy w pliku metadata.txt
    - Wymyślić ostateczną nazwę dla projektu

- milestone
    - przeczytać jakie warstwy są naniesione na panel warstw (tyko aktywne ?)

- milestone
    - Tworzenie prostego interfacu wybierającego warstwę (+OK)
    - Droplista uzupełniana 
    
- milestone 
    - Tworzenie warstwy (poligon) (w pamięci)
    - Tworzenie poligonu dla/z jednej lini [(a,b),(c,d)]

- milestone
    - Tworzenie poligonu z grubością
    - Tworzenie poligonu z grubością zależną od klasy

- milestone 
    - Towrzenie poligonu z odpowiedniem zagięciem (trudne zadanie ! - wektory). 
    - Rozwiązanie problemu wyprofilowania ? A może do tego inny plugin ? 

- milestone 
    - Łączenie w zależności od klasy
    - Co łączyć w zależności od klasy? Poligony ? A może linie (w locie pod spodem) i dopiero na tym budować poligony?

- milestone 
   - Trójkąty widoczności.
   
- milestone
   - Plik CSV z informacją o stanie prawnym (do późniejszej zmainy)
   

