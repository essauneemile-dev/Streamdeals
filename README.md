
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STREAMDEALS | Comparateur Streaming</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#080710;color:#fff;font-family:Arial,sans-serif}
header{height:75px;padding:0 7%;display:flex;align-items:center;justify-content:space-between;background:#100d1b;border-bottom:1px solid #35205a}
.logo{font-size:27px;font-weight:900;letter-spacing:1px}
.logo span{color:#a855f7}
nav a{color:#ddd;text-decoration:none;margin-left:20px;font-size:14px}
.hero{text-align:center;padding:85px 20px 70px;background:radial-gradient(ellipse at top,#402071 0%,#17102c 45%,#080710 85%)}
.tag{color:#c084fc;text-transform:uppercase;letter-spacing:3px;font-size:12px;margin-bottom:20px}
.hero h1{font-size:43px;line-height:1.2;margin-bottom:20px}
.hero h1 span{color:#b66cff}
.hero p{color:#c4bfd0;line-height:1.7}
.search{display:flex;max-width:520px;margin:30px auto 0}
.search input{flex:1;min-width:0;padding:16px;border:1px solid #67409a;background:#171224;color:white;border-radius:9px 0 0 9px;outline:none}
.search button{background:#a855f7;border:0;padding:0 22px;color:white;font-weight:bold;border-radius:0 9px 9px 0}
.container{padding:55px 7%}
.heading{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;margin-bottom:25px}
.heading h2{font-size:27px}
.heading p{color:#a78bc6;font-size:13px;margin-top:8px}
.filters{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:28px}
.filters button{padding:11px 18px;background:#171224;border:1px solid #49316b;border-radius:25px;color:#ddd;cursor:pointer}
.filters button.active,.filters button:hover{background:#a855f7;color:white;border-color:#a855f7}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:linear-gradient(145deg,#1d172b,#100e19);border:1px solid #38254f;border-radius:16px;padding:23px;transition:.25s}
.card:hover{transform:translateY(-5px);border-color:#b66cff;box-shadow:0 10px 35px #8b35d522}
.tagcard{font-size:11px;color:#c084fc;text-transform:uppercase;letter-spacing:1.5px}
.brand{font-size:23px;font-weight:bold;margin:20px 0 15px}
.card p{font-size:14px;color:#aaa1b8;line-height:1.7;min-height:48px}
.price{font-size:27px;color:#c084fc;font-weight:bold;margin:20px 0}
.price small{font-size:12px;color:#aaa}
.card a{display:block;text-align:center;padding:13px;background:linear-gradient(90deg,#8036cf,#b05bfa);color:white;text-decoration:none;border-radius:8px;font-weight:bold;font-size:14px}
.card a:hover{opacity:.85}
.info{background:#151020;border:1px solid #392451;border-radius:15px;padding:30px;text-align:center}
.info h2{margin-bottom:15px}
.info p{color:#b5a9c5;line-height:1.8}
footer{text-align:center;padding:35px 20px;border-top:1px solid #30213e;color:#93869f;font-size:13px;line-height:2}
footer strong{color:#b66cff;font-size:20px}
@media(max-width:600px){
.hero h1{font-size:32px}
header{padding:0 5%}
nav a{font-size:12px;margin-left:10px}
.logo{font-size:22px}
.container{padding:40px 5%}
}
</style>
</head>
<body>
<header>
<div class="logo">STREAM<span>DEALS</span></div>
<nav><a href="#offres">Offres</a><a href="#apropos">À propos</a></nav>
</header>

<section class="hero">
<div class="tag">✦ LE COMPARATEUR STREAMING</div>
<h1>Trouvez votre prochain<br><span>abonnement idéal.</span></h1>
<p>Comparez les plateformes de streaming.<br>Découvrez les offres et choisissez intelligemment.</p>
<div class="search">
<input id="search" placeholder="Rechercher Netflix, Disney+...">
<button onclick="filterCards()">Rechercher</button>
</div>
</section>

<section class="container" id="offres">
<div class="heading">
<div><h2>Explorez les plateformes</h2><p>Vos services de streaming réunis au même endroit.</p></div>
</div>
<div class="filters">
<button class="active" onclick="setFilter('all',this)">Tout</button>
<button onclick="setFilter('film',this)">Films & Séries</button>
<button onclick="setFilter('sport',this)">Sport</button>
</div>
<div class="grid" id="cards">
<div class="card" data-name="netflix" data-type="film">
<div class="tagcard">Films & Séries</div><div class="brand">🔴 NETFLIX</div>
<p>Les grandes séries, films et productions originales.</p>
<div class="price">7,99 € <small>/ mois*</small></div>
<a href="https://www.netflix.com/fr/" target="_blank">Découvrir les offres ↗</a>
</div>
<div class="card" data-name="disney" data-type="film">
<div class="tagcard">Films & Séries</div><div class="brand">🔵 DISNEY+</div>
<p>Disney, Marvel, Pixar et Star Wars.</p>
<div class="price">5,99 € <small>/ mois*</small></div>
<a href="https://www.disneyplus.com/fr-fr" target="_blank">Découvrir les offres ↗</a>
</div>
<div class="card" data-name="prime video" data-type="film">
<div class="tagcard">Films & Séries</div><div class="brand">🔷 PRIME VIDEO</div>
<p>Des films, séries et créations originales.</p>
<div class="price">6,99 € <small>/ mois*</small></div>
<a href="https://www.primevideo.com/" target="_blank">Découvrir les offres ↗</a>
</div>
<div class="card" data-name="canal" data-type="sport">
<div class="tagcard">Sport & Cinéma</div><div class="brand">⚫ CANAL+</div>
<p>Cinéma, séries et compétitions sportives selon la formule.</p>
<div class="price">19,99 € <small>/ mois*</small></div>
<a href="https://www.canalplus.com/" target="_blank">Découvrir les offres ↗</a>
</div>
<div class="card" data-name="bein sports" data-type="sport">
<div class="tagcard">Sport</div><div class="brand">🟣 beIN SPORTS</div>
<p>Football et grandes compétitions sportives.</p>
<div class="price">15 € <small>/ mois*</small></div>
<a href="https://www.beinsports.com/fr-fr" target="_blank">Découvrir les offres ↗</a>
</div>
<div class="card" data-name="apple tv" data-type="film">
<div class="tagcard">Films & Séries</div><div class="brand">🍎 APPLE TV</div>
<p>Des productions originales et des séries exclusives.</p>
<div class="price">9,99 € <small>/ mois*</small></div>
<a href="https://tv.apple.com/fr" target="_blank">Découvrir les offres ↗</a>
</div>
</div>
<p style="color:#80768e;font-size:11px;margin-top:22px">*Prix indicatifs de démonstration, à vérifier auprès des plateformes. STREAMDEALS n'est pas affilié aux services présentés.</p>
</section>

<section class="container" id="apropos">
<div class="info">
<h2>Le streaming, au meilleur choix.</h2>
<p>STREAMDEALS vous aide à comparer les services de streaming et à découvrir les abonnements adaptés à vos envies et à votre budget.</p>
</div>
</section>

<footer>
<strong>STREAMDEALS</strong><br>
Comparez mieux. Regardez plus.<br>
© 2026 STREAMDEALS - Tous droits réservés.
</footer>

<script>
function filterCards(){
let q=document.getElementById('search').value.toLowerCase();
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
