# Zapis siatek do JSON
Specyfikacja zapisu siatki do JSON opiera się na tablicach wielowymiarowych. Wartość 1 odpowiada aktywnemu punktowi na siatce, a wartość 0 nieaktywnemu. Przykładowy JSON siatki wygląda następująco:
```
{"board":[[1,1,1],[1,0,0],[1,1,1]]}
```
Który odpowiada przykładowej siatce 3x3:

![board example](https://raw.githubusercontent.com/IO-Bezpiecznik/assets/main/board_example.png)
# Zapis kodów do JSON
Specyfikacja zapisu kodów do JSON opiera się na tablicach asocjacyjnych. Key-e tablicy asocjacyjnej wskazują w jakiej kolejności są zaznaczana węzły na siatce. Węzły są numerowane od 0 w kierunku poziomym. Węzły wykluczone z siatki też podlegają numeracji.
Przykładowy JSON kodu wygląda następująco:
```
{"pattern":{"1":0,"2":3,"3":6,"4":7,"5":8}}
```
Który odpowiada przykładowemu kodu:

![pattern example](https://raw.githubusercontent.com/IO-Bezpiecznik/assets/main/pattern_example.png)