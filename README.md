# UN COLOR

Juego arcade de supervivencia en blanco y negro con estilo cómic. Todo el juego está en un único archivo (`index.html`): el código, los sonidos (generados con WebAudio) y los gráficos (sprite incrustado). No necesita servidor ni compilación.

## Cómo se juega
- **Móvil:** con el lado izquierdo de la pantalla te mueves y con el lado derecho atacas apuntando.
- **Teclado:** WASD o flechas para moverte, ESPACIO para atacar, P para pausar y M para quitar el sonido.
- No toques el borde de tinta: las manos te atrapan.
- Cada 30 s una ruleta te da un arma nueva, y los combos altos te devuelven corazones.
- Al morir puedes pedir una **segunda oportunidad** a cambio de ver un anuncio (una vez por partida).

## Publicarlo en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `un-color`).
2. Sube los archivos de este ZIP a la raíz del repositorio: `index.html`, `README.md` y `.nojekyll`.
3. Entra en **Settings → Pages**. En *Source* elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`, y guarda.
4. En uno o dos minutos el juego estará en `https://TU-USUARIO.github.io/un-color/`.

## Anuncio de la segunda oportunidad
Busca en `index.html` el bloque `const ADS={...}`. Si no configuras nada, se muestra un **anuncio simulado**.

### Opción A: tu propio vídeo
1. Sube tu vídeo al repositorio, por ejemplo en `ads/anuncio.mp4`.
2. Pon su ruta en la configuración:
```js
const ADS={
  videoUrl:'ads/anuncio.mp4',
  ...
};
```
El vídeo se reproduce a pantalla completa. Al terminar aparece la ✕ y el jugador revive. Si el vídeo no carga, se usa el anuncio simulado.

### Opción B: una red de anuncios real (recompensados)
El juego llama a `window.showRewardedAd()` si existe. Esa función debe devolver una *Promise* que se resuelva con `true` si el jugador vio el anuncio entero y con `false` si no. Puedes definirla en un `<script>` antes o después del juego.

Ejemplo con **Google AdSense H5 Games Ads** (requiere tener cuenta aprobada; sustituye `ca-pub-XXXX` por tu ID):
```html
<script async data-ad-client="ca-pub-XXXX" data-adbreak-test="on"
  src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<script>
  window.adsbygoogle = window.adsbygoogle || [];
  window.adBreak = window.adConfig = function(o){ adsbygoogle.push(o); };
  adConfig({preloadAdBreaks: 'on'});
  window.showRewardedAd = () => new Promise(resolve => {
    let ok = false, ready = false;
    adBreak({
      type: 'reward', name: 'segunda_oportunidad',
      beforeReward: (showAdFn) => { ready = true; showAdFn(); },
      adViewed:    () => { ok = true; },
      adDismissed: () => { ok = false; },
      adBreakDone: () => resolve(ready && ok)
    });
  });
</script>
```
Quita `data-adbreak-test="on"` cuando todo funcione. Si el juego va dentro de una app (WebView con AdMob, por ejemplo), haz que `showRewardedAd` llame al puente nativo y resuelva con el resultado.

### Otros ajustes
- `ADS.enabled=false` quita la segunda oportunidad.
- `ADS.simSeconds` cambia la duración del anuncio simulado y `ADS.offerSeconds` el tiempo que tiene el jugador para decidir.
- `const DIF={rate:...}` controla la dificultad: un `rate` más alto hace que suba más rápido.

## Créditos
Hecho con HTML5 Canvas y WebAudio, sin librerías. La fuente *Bangers* se carga desde Google Fonts.
