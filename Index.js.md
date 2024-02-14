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
Voer de play functie uit als je er over hovert en voer de 2e functie uit als je weg gaat van de video.

Deze code is voor 1 afbeelding, dus deze code is gekopieerd voor de andere afbeelding. Ik heb het geprobeerd om het te verbeteren met deze code:

```js
// Bron: https://stackoverflow.com/questions/27368778/how-to-toggle-audio-play-pause-with-one-button-or-link
// ZIe prompts: https://chemical-bunny-323.notion.site/Chat-GPT-Documentatie-d93ea570990b4754bec559e9bfcc2217#43ee86475be84d82a962b7f3d8734418
const doodKnop = document.querySelector('#dood-knop');
const doodVideo = document.querySelector('#dood-video');
const kipKnop = document.querySelector('#kip-knop');
const kipVideo = document.querySelector('#kip-video');

let isDoodPlaying = false;
let isKipPlaying = false;

doodVideo.classList.add("none");
kipVideo.classList.add("none");

function toggleVideo(videoElement, isPlaying) {
    if (isPlaying) {
        videoElement.classList.add("none");
        videoElement.pause();
    } else {
        videoElement.classList.remove("none");
        videoElement.play();
    }
}

function handleDoodKnopHover() {
    isDoodPlaying = !isDoodPlaying;
    toggleVideo(doodVideo, isDoodPlaying);
}

function handleKipKnopHover() {
    isKipPlaying = !isKipPlaying;
    toggleVideo(kipVideo, isKipPlaying);
}

doodKnop.addEventListener('mouseenter', handleDoodKnopHover);
kipKnop.addEventListener('mouseenter', handleKipKnopHover);
```

Maar het hapert dus ik heb het gehouden zoals ik het eerst had.