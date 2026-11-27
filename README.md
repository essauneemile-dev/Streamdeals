
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#090711">
<title>STREAMDEALS | Comparateur Streaming</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#090711;color:white;font-family:Arial,sans-serif}
header{padding:18px 5%;display:flex;justify-content:space-between;align-items:center;background:#120d20;border-bottom:1px solid #392451;flex-wrap:wrap;gap:12px}
.logo{font-size:25px;font-weight:900}.logo span{color:#b65cff}
nav{display:flex;align-items:center;gap:15px}
nav a{color:white;text-decoration:none;font-size:13px}
select,input{background:#1b1427;color:white;border:1px solid #69408a;padding:12px;border-radius:8px;min-width:0}
.hero{text-align:center;padding:70px 15px;background:radial-gradient(ellipse at top,#49236c,#171026 55%,#090711)}
.tag{color:#ce91ff;letter-spacing:3px;font-size:12px;margin-bottom:20px}
h1{font-size:40px;line-height:1.2;margin-bottom:18px}
h1 span{color:#c17aff}
.hero p{color:#c6bbd1;line-height:1.7}
.search{display:flex;max-width:520px;margin:25px auto;gap:8px}
.search input{flex:1}
button,.primary{cursor:pointer;background:#a64de9;color:white;border:0;padding:13px 20px;border-radius:9px;font-weight:bold}
.container{padding:42px 5%}
h2{font-size:26px;margin-bottom:10px}
.subtitle{color:#a99bb8;font-size:14px;margin-bottom:23px}
.filters{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:25px}
.filters label{font-size:13px;color:#c9b8d7}
.filters input{width:105px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(215px,1fr));gap:18px}
.card{background:linear-gradient(145deg,#21172e,#110e19);border:1px solid #402851;border-radius:15px;padding:21px;transition:.2s}
.card:hover{transform:translateY(-4px);border-color:#bd72fa}
.category{font-size:11px;color:#c58af5;letter-spacing:2px;text-transform:uppercase}
.brand{font-size:21px;font-weight:bold;margin:17px 0}
.description{font-size:14px;color:#b9afc4;line-height:1.6;min-height:60px}
.price{font-size:25px;color:#cb87ff;font-weight:bold;margin:16px 0}
.price small{font-size:12px;color:#a99bb8}
.stats{font-size:12px;color:#c9b8d7;margin-bottom:15px;line-height:1.8}
.card a{display:block;text-decoration:none;text-align:center;padding:13px;background:linear-gradient(90deg,#8139c2,#b35bf5);border-radius:8px;color:white;font-weight:bold;font-size:13px}
.info{background:#171020;border:1px solid #402851;border-radius:15px;padding:30px;text-align:center}
.info p{color:#b9afc4;line-height:1.8}
.empty{text-align:center;color:#b9afc4;padding:30px;grid-column:1/-1}
.note{font-size:11px;color:#91849e;margin-top:20px;line-height:1.7}
footer{text-align:center;padding:35px 15px;border-top:1px solid #392451;color:#988aa5;font-size:13px;line-height:2}
footer strong{color:#c17aff;font-size:21px}
footer a{color:#c17aff}
@media(max-width:600px){
h1{font-size:31px}
header{padding:15px 4%}
.logo{font-size:21px}
nav{gap:9px}
nav a{font-size:11px}
.container{padding:32px 5%}
.search button{padding:12px}
}
</style>
</head>
<body>

<header>
<div class="logo">STREAM<span>DEALS</span></div>
<nav>
<a href="#offres" data-i="offers">Offres</a>
<a href="#apropos" data-i="about">À propos</a>
<select id="lang" aria-label="Language">
<option value="fr">FR 🇫🇷</option>
<option value="en">EN 🇬🇧</option>
</select>
</nav>
</header>

<section class="hero">
<div class="tag">✦ STREAMING COMPARISON</div>
<h1 data-i="title">Trouvez votre prochain<br><span>abonnement idéal.</span></h1>
<p data-i="intro">Comparez les plateformes de streaming.<br>Découvrez les offres et choisissez intelligemment.</p>
<div class="search">
<input id="search" placeholder="Rechercher une plateforme...">
<button onclick="render()" data-i="searchBtn">Rechercher</button>
</div>
</section>

<section class="container" id="offres">
<h2 data-i="catalog">Explorez les plateformes</h2>
<p class="subtitle" data-i="subtitle">Comparez les services selon votre budget.</p>

<div class="filters">
<select id="category" onchange="render()">
<option value="all" data-i="all">Toutes catégories</option>
<option value="film" data-i="films">Films & Séries</option>
<option value="sport" data-i="sport">Sport</option>
</select>

<label for="maxPrice" data-i="budget">Budget maximum :</label>
<input id="maxPrice" type="number" min="0" placeholder="€/mois" value="30" oninput="render()">

<select id="sort" onchange="render()">
<option value="default" data-i="sort">Trier par</option>
<option value="asc" data-i="ascending">Prix croissant</option>
<option value="desc" data-i="descending">Prix décroissant</option>
<option value="popular" data-i="popular">Popularité</option>
<option value="rating" data-i="ratingSort">Meilleures notes</option>
</select>
</div>

<div class="grid" id="cards"></div>

<p class="note" data-i="disclaimer">
Prix indicatifs à vérifier auprès des plateformes officielles.
Les offres varient selon le pays et la formule.
</p>
</section>

<section class="container" id="apropos">
<div class="info">
<h2 data-i="why">Pourquoi STREAMDEALS ?</h2>
<p data-i="whyText">Comparez les abonnements, trouvez les offres adaptées à votre budget et accédez aux services officiels.</p>
</div>
</section>

<footer>
<strong>STREAMDEALS</strong><br>
<span data-i="slogan">Comparez mieux. Regardez plus.</span><br>
<a href="mailto:contact@streamdeals.example" data-i="contact">Nous contacter</a><br>
© 2026 STREAMDEALS
</footer>

<script>
const translations={
fr:{
offers:"Offres",about:"À propos",
title:'Trouvez votre prochain<br><span>abonnement idéal.</span>',
intro:"Comparez les plateformes de streaming.<br>Découvrez les offres et choisissez intelligemment.",
searchBtn:"Rechercher",
catalog:"Explorez les plateformes",
subtitle:"Comparez les services selon votre budget.",
all:"Toutes catégories",films:"Films & Séries",sport:"Sport",
budget:"Budget maximum :",sort:"Trier par",
ascending:"Prix croissant",descending:"Prix décroissant",
popular:"Popularité",ratingSort:"Meilleures notes",
disclaimer:"Prix indicatifs à vérifier auprès des plateformes officielles. Les offres varient selon le pays et la formule.",
why:"Pourquoi STREAMDEALS ?",
whyText:"Comparez les abonnements, trouvez les offres adaptées à votre budget et accédez aux services officiels.",
slogan:"Comparez mieux. Regardez plus.",contact:"Nous contacter",
month:"/ mois*",discover:"Découvrir les offres ↗",
film:"Films & Séries",sports:"Sport",
pop:"Indice de popularité indicatif",
reviews:"Avis utilisateurs non disponibles",
noResults:"Aucune plateforme trouvée.",
netflix:"Films, séries et productions originales.",
disney:"Disney, Marvel, Pixar et Star Wars.",
prime:"Films, séries et créations originales.",
canal:"Cinéma, séries et compétitions sportives selon la formule.",
bein:"Football et grandes compétitions sportives.",
apple:"Productions originales et séries exclusives."
},
en:{
offers:"Offers",about:"About",
title:'Find your next<br><span>perfect subscription.</span>',
intro:"Compare streaming platforms.<br>Discover offers and choose smarter.",
searchBtn:"Search",
catalog:"Explore streaming platforms",
subtitle:"Compare services according to your budget.",
all:"All categories",films:"Movies & Series",sport:"Sports",
budget:"Maximum budget:",sort:"Sort by",
ascending:"Price: low to high",descending:"Price: high to low",
popular:"Popularity",ratingSort:"Highest rated",
disclaimer:"Illustrative prices. Check official platforms for current prices. Offers vary by country and plan.",
why:"Why STREAMDEALS?",
whyText:"Compare subscriptions, find offers that fit your budget and access official services.",
slogan:"Compare smarter. Watch more.",contact:"Contact us",
month:"/ month*",discover:"Explore offers ↗",
film:"Movies & Series",sports:"Sports",
pop:"Indicative popularity index",
reviews:"User reviews unavailable",
noResults:"No platforms found.",
netflix:"Movies, series and original productions.",
disney:"Disney, Marvel, Pixar and Star Wars.",
prime:"Movies, series and original productions.",
canal:"Movies, series and sports depending on the plan.",
bein:"Football and major sports competitions.",
apple:"Original productions and exclusive series."
}
};

const services=[
{name:"NETFLIX",key:"netflix",category:"film",price:7.99,popularity:100,rating:null,official:"https://www.netflix.com/fr/"},
{name:"DISNEY+",key:"disney",category:"film",price:5.99,popularity:95,rating:null,official:"https://www.disneyplus.com/fr-fr"},
{name:"PRIME VIDEO",key:"prime",category:"film",price:6.99,popularity:90,rating:null,official:"https://www.primevideo.com/"},
{name:"CANAL+",key:"canal",category:"sport",price:19.99,popularity:85,rating:null,official:"https://www.canalplus.com/"},
{name:"beIN SPORTS",key:"bein",category:"sport",price:15,popularity:75,rating:null,official:"https://www.beinsports.com/fr-fr"},
{name:"APPLE TV",key:"apple",category:"film",price:9.99,popularity:70,rating:null,official:"https://tv.apple.com/fr"}
];

// Ajouter ici les URL affiliées réelles obtenues
// après acceptation par les programmes partenaires.
const affiliateLinks={
"NETFLIX":null,
"DISNEY+":null,
"PRIME VIDEO":null,
"CANAL+":null,
"beIN SPORTS":null,
"APPLE TV":null
};

let language=navigator.language.toLowerCase().startsWith("en")?"en":"fr";

function render(){
const t=translations[language];
const query=document.getElementById("search").value.toLowerCase().trim();
const category=document.getElementById("category").value;
const rawBudget=document.getElementById("maxPrice").value;
const max=rawBudget===""?Infinity:Number(rawBudget);
const sort=document.getElementById("sort").value;

let list=services.filter(s=>
(s.name.toLowerCase().includes(query)||
t[s.key].toLowerCase().includes(query))&&
(category==="all"||s.category===category)&&
s.price<=max
);

if(sort==="asc")list.sort((a,b)=>a.price-b.price);
if(sort==="desc")list.sort((a,b)=>b.price-a.price);
if(sort==="popular")list.sort((a,b)=>b.popularity-a.popularity);
if(sort==="rating")list.sort((a,b)=>(b.rating??-1)-(a.rating??-1));

document.getElementById("cards").innerHTML=list.length?
list.map(s=>{
const link=affiliateLinks[s.name]||s.official;
const popularity=s.popularity;
const rating=s.rating===null?t.reviews:"⭐ "+s.rating+"/5";

return `
<div class="card">
<div class="category">${s.category==="film"?t.film:t.sports}</div>
<div class="brand">${s.name}</div>
<p class="description">${t[s.key]}</p>
<div class="price">${s.price.toFixed(2)} € <small>${t.month}</small></div>
<div class="stats">
${t.pop}: ${popularity}/100<br>
${rating}
</div>
<a href="${link}" target="_blank" rel="noopener noreferrer">
${t.discover}
</a>
</div>`;
}).join(""):`<p class="empty">${t.noResults}</p>`;
}

function changeLanguage(){
language=document.getElementById("lang").value;
document.documentElement.lang=language;
const t=translations[language];

document.querySelectorAll("[data-i]").forEach(el=>{
const key=el.dataset.i;
if(t[key])el.innerHTML=t[key];
});

document.getElementById("search").placeholder=
language==="fr"?"Rechercher une plateforme...":"Search for a platform...";

document.getElementById("maxPrice").placeholder=
language==="fr"?"€/mois":"€/month";

render();
}

document.getElementById("lang").value=language;
document.getElementById("lang").addEventListener("change",changeLanguage);
document.getElementById("search").addEventListener("input",render);

changeLanguage();
</script>
</body>
</html>
