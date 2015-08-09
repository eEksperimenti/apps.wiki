# Uporaba

V glavo (po definicijah za jquery.flot) vključiš `axes-manager.js`
```html
<script src="../assets/axes-manager.js"></script>
```
Potem pa npr. če želiš v "Signalni generator in osciloskop" dodati zavihek "Nastavitve" v harmoniko:
```html
<div class="panel panel-default">
          <div class="panel-heading">
            <h4 class="panel-title">
              <a data-toggle="collapse" href="#settings">
                Nastavitve
              </a>
            </h4>
          </div>
          <div  id="settings"  class="panel-collapse collapse in"> 
            <div class="container" id="nastavitve">
			</div>
          </div>
        </div>
```
Ključna stvar je `div` z id-jem `nastavitve` - v tega namreč axes-manager izriše HTML kontrole:
```html
<div class="container" id="nastavitve"></div>
```
#Parametri
Nastavljamo lahko dva parametra: `am.div_id` in `am.yaxis2`, na primer:
```javascript
  <script src="../assets/axes-manager.js"></script>
  <script type="text/javascript">
     am.div_id='nastavitve'; //id razdelka za izris kontrol
     am.yaxis2=true; //omogoči/onemogoči delovanje druge y osi
//...
```
