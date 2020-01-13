### W tym zadaniu dodamy do naszej strony mapę podkładową z podpiętego już arcgis api for js

Musimy zaimportować odpowiednie moduły:
* esri/Map - odpowiada za wyświetlenie odpowiedniej mapy bazowej
* esri/views/MapView - odpowiada za osadzenie jej w odpowiednim miejscu i z konkretnymi parametrami

```javascript
require (["tutaj pobieramy Moduł z arcgis api for js"],
   function(tutaj wiążemy Moduł z funkcją)
   {
      //tutaj wywołanie funkcji//
});
```

```javascript
require (["esri/Map", "esri/views/MapView"],
   function(Map, MapView)
   {
      //tutaj wywołanie funkcji//
   })
```        

Teraz pozostaje nam wywołanie funkcji
1. przypisujemy do zmiennej mapę bazową którą chcemy użyć
```javascript
let map1 = new Map({basemap:"topo"}); //słowo klucz new + nazwa modułu
```
2. Osadzamy zmienną z mapą
```javascript
let mapContainer = new MapView({
   container: "mapview",  // miejsce gdzie chcemy osadzić mapę (bierzemy klasę z pliku html //
   map: map1  //czyli nasza zmienna z mapą bazową zdefiniowana wcześniej //
}); 
```

## Zadanie do zrobienia 1
Ustawić mapę na odpowiednie przybliżenie oraz położenie - podpowiedź dodać zoom i center do parametrów mapContainer

## Zadanie do zrobienia 2
Dodać do swojej strony przycisk/przyciski (np nad mapą albo po lewej stronie) - za pomocą których będzie można zmieniać mapę podkładową

### Podpowiedzi
* wszystkie mapy bazowe
```
"streets", "satellite", "hybrid", "terrain", "topo", "gray", "dark-gray", "oceans", "national-geographic", "osm", "dark-gray-vector", "gray-vector", "streets-vector", "topo-vector", "streets-night-vector", "streets-relief-vector", "streets-navigation-vector"
```
* w pliku html przycisk lub przyciski - może to być jeden który na zmianę zmienia lub dwa - jeden za widok jednej mapy podkładowej drugi za drugi widok.
* w pliku js jego wywołanie i obsługa (wewnątrz require - przed zamykającymi "})"
* należy wyłapać moment kliknięcia na przycisk zmieniający a następnie zmienić map1
* pamiętajcie że zmiana musi być na coś - czyli dobrze jak stworzycie map2 - podobnie jak map1 ale z inną mapą bazową