# Para-marco-cartita

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para mi niño bonito ♡</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Allura&family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap" rel="stylesheet">

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  background: #eee4d6;
  color: #684b42;
  font-family: 'Cormorant Garamond', serif;
  overflow-x: hidden;
}

/* FONDO GENERAL */

.scene {
  min-height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 25px 15px;
  background:
    radial-gradient(ellipse at 15% 20%, #f9f1e8, transparent 45%),
    radial-gradient(ellipse at 85% 80%, #d8c5b7, transparent 45%),
    #eee4d6;
  transition: opacity 0.8s ease, transform 0.8s ease;
}

/* PRIMERA PÁGINA */

#cover {
  position: relative;
  flex-direction: column;
  gap: 22px;
}

.cover-decoration {
  position: absolute;
  color: #a87979;
  opacity: 0.65;
  font-size: 27px;
  animation: float 4s ease-in-out infinite;
  pointer-events: none;
}

.d1 { top: 12%; left: 13%; }
.d2 { top: 22%; right: 13%; animation-delay: 1s; }
.d3 { bottom: 17%; left: 16%; animation-delay: 2s; }
.d4 { bottom: 13%; right: 17%; animation-delay: .5s; }
.d5 { top: 48%; left: 5%; animation-delay: 1.5s; }
.d6 { top: 48%; right: 5%; animation-delay: 2.5s; }

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(-5deg); }
  50% { transform: translateY(-12px) rotate(7deg); }
}

.cover-title {
  font-family: 'Allura', cursive;
  font-size: clamp(36px, 8vw, 55px);
  color: #895e5b;
  text-align: center;
}

.cover-subtitle {
  font-size: 15px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #96776b;
  text-align: center;
}

/* SOBRE */

.envelope {
  position: relative;
  width: min(340px, 85vw);
  height: 225px;
  background: #d7bca0;
  border: 2px solid #b58e70;
  border-radius: 5px;
  box-shadow: 0 18px 35px #70534335;
  overflow: visible;
}

.envelope::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(145deg, transparent 49.5%, #c4a183 50%),
    linear-gradient(215deg, transparent 49.5%, #cdb092 50%);
  z-index: 2;
}

.envelope::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  border-left: 168px solid transparent;
  border-right: 168px solid transparent;
  border-bottom: 115px solid #e0c6a9;
  z-index: 3;
}

.envelope-back {
  position: absolute;
  inset: 0;
  background: #c7a789;
  border-radius: 5px;
}

.letter-inside {
  position: absolute;
  width: 85%;
  height: 175px;
  left: 7.5%;
  top: -15px;
  background: #f7eddb;
  border: 1px solid #d4bda2;
  text-align: center;
  padding-top: 23px;
  font-family: 'Allura', cursive;
  font-size: 28px;
  color: #98706a;
}

.envelope-flap {
  position: absolute;
  top: 0;
  left: 0;
  width: 0;
  height: 0;
  border-left: 169px solid transparent;
  border-right: 169px solid transparent;
  border-top: 125px solid #ead4b7;
  z-index: 4;
  filter: drop-shadow(0 3px 2px #795b4930);
}

/* SELLO */

.seal {
  position: absolute;
  z-index: 6;
  width: 78px;
  height: 78px;
  top: 72px;
  left: 50%;
  transform: translateX(-50%);
  border-radius: 50%;
  border: 3px solid #a85d55;
  background: radial-gradient(circle, #bd7067, #873e3b);
  color: #f8e5cf;
  font-family: 'Allura', cursive;
  font-size: 27px;
  box-shadow: 0 5px 12px #58342f55;
  cursor: pointer;
  transition: transform .3s, filter .3s;
}

.seal:hover {
  transform: translateX(-50%) scale(1.12) rotate(-5deg);
  filter: brightness(1.1);
}

.seal span {
  display: block;
  font-size: 13px;
  margin-top: -7px;
  letter-spacing: 2px;
  font-family: 'Cormorant Garamond', serif;
}

.open-hint {
  font-family: 'Allura', cursive;
  font-size: 28px;
  color: #956d65;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  50% { opacity: .5; }
}

/* TRANSICIÓN */

#cover.opening {
  opacity: 0;
  transform: scale(1.08);
  pointer-events: none;
}

/* SEGUNDA PÁGINA */

#letter-page {
  display: none;
  position: relative;
  min-height: 100vh;
  padding: 40px 16px;
  overflow: hidden;
}

#letter-page.visible {
  display: flex;
  animation: appear 1.2s ease forwards;
}

@keyframes appear {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* NUBES ACUARELA */

.cloud {
  position: fixed;
  width: 230px;
  height: 120px;
  background:
    radial-gradient(ellipse, #c5b8d2a8 0%, #d4c9dca0 35%, transparent 72%);
  filter: blur(12px);
  pointer-events: none;
}

.cloud.one { top: -15px; left: -60px; }
.cloud.two { top: 5px; right: -70px; background:
  radial-gradient(ellipse, #d5b8c5a8, transparent 72%); }
.cloud.three { bottom: -10px; left: -60px; }
.cloud.four { bottom: 0; right: -65px; background:
  radial-gradient(ellipse, #c3c6d9aa, transparent 72%); }

/* PAPEL */

.paper {
  position: relative;
  z-index: 2;
  width: min(720px, 100%);
  margin: auto;
  padding: 55px clamp(23px, 7vw, 70px);
  background:
    radial-gradient(ellipse at 0% 0%, #e7d4b9 0%, transparent 35%),
    radial-gradient(ellipse at 100% 100%, #ead8be 0%, transparent 35%),
    #fff8e9;
  border: 1px solid #d7bea0;
  box-shadow: 0 12px 40px #6c51432b;
  min-height: 650px;
}

.paper::before {
  content: "❦";
  display: block;
  text-align: center;
  font-size: 35px;
  color: #a67b77;
  margin-bottom: 10px;
}

.paper h1 {
  font-family: 'Allura', cursive;
  font-size: clamp(38px, 8vw, 53px);
  text-align: center;
  font-weight: normal;
  color: #986762;
  margin-bottom: 25px;
}

.message {
  font-family: 'Allura', cursive;
  font-size: clamp(23px, 4.5vw, 30px);
  line-height: 1.55;
  color: #684c46;
  text-align: left;
  white-space: pre-line;
}

.signature {
  font-family: 'Allura', cursive;
  font-size: 35px;
  text-align: right;
  color: #a46e6b;
  margin-top: 25px;
}

.bottom-decoration {
  text-align: center;
  font-size: 23px;
  color: #bd8884;
  margin-top: 25px;
  letter-spacing: 12px;
}

@media(max-width: 480px) {
  .paper {
    padding: 38px 23px;
  }

  .message {
    line-height: 1.45;
  }

  .envelope {
    height: 205px;
  }

  .envelope-flap {
    border-left-width: calc(min(42.5vw, 169px));
    border-right-width: calc(min(42.5vw, 169px));
  }

  .envelope::after {
    border-left-width: calc(min(42.5vw, 169px));
    border-right-width: calc(min(42.5vw, 169px));
  }
}
</style>
</head>

<body>

<!-- PÁGINA 1: EL SOBRE -->

<section id="cover" class="scene">

  <span class="cover-decoration d1">♡</span>
  <span class="cover-decoration d2">♪</span>
  <span class="cover-decoration d3">♫</span>
  <span class="cover-decoration d4">♡</span>
  <span class="cover-decoration d5">♬</span>
  <span class="cover-decoration d6">♥</span>

  <h1 class="cover-title">Una carta para ti...</h1>
  <p class="cover-subtitle">Con todo mi cariño · E & M</p>

  <div class="envelope">
    <div class="envelope-back"></div>

    <div class="letter-inside">
      Para mi niño bonito ♡
    </div>

    <div class="envelope-flap"></div>

    <button class="seal" onclick="openLetter()" aria-label="Abrir la carta">
      E&M
      <span>♥</span>
    </button>
  </div>

  <p class="open-hint">Presiona el sellito para abrir ♡</p>

</section>


<!-- PÁGINA 2: LA CARTA -->

<section id="letter-page" class="scene">

  <div class="cloud one"></div>
  <div class="cloud two"></div>
  <div class="cloud three"></div>
  <div class="cloud four"></div>

  <article class="paper">

    <h1>Mi niño bonito...</h1>

    <div class="message">Mi niño bonito, anoche le dije que le iba a preparar algo y aquí está, una cartita virtual para que la pueda ver desde lejos.

Quiero hacer que se sienta seguro de mi cariño por usted y decirle lo mucho que lo amo.

Amo cuando baila en pelota, cuando me habla tan emocionado por las cosas que me muestra, cuando me cuenta motivado todo lo relacionado con la música, los instrumentos que tocaba y las canciones que lo emocionan.

Cuando se pone a hablar como Allende cuando se trata de algo político, la manera en la que usted siempre sigue adelante aunque la gente le tire la pela o lo tache de flojo. Usted al final siempre les calla la boca avanzando y haciéndolo mejor.

La manera en la que siempre defiende sus ideales y no se deja pisotear por nadie.

Tengo mucho que aprender de usted todavía y amo mucho que me tenga paciencia y me ayude a ver las cosas como son.

Amo mucho su forma de ser, su trato y manera de demostrar cariño.

Sé que parezco fría y seca, pero de verdad amo todo lo relacionado con usted y quiero seguir a su lado durante mucho tiempo.

Te amo, mi niño, y no quiero que dudes de eso. ♡</div>

    <div class="signature">
      Con amor, E. ♡
    </div>

    <div class="bottom-decoration">♡ ♡ ♡</div>

  </article>

</section>


<script>
function openLetter() {
  const cover = document.getElementById('cover');
  const letter = document.getElementById('letter-page');

  cover.classList.add('opening');

  setTimeout(() => {
    cover.style.display = 'none';
    letter.classList.add('visible');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }, 800);
}
</script>

</body>
</html>
