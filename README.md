<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Corazón en Movimiento ❤️</title>

<style>
body{
    margin:0;
    background:black;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family:Arial, sans-serif;
}

.heart{
    position:relative;
    width:400px;
    height:400px;
}

.word{
    position:absolute;
    color:#ff2e63;
    font-weight:bold;
    font-size:18px;
    transition: all 1s ease-in-out;
}
</style>
</head>

<body>

<div class="heart" id="heart"></div>

<script>
const heart = document.getElementById("heart");

const positions = [
[200,40],[160,60],[240,60],
[120,100],[280,100],
[90,150],[310,150],
[110,210],[290,210],
[150,260],[250,260],
[180,310],[220,310],
[200,350]
];

let words = [];

// Crear palabras
positions.forEach((pos,i)=>{
    const span = document.createElement("span");
    span.className="word";
    span.innerText="I LOVE YOU";
    span.style.left=pos[0]+"px";
    span.style.top=pos[1]+"px";
    heart.appendChild(span);
    words.push(span);
});

// Función para rotar posiciones
function rotatePositions(){
    const lastPosition = positions.pop();
    positions.unshift(lastPosition);

    words.forEach((word,i)=>{
        word.style.left = positions[i][0] + "px";
        word.style.top = positions[i][1] + "px";
    });
}

// Cambiar posiciones cada 2 segundos
setInterval(rotatePositions,2000);
</script>

</body>
</html>
