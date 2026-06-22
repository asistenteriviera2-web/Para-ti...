<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para la persona más especial ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    height:100vh;
    overflow:hidden;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
    font-family:'Trebuchet MS', sans-serif;
    background:linear-gradient(-45deg,#ff758c,#ff7eb3,#ff9a9e,#fad0c4);
    background-size:400% 400%;
    animation:fondo 12s ease infinite;
}

@keyframes fondo{
    0%{background-position:0% 50%;}
    50%{background-position:100% 50%;}
    100%{background-position:0% 50%;}
}

h1{
    color:white;
    max-width:900px;
    padding:20px;
    text-shadow:2px 2px 10px rgba(0,0,0,0.3);
    font-size:2rem;
}

.sub{
    color:white;
    font-size:1.2rem;
    margin-bottom:30px;
}

.heart{
    font-size:120px;
    cursor:pointer;
    user-select:none;
    animation:latido 1s infinite;
    transition:0.3s;
}

@keyframes latido{
    0%,100%{transform:scale(1);}
    50%{transform:scale(1.15);}
}

.mensaje{
    margin-top:25px;
    color:white;
    font-size:1.4rem;
    font-weight:bold;
    padding:15px;
    max-width:800px;
}

.final{
    display:none;
    position:fixed;
    inset:0;
    background:rgba(0,0,0,0.85);
    justify-content:center;
    align-items:center;
    flex-direction:column;
    color:white;
    padding:30px;
    text-align:center;
    animation:aparecer 2s;
}

@keyframes aparecer{
    from{opacity:0;}
    to{opacity:1;}
}

.final h2{
    font-size:3rem;
    margin-bottom:20px;
}

.final p{
    max-width:900px;
    line-height:1.8;
    font-size:1.4rem;
}

.corazon-flotante{
    position:absolute;
    color:white;
    font-size:20px;
    animation:caer linear forwards;
}

@keyframes caer{
    from{
        transform:translateY(-100px);
        opacity:1;
    }
    to{
        transform:translateY(110vh);
        opacity:0;
    }
}
</style>
</head>
<body>

<h1>
❤️ Mira así de grande yo te quiero, te aprecio y eres demasiado importante para mí ❤️
</h1>

<div class="sub">
Toca el corazón para descubrir cuánto significas para mí...
</div>

<div class="heart" id="heart">❤️</div>

<div class="mensaje" id="mensaje">
Cada toque hace crecer mi cariño por ti...
</div>

<div class="final" id="final">
    <h2>❤️ Para Ti ❤️</h2>

    <p>
        Si pudiera medir todo lo que significas para mí,
        ningún número sería suficiente.

        Cada día encuentro algo nuevo que admirar de ti,
        algo que me hace sonreír cuando pienso en ti.

        Tal vez no siempre encuentre las palabras perfectas,
        pero quiero que sepas que ocupas un lugar muy especial
        en mi corazón.

        Gracias por existir, por ser tú,
        por alegrar mis pensamientos incluso en los días difíciles.

        Y si algún día llegas a dudarlo,
        vuelve a leer esto:

        <br><br>

        <strong>
        Te quiero muchísimo,
        te aprecio más de lo que imaginas
        y eres una de las personas más importantes de mi vida.
        ❤️
        </strong>
    </p>
</div>

<script>

let size = 120;
let clicks = 0;

const heart = document.getElementById("heart");
const mensaje = document.getElementById("mensaje");
const final = document.getElementById("final");

const mensajes = [
"❤️ Eres alguien muy especial para mí",
"🥰 Tu sonrisa vale más de lo que imaginas",
"💖 Gracias por existir",
"🌹 Me encanta pensar en ti",
"✨ Haces mis días mejores",
"💕 Cada toque representa una razón para apreciarte",
"💘 Mi corazón sigue creciendo",
"❤️ Porque nunca me cansaré de valorarte",
"🥺 Ojalá pudieras ver lo importante que eres para mí",
"💞 Aún no llegamos al tamaño real de mi cariño por ti"
];

heart.addEventListener("click",()=>{

    clicks++;
    size += 12;

    heart.style.fontSize = size + "px";

    mensaje.textContent =
    mensajes[Math.floor(Math.random()*mensajes.length)];

    crearCorazon();

    if(clicks >= 30){
        final.style.display="flex";
    }
});

function crearCorazon(){

    const c = document.createElement("div");

    c.classList.add("corazon-flotante");
    c.innerHTML="❤️";

    c.style.left=Math.random()*100+"vw";
    c.style.animationDuration=(Math.random()*3+3)+"s";

    document.body.appendChild(c);

    setTimeout(()=>{
        c.remove();
    },6000);
}

setInterval(crearCorazon,300);

</script>

</body>
</html>
