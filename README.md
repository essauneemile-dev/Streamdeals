
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STREAMDEALS - Comparateur Streaming</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#080d18;color:white}
header{padding:22px 6%;display:flex;justify-content:space-between;align-items:center;background:#101a2d}
.logo{font-size:27px;font-weight:900;color:#42d6c5}
.logo span{color:white}
nav a{color:white;text-decoration:none;margin-left:20px;font-size:14px}
.hero{text-align:center;padding:65px 20px;background:linear-gradient(135deg,#102b40,#11152d)}
.hero h1{font-size:38px;margin-bottom:15px}
.hero h1 span{color:#42d6c5}
.hero p{color:#c1cada;line-height:1.6}
.search{margin:28px auto;max-width:500px;display:flex}
.search input{flex:1;padding:15px;border:0;border-radius:8px 0 0 8px;outline:none}
.search button{padding:15px;background:#42d6c5;border:0;border-radius:0 8px 8px 0;font-weight:bold}
.container{padding:40px 6%}
.container h2{margin-bottom:10px;font-size:25px}
.subtitle{color:#9eabc0;margin-bottom:25px}
.filters{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:25px}
.filters button{padding:10px 17px;border-radius:20px;border:1px solid #34445c;background:#142138;color:white;cursor:pointer}
.filters button.active{background:#42d6c5;color:#07131c}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:#131e32;border:1px solid #263650;border-radius:14px;padding:22px;transition:.2s}
.card:hover{transform:translateY(-5px);border-color:#42d6c5}
.brand{font-size:23px;font-weight:bold;margin-bottom:18px}
.price{font-size:29px;font-weight:bold;color:#42d6c5;margin:15px 0}
.price small{font-size:13px;color:#aab5c5}
.card p{color:#aab5c5;font-size:14px;line-height:1.6}
.card a{display:block;text-align:center;background:#42d6c5;color:#07131c;text-decoration:none;padding:12px;border-radius:7px;margin-top:20px;font-weight:bold}
.tag{font-size:11px;color:#42d6c5;text-transform:uppercase;letter-spacing:1px}
footer{text-align:center;padding:30px;color:#8794a9;border-top:1px solid #263650;margin-top:40px}
@media(max-width:600px){.hero h1{font-size:29px}nav a{margin-left:8px;font-size:12px}.logo{font-size:21px}}
</style>
</head>
<body>
<header>
<div class="logo">STREAM<span>DEALS</span></div>
<nav><a href="#offres">Offres</a><a href="#apropos">À propos</a></nav>
</header>

<section class="hero">
<h1>Trouvez le meilleur <span>streaming</span></h1>
<p>Comparez les abonnements et choisissez les offres<br>qui correspondent à votre budget.</p>
<div class="search">
<input id="search" type="text" placeholder="Rechercher une plateforme...">
<button onclick="filterCards()">Rechercher</button>
</div>
</section>

<section class="container" id="offres">
<h2>Comparer les abonnements</h2>
<p class="subtitle">Découvrez les principales plateformes de streaming.</p>
<div class="filters">
<button class="active" onclick="setFilter('all',this)">Tout</button>
<button onclick="setFilter('film',this)">Films & Séries</button>
<button onclick="setFilter('sport',this)">Sport</button>
</div>
<div class="grid" id="cards">
<div class="card" data-name="netflix" data-type="film">
<div class="tag">Films et séries</div><div class="brand">🔴 Netflix</div>
<p>Films, séries et productions originales.</p>
<div class="price">7,99 € <small>/ mois*</small></div>
<a href="https://www.netflix.com/fr/" target="_blank">Voir les offres</a>
</div>
<div class="card" data-name="disney" data-type="film">
<div class="tag">Films et séries</div><div class="brand">🔵 Disney+</div>
<p>Disney, Marvel, Pixar et Star Wars.</p>
<div class="price">5,99 € <small>/ mois*</small></div>
<a href="https://www.disneyplus.com/fr-fr" target="_blank">Voir les offres</a>
</div>
<div class="card" data-name="prime video" data-type="film">
<div class="tag">Films et séries</div><div class="brand">🔷 Prime Video</div>
<p>Films, séries et créations originales.</p>
<div class="price">6,99 € <small>/ mois*</small></div>
<a href="https://www.primevideo.com/" target="_blank">Voir les offres</a>
</div>
<div class="card" data-name="canal" data-type="sport">
<div class="tag">Sport et cinéma</div><div class="brand">⚫ CANAL+</div>
<p>Cinéma, séries et compétitions sportives selon la formule.</p>
<div class="price">À partir de 19,99 € <small>/ mois*</small></div>
<a href="https://www.canalplus.com/" target="_blank">Voir les offres</a>
</div>
<div class="card" data-name="bein sports" data-type="sport">
<div class="tag">Sport</div><div class="brand">🟣 beIN SPORTS</div>
<p>Football et grandes compétitions sportives.</p>
<div class="price">À partir de 15 € <small>/ mois*</small></div>
<a href="https://www.beinsports.com/fr-fr" target="_blank">Voir les offres</a>
</div>
<div class="card" data-name="apple tv" data-type="film">
<div class="tag">Films et séries</div><div class="brand">🍎 Apple TV</div>
<p>Films et séries originales Apple.</p>
<div class="price">9,99 € <small>/ mois*</small></div>
<a href="https://tv.apple.com/fr" target="_blank">Voir les offres</a>
</div>
</div>
<p style="color:#8794a9;font-size:12px;margin-top:20px">*Prix indicatifs de démonstration, à vérifier auprès des plateformes. STREAMDEALS n'est pas affilié à ces services.</p>
</section>

<section class="container" id="apropos">
<h2>Pourquoi choisir STREAMDEALS ?</h2>
<p class="subtitle">Une seule plateforme pour comparer, économiser et trouver votre prochain abonnement streaming.</p>
</section>

<footer>
<strong>STREAMDEALS</strong><br><br>
Comparez mieux. Regardez plus.<br><br>
© 2026 STREAMDEALS - Tous droits réservés.
</footer>

<script>
function filterCards(){
const q=document.getElementById('search').value.toLowerCase();
document.querySelectorAll('.card').forEach(c=>{
c.style.display=c.dataset.name.includes(q)?'block':'none';
});
}
function setFilter(type,btn){
document.querySelectorAll('.filters button').forEach(b=>b.classList.remove('active'));
btn.classList.add('active');
document.querySelectorAll('.card').forEach(c=>{
c.style.display=type==='all'||c.dataset.type===type?'block':'none';
});
}
document.getElementById('search').addEventListener('input',filterCards);
</script>
</body>
</html>
