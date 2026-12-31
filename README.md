<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para mi princesa ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  padding: 25px 15px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg,#fce1e9,#f8d5e2,#ead8eb);
  font-family: Georgia, serif;
  color: #754054;
  overflow-x: hidden;
}

.container {
  width: 100%;
  max-width: 650px;
  text-align: center;
}

h1 {
  font-size: clamp(32px,7vw,48px);
  font-weight: normal;
  color: #a34368;
}

.subtitle {
  font-family: Arial,sans-serif;
  line-height: 1.7;
  color: #956779;
  margin-bottom: 28px;
}

button {
  border: none;
  padding: 14px 27px;
  border-radius: 30px;
  background: #b65379;
  color: white;
  font-size: 15px;
  cursor: pointer;
  box-shadow: 0 5px 18px #b6537940;
  transition: .3s;
}

button:hover {
  background: #963e62;
  transform: translateY(-2px);
}

.hidden {
  display: none !important;
}

/* DECORACIÓN */

.floating-heart {
  position: fixed;
  bottom: -30px;
  color: #d77d9e;
  opacity: .6;
  animation: float 9s linear infinite;
  pointer-events: none;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

/* SOBRE */

.envelope-area {
  margin: 55px auto 20px;
  width: 280px;
  height: 190px;
  position: relative;
  cursor: pointer;
  perspective: 900px;
}

.envelope {
  width: 100%;
  height: 100%;
  position: relative;
}

.envelope-back {
  position: absolute;
  inset: 0;
  background: #d98ba6;
  border-radius: 5px;
}

.envelope-front {
  position: absolute;
  inset: 0;
  background: #e9a9bd;
  clip-path: polygon(0 0,50% 58%,100% 0,100% 100%,0 100%);
  z-index: 4;
  border-radius: 5px;
}

.envelope-side {
  position: absolute;
  inset: 0;
  background: #e5a0b6;
  clip-path: polygon(0 100%,50% 48%,100% 100%);
  z-index: 5;
}

.flap {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #c66f91;
  clip-path: polygon(0 0,100% 0,50% 58%);
  transform-origin: top;
  transition: transform 1s ease;
  z-index: 6;
}

.seal {
  position: absolute;
  top: 75px;
  left: 50%;
  transform: translateX(-50%);
  width: 42px;
  height: 42px;
  background: #a63f68;
  border-radius: 50%;
  z-index: 8;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 22px;
  box-shadow: 0 3px 10px #75304b50;
  transition: opacity .3s;
}

.envelope-area.open .flap {
  transform: rotateX(180deg);
  z-index: 1;
}

.envelope-area.open .seal {
  opacity: 0;
}

.envelope-area.open {
  cursor: default;
}

.tap-text {
  font-family: Arial,sans-serif;
  font-size: 14px;
  color: #95536d;
  margin-top: 15px;
}

/* CARTA */

.letter {
  position: relative;
  background: #fffaf7;
  border: 1px solid #edcbd7;
  padding: 35px 25px;
  margin: 0 auto;
  width: 100%;
  max-width: 600px;
  text-align: left;
  border-radius: 5px;
  box-shadow: 0 12px 35px #9a536b25;
  opacity: 0;
  transform: translateY(35px) scale(.95);
  transition: all 1.2s ease;
  pointer-events: none;
}

.letter.visible {
  opacity: 1;
  transform: translateY(0) scale(1);
  pointer-events: auto;
}

.letter h2 {
  text-align: center;
  color: #a34368;
  font-size: 27px;
  font-weight: normal;
  margin-bottom: 30px;
}

.letter p {
  font-size: 16px;
  line-height: 1.9;
  margin-bottom: 20px;
}

.signature {
  text-align: right;
  font-style: italic;
  color: #a34368;
  margin-top: 30px;
}

.heart-decoration {
  text-align: center;
  font-size: 23px;
  color: #cb7896;
  margin-top: 25px;
}

#restart {
  margin: 25px auto;
}

@media(max-width:400px) {
  .envelope-area {
    width: 250px;
    height: 170px;
  }
  .letter {
    padding: 30px 20px;
  }
}
</style>
</head>

<body>

<div class="container">

<section id="welcome">

<h1>Feliz aniversario, princesa ❤️</h1>

<p class="subtitle">
Tengo algo especial preparado para ti.
<br>
Una pequeña sorpresa que viene directamente de mi corazón.
</p>

<button onclick="showEnvelope()">
Abrir mi carta 💌
</button>

</section>

<section id="surprise" class="hidden">

<h2 style="font-weight:normal;color:#a34368">
Una carta para alguien especial...
</h2>

<div class="envelope-area" id="envelope"
onclick="openEnvelope()">

<div class="envelope">

<div class="envelope-back"></div>
<div class="envelope-front"></div>
<div class="envelope-side"></div>
<div class="flap"></div>

<div class="seal">♥</div>

</div>
</div>

<p class="tap-text" id="tapText">
Toca el sobre para descubrir tu sorpresa ❤️
</p>

<article class="letter" id="letter">

<h2>Para mi princesa ❤️</h2>

<p>
Hola, soy yo: tu pequeño enojón, molestoso y quizás a veces hasta agotador por todas las veces que te hablo del mismo tema. Pero quiero que sepas que lo hago porque te amo y deseo que las cosas estén bien entre nosotros. A veces, sentir que no recibo lo mismo quizás me tiene un poco mal, pero ese no es el tema principal de hoy. Hoy, este hombre quiere expresarte todo el cariño que pueda a través de este pequeño gesto.
</p>

<p>
Mi amor, quizás yo no soy el mejor hombre, pero si supieras lo mucho que te amo, nunca en la vida me darías el trago amargo de una despedida eterna. Sé que quizás suene a mentira, pero la verdad que quiero mostrarte es que por ti soy capaz de hacer muchas cosas. Incluso intento cambiar cosas que sé que no te gustan o que no son buenas para nuestra relación, para que ambos estemos bien, porque te amo.
</p>

<p>
Te amo desde aquella vez en que fuiste sincera conmigo y confiaste en mí al contarme lo que habían hecho con una foto tuya; cuando me demostrabas tanto cariño aunque yo no fuera el más expresivo; cuando recibí aquel audio tuyo llorando porque no estábamos juntos un 31 de diciembre; y, lo más importante, porque aunque tus padres y los míos nos ponen mil obstáculos para que terminemos, seguimos aquí.
</p>

<p>
Desde aquella primera vez tengo ganas de llorar, y no lo haré porque prometí hacerlo cuando esté en tus brazos.
</p>

<p>
Rosmel, por favor te lo pido: no juegues conmigo, porque este corazón es todo tuyo y sé que sabrás cómo cuidarlo. Tú siempre serás una prioridad para mí, y solo espero ocupar también un lugar especial en tu vida. Tu presencia significa muchísimo para mí; eres parte de mi mundo, mi universo y mi galaxia.
</p>

<p>
Por todos los años que me quedan por vivir, deseo que estés a mi lado, amándome, cuidándome y respetándome. Eres alguien muy importante para mí, y prometo esforzarme cada día para hacerte feliz, mi pequeño sol. ☀️
</p>

<p class="signature">
Con todo mi cariño,<br>
Tu pequeño ❤️
</p>

<div class="heart-decoration">
♡ Mi pequeña galaxia ♡
</div>

<p style="text-align:center;color:#a34368;margin-top:25px">
¡Feliz año nuevo! 🎆
</p>

</article>

</section>

</div>

<script>

function showEnvelope() {
  document.getElementById("welcome").classList.add("hidden");
  document.getElementById("surprise").classList.remove("hidden");
}

function openEnvelope() {

  const envelope = document.getElementById("envelope");

  if (envelope.classList.contains("open")) return;

  envelope.classList.add("open");

  document.getElementById("tapText").textContent =
    "Con mucho cariño, para ti... ❤️";

  setTimeout(() => {
    document.getElementById("letter").classList.add("visible");

    setTimeout(() => {
      document.getElementById("letter").scrollIntoView({
        behavior: "smooth",
        block: "start"
      });
    }, 400);

  }, 850);
}

// Corazones flotantes

for (let i = 0; i < 15; i++) {

  const heart = document.createElement("div");

  heart.className = "floating-heart";
  heart.textContent = "♥";

  heart.style.left = Math.random() * 100 + "vw";
  heart.style.animationDelay = Math.random() * 9 + "s";
  heart.style.fontSize = (12 + Math.random() * 18) + "px";

  document.body.appendChild(heart);
}

</script>

</body>
</html>
