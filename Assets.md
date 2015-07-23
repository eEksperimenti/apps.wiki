# value-picker.js
## Uporaba

V glavno datoteko (index.html) po vrsticah
```html
  <script src="../assets/bootstrap-3.0.0/js/jquery.js"></script>
  <script src="../assets/bootstrap-3.0.0/js/bootstrap.min.js"></script>
  <script src="../assets/flot/jquery.flot.min.js"></script>
```
dodamo
```html
  <script src="../assets/flot/jquery.flot.crosshair.js"></script>
  <script src="../assets/value-picker.js"></script>
```
## Funkcionalnosti
Graf je opremljen z rdečo navpično črto (flot crosshair plugin). Vrednosti za izrisane krivulje se izpisujejo nad x osjo:
![](https://cloud.githubusercontent.com/assets/12310432/8864350/3365120a-31a1-11e5-9b97-75a69cf94885.png)
V zgornjem primeru vidimo, da je izpisal tudi CH3 vrednost, ker je na grafu našel 3 krivulje (poleg kanala 1 in kanala2 še zeleno za nastavitev proženja). S spremenljivko vp.tracks lahko izpis omejimo na prvih n krivulj (v spodnjem primeru na prvi 2):
```javascript
//...
  <script src="../assets/flot/jquery.flot.crosshair.js"></script>
  <script src="../assets/value-picker.js"></script>
  <script src="../assets/translator.js"></script>
  <script type="text/javascript">
  vp.tracks=2; // določena mora biti v začetku javascript bloka, pred inicializacijo flot grafa (plot=$.plot ...)
  // Settings which can be modified
  var app_id = 'scope+gen_translation';  
  var root_url = '';
  
```
![](https://cloud.githubusercontent.com/assets/12310432/8864464/7d92f22e-31a2-11e5-811a-df69738387e0.png)