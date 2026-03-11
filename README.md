<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Empório do Nego Rocha</title>

<style>

body{
margin:0;
font-family:Arial, Helvetica, sans-serif;
background:#f5f5f5;
}

header{
background:#0b3d2e;
color:white;
padding:20px;
text-align:center;
}

header img{
width:120px;
}

nav{
background:#145c43;
padding:12px;
text-align:center;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
font-weight:bold;
}

nav a:hover{
text-decoration:underline;
}

.slider{
position:relative;
width:100%;
height:420px;
overflow:hidden;
}

.slide{
position:absolute;
width:100%;
height:100%;
background-size:cover;
background-position:center;
opacity:0;
transition:opacity 1s;
}

.slide.active{
opacity:1;
}

.slide-text{
position:absolute;
bottom:40px;
left:40px;
color:white;
font-size:40px;
text-shadow:2px 2px 10px black;
}

.slider button{
position:absolute;
top:50%;
transform:translateY(-50%);
background:rgba(0,0,0,0.4);
color:white;
border:none;
font-size:30px;
padding:10px 15px;
cursor:pointer;
}

.prev{
left:10px;
}

.next{
right:10px;
}

.section{
padding:50px;
text-align:center;
}

.produtos{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:25px;
}

.card{
background:white;
padding:20px;
border-radius:10px;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

.galeria{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.galeria img{
width:100%;
border-radius:10px;
}

.mapa iframe{
width:100%;
height:350px;
border:none;
border-radius:10px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25d366;
color:white;
padding:15px 20px;
border-radius:40px;
text-decoration:none;
font-weight:bold;
box-shadow:0 5px 10px rgba(0,0,0,0.3);
}

footer{
background:#0b3d2e;
color:white;
padding:30px;
text-align:center;
margin-top:40px;
}

</style>
</head>

<body>

<header>

<img src="logo.png">

<h1>Empório do Nego Rocha</h1>

<p>Qualidade e tradição</p>

</header>

<nav>

<a href="#">Início</a>
<a href="#produtos">Produtos</a>
<a href="#galeria">Galeria</a>
<a href="#contato">Contato</a>

</nav>

<div class="slider">

<div class="slide active" style="background-image:url('https://images.unsplash.com/photo-1550989460-0adf9ea622e2')">
<div class="slide-text">Bem-vindo ao Empório</div>
</div>

<div class="slide" style="background-image:url('https://images.unsplash.com/photo-1510627498534-cf7e9002facc')">
<div class="slide-text">Bebidas e produtos de qualidade</div>
</div>

<div class="slide" style="background-image:url('https://images.unsplash.com/photo-1506617420156-8e4536971650')">
<div class="slide-text">Tudo para seu churrasco</div>
</div>

<button class="prev">❮</button>
<button class="next">❯</button>

</div>

<section class="section">

<h2>Sobre o Empório</h2>

<p>
O Empório do Nego Rocha oferece bebidas, carvão, gelo
e diversos produtos para seu dia a dia.
Atendimento de qualidade em Olímpia.
</p>

</section>

<section class="section" id="produtos">

<h2>Produtos</h2>

<div class="produtos">

<div class="card">
<h3>Bebidas</h3>
<p>Cervejas, refrigerantes e destilados</p>
</div>

<div class="card">
<h3>Carvão</h3>
<p>Ideal para churrasco</p>
</div>

<div class="card">
<h3>Gelo</h3>
<p>Sempre disponível</p>
</div>

<div class="card">
<h3>Empório</h3>
<p>Diversos produtos selecionados</p>
</div>

</div>

</section>

<section class="section" id="galeria">

<h2>Galeria</h2>

<div class="galeria">

<img src="https://images.unsplash.com/photo-1604719312566-8912e9227c6a">
<img src="https://images.unsplash.com/photo-1565120130296-6c6a4c2c7f4b">
<img src="https://images.unsplash.com/photo-1579113800032-c38bd7635818">

</div>

</section>

<section class="section mapa" id="contato">

<h2>Localização</h2>

<iframe src="https://maps.google.com/maps?q=Avenida%20José%20Rodrigues%20da%20Silva%20482%20Olímpia&t=&z=15&ie=UTF8&iwloc=&output=embed"></iframe>

<p><b>Telefone / WhatsApp</b></p>

<p>(17) 99167-2624</p>

</section>

<a class="whatsapp" href="https://wa.me/5517991672624" target="_blank">

WhatsApp

</a>

<footer>

<p>Empório do Nego Rocha © 2026</p>

</footer>

<script>

let slides=document.querySelectorAll(".slide");
let index=0;

function showSlide(i){

slides.forEach(s=>s.classList.remove("active"));

slides[i].classList.add("active");

}

function next(){

index++;

if(index>=slides.length) index=0;

showSlide(index);

}

function prev(){

index--;

if(index<0) index=slides.length-1;

showSlide(index);

}

document.querySelector(".next").onclick=next;
document.querySelector(".prev").onclick=prev;

setInterval(next,5000);

</script>

</body>
</html>
