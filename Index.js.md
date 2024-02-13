```js
const doodKnop = document.querySelector('#dood-knop');
const doodVideo = document.querySelector('#dood-video');
```
Selecteer de li waar de img en video in zit en selecteer de video zelf.

```js
let isPlaying1 = false;
doodVideo.classList.add("none")
```
Aan de let wordt false toegevoegd om later te gebruiken voor de functie. Aan de video wordt er een display none aan toegevoegd met css. 

```js
function playVideo1() {
    if (!isPlaying1) {
        doodVideo.classList.remove("none")
        doodVideo.play();
        isPlaying1 = true;
    }
}
```
Met de functie wordt laten zien: Als isplaying1 niet true is dus false, voer dan deze code uit: Verwijder de class none en speel de video af en isplaying1 verandert naar waarde true.

```js
function pauseVideo1() {
    if (isPlaying1) {
        doodVideo.classList.add("none")
        doodVideo.pause();
        isPlaying1 = false;
    }
}
```
Met deze functie zet je de video op pauze. Het is hetzelfde als de vorige functie, maar dan tegenovergestelde. 

```js
doodKnop.addEventListener('mouseenter', playVideo1);
doodKnop.addEventListener('mouseleave', pauseVideo1);
```
Voer de play functie uit als je er over hovert en voer de 2e functie uit als je weg gaat van de video