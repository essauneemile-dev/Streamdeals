
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090711">
<meta name="description" content="STREAMDEALS : comparez les abonnements streaming, trouvez les meilleurs prix et sauvegardez vos favoris.">
<title>STREAMDEALS | Comparateur Premium</title>

<style>
:root{
 --bg:#090711;--panel:#151020;--panel2:#21152f;
 --purple:#a855f7;--pink:#d946ef;--text:#fff;
 --muted:#b9adc8;--border:#39264e;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
 background:radial-gradient(ellipse at 50% -20%,#32134d 0%,var(--bg) 55%);
 color:var(--text);font-family:Arial,sans-serif;
 min-height:100vh;
}
button,input,select{font:inherit}
button{cursor:pointer}
header{
 position:sticky;top:0;z-index:10;
 display:flex;align-items:center;justify-content:space-between;
 flex-wrap:wrap;gap:15px;padding:17px 5%;
 background:#100b1beF;backdrop-filter:blur(15px);
 border-bottom:1px solid var(--border);
}
.logo{font-size:25px;font-weight:900;letter-spacing:1px}
.logo span{color:#c084fc}
nav{display:flex;align-items:center;gap:15px;flex-wrap:wrap}
nav a{color:white;text-decoration:none;font-size:13px}
select,input{
 background:#21162e;color:white;border:1px solid #674184;
 border-radius:9px;padding:12px;outline:none;
}
button{
 border:0;border-radius:10px;padding:12px 17px;
 color:white;background:linear-gradient(100deg,#8139c2,#bd58ed);
 font-weight:bold;
}
button:hover{filter:brightness(1.15)}
.hero{
 text-align:center;padding:85px 15px 70px;
 background:radial-gradient(ellipse at center top,#552779 0%,#21132f 45%,transparent 78%);
}
.tag{color:#d8a4ff;letter-spacing:3px;font-size:12px;margin-bottom:20px}
h1{font-size:clamp(34px,6vw,65px);line-height:1.13;margin-bottom:20px}
h1 span{background:linear-gradient(90deg,#d8a4ff,#f0abff);background-clip:text;color:transparent}
.hero p{color:#d0c3dc;line-height:1.8}
.search{
 display:flex;gap:10px;max-width:570px;margin:27px auto;
}
.search input{flex:1;min-width:0}
.container{max-width:1250px;margin:auto;padding:45px 5%}
h2{font-size:27px;margin-bottom:10px}
.subtitle{color:var(--muted);font-size:14px;line-height:1.7;margin-bottom:24px}
.toolbar{
 display:flex;flex-wrap:wrap;gap:12px;align-items:center;
 margin:22px 0;
}
.toolbar label{font-size:13px;color:#d4c5e1}
.toolbar input[type=number]{width:115px}
.toolbar select{min-width:145px}
.secondary{background:#30203e;border:1px solid #65417d}
.active{background:linear-gradient(100deg,#a855f7,#db55e8)}
.statsbar{
 display:flex;justify-content:space-between;gap:10px;
 flex-wrap:wrap;margin:15px 0 20px;color:#c7b5d8;font-size:13px;
}
.grid{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
 gap:20px;
}
.card{
 position:relative;overflow:hidden;
 background:linear-gradient(145deg,#241632,#110d19);
 border:1px solid var(--border);border-radius:18px;
 padding:23px;transition:.25s;
}
.card:hover{transform:translateY(-5px);border-color:#b86cf0;box-shadow:0 12px 35px #0007}
.cardtop{display:flex;justify-content:space-between;align-items:center;gap:10px}
.category{
 color:#d5a1ff;font-size:11px;letter-spacing:2px;
 text-transform:uppercase;
}
.heart{
 background:#382443;border:1px solid #70468b;
 border-radius:50%;width:43px;height:43px;padding:0;
 font-size:21px;color:#b9a7c7;
}
.heart.saved{color:#ff66b4;background:#4b203f}
.brand{font-size:22px;font-weight:900;margin:19px 0 12px}
.description{font-size:14px;color:var(--muted);line-height:1.7;min-height:48px}
.price{font-size:29px;font-weight:bold;color:#d09aff;margin:17px 0 5px}
.price small{font-size:12px;color:#b8a8c6;font-weight:normal}
.stats{font-size:12px;color:#c8b7d6;line-height:2;margin:13px 0}
.cardactions{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:12px}
.cardactions button{font-size:12px;padding:12px 8px}
.cardactions a{
 text-decoration:none;text-align:center;padding:12px 7px;
 border-radius:9px;background:linear-gradient(90deg,#8139c2,#b35bf5);
 color:white;font-weight:bold;font-size:12px;
}
.comparecheck{display:flex;align-items:center;gap:7px;color:#d8c8e5;font-size:12px;margin-top:15px}
.comparecheck input{accent-color:#b65cff}
.empty{
 grid-column:1/-1;text-align:center;padding:40px 15px;
 background:var(--panel);border-radius:15px;color:var(--muted);
}
.info{
 background:linear-gradient(120deg,#241632,#151020);
 border:1px solid var(--border);border-radius:18px;
 padding:35px;text-align:center;
}
.info p{color:var(--muted);line-height:1.8;margin-top:12px}
.comparebox{
 display:none;background:#21152f;border:1px solid #9b55c8;
 border-radius:15px;padding:22px;margin-top:25px;
}
.comparebox.show{display:block}
.comparebox h3{margin-bottom:12px}
.compareitems{display:flex;gap:10px;flex-wrap:wrap}
.compareitems span{background:#382448;padding:9px 13px;border-radius:8px;font-size:13px}
footer{
 text-align:center;padding:40px 15px;border-top:1px solid var(--border);
 color:#a99bb8;font-size:13px;line-height:2;
}
footer strong{font-size:22px;color:#c17aff}
.note{font-size:11px;color:#91849e;margin-top:20px;line-height:1.7}
@media(max-width:600px){
 header{padding:14px 4%}
 nav{gap:9px}
 nav a{font-size:11px}
 .hero{padding:65px 15px 45px}
 .search{flex-direction:column}
 .container{padding:32px 4%}
 .toolbar>*{flex:1}
 .card{padding:19px}
}
</style>
</head>

<body>
<header>
 <div class="logo">STREAM<span>DEALS</span></div>
 <nav>
  <a href="#offres" data-fr="Offres" data-en="Offers">Offres</a>
  <a href="#favoris" data-fr="Favoris" data-en="Favorites">Favoris</a>
  <a href="#apropos" data-fr="À propos" data-en="About">À propos</a>
  <select id="lang" aria-label="Langue">
   <option value="fr">FR 🇫🇷</option>
   <option value="en">EN 🇬🇧</option>
  </select>
 </nav>
</header>

<section class="hero">
 <div class="tag">✦ SMART STREAMING COMPARISON ✦</div>
 <h1 id="heroTitle">Trouvez votre prochain<br><span>abonnement idéal.</span></h1>
 <p id="heroText">Comparez les plateformes de streaming.<br>Découvrez les offres et choisissez intelligemment.</p>
 <div class="search">
  <input id="search" type="search" placeholder="Rechercher une plateforme..." aria-label="Rechercher">
  <button id="searchBtn">Rechercher</button>
 </div>
</section>

<main>
<section class="container" id="offres">
 <h2 data-fr="Explorez les plateformes" data-en="Explore platforms">Explorez les plateformes</h2>
 <p class="subtitle" data-fr="Comparez les services selon votre budget et vos préférences." data-en="Compare services according to your budget and preferences.">
 Comparez les services selon votre budget et vos préférences.
 </p>

 <div class="toolbar">
  <select id="category" aria-label="Catégorie">
   <option value="all">Toutes catégories</option>
   <option value="film">Films & Séries</option>
   <option value="sport">Sport</option>
  </select>

  <label for="maxPrice" id="budgetLabel">Budget maximum :</label>
  <input type="number" id="maxPrice" min="0" step="0.50" placeholder="€/mois">

  <select id="sort" aria-label="Trier">
   <option value="default">Tri recommandé</option>
   <option value="asc">Prix croissant</option>
   <option value="desc">Prix décroissant</option>
   <option value="popular">Popularité</option>
   <option value="rating">Meilleures notes</option>
  </select>

  <select id="period" aria-label="Période de prix">
   <option value="month">Prix mensuel</option>
   <option value="year">Estimation annuelle</option>
  </select>

  <button id="favoritesOnly" class="secondary">♡ Mes favoris</button>
  <button id="reset" class="secondary">Réinitialiser</button>
 </div>

 <div class="statsbar">
  <span id="resultCount">6 plateformes</span>
  <span id="favoriteCount">0 favori</span>
 </div>

 <div class="grid" id="cards"></div>

 <p class="note" id="disclaimer">
 * Prix indicatifs à vérifier auprès des plateformes officielles.
 Les offres varient selon le pays et la formule. Le prix annuel est une estimation calculée sur 12 mois, sans remise supposée.
 </p>

 <div class="comparebox" id="compareBox">
  <h3 id="compareTitle">Comparaison sélectionnée</h3>
  <div class="compareitems" id="compareItems"></div>
  <p class="note">Les prix affichés sont indicatifs et peuvent changer selon les offres.</p>
 </div>
</section>

<section class="container" id="favoris">
 <div class="info">
  <h2 data-fr="⭐ Votre espace favoris" data-en="⭐ Your favorites">⭐ Votre espace favoris</h2>
  <p id="favoriteMessage">Ajoutez un cœur aux plateformes pour les retrouver ici. Vos choix sont conservés sur cet appareil.</p>
  <button id="showFavorites">Afficher mes favoris</button>
 </div>
</section>

<section class="container" id="apropos">
 <div class="info">
  <h2 data-fr="Pourquoi STREAMDEALS ?" data-en="Why STREAMDEALS?">Pourquoi STREAMDEALS ?</h2>
  <p data-fr="Comparez les abonnements, trouvez les offres adaptées à votre budget et accédez aux services officiels." data-en="Compare subscriptions, find offers that fit your budget and access official services.">
  Comparez les abonnements, trouvez les offres adaptées à votre budget et accédez aux services officiels.
  </p>
  <p><strong>Comparez mieux. Regardez plus.</strong></p>
 </div>
</section>
</main>

<footer>
 <strong>STREAMDEALS</strong><br>
 Comparez mieux. Regardez plus.<br>
 Contact : contact@streamdeals.example<br>
 © 2026 STREAMDEALS
 <p class="note">STREAMDEALS est un comparateur indépendant. Les marques citées appartiennent à leurs propriétaires respectifs.</p>
</footer>

<script>
const translations={
 fr:{
  all:"Toutes catégories",film:"Films & Séries",sport:"Sport",
  month:"Prix mensuel",year:"Estimation annuelle",
  budget:"Budget maximum :",search:"Rechercher",
  favorites:"♡ Mes favoris",allFavorites:"Afficher toutes les plateformes",
  noResults:"Aucune plateforme trouvée.",
  noFavorites:"Aucun favori pour le moment. Cliquez sur un cœur pour sauvegarder une plateforme.",
  selected:"plateformes sélectionnées",favorite:"favori",
  compare:"Comparaison sélectionnée",reset:"Réinitialiser",
  monthUnit:"/ mois*",yearUnit:"/ an*",
  discover:"Visiter le site officiel ↗",
  compareCheck:"Ajouter à la comparaison",
  popularity:"Popularité indicative",
  rating:"Avis utilisateurs non disponibles",
  descriptions:{
   netflix:"Films, séries et productions originales.",
   disney:"Disney, Marvel, Pixar et Star Wars.",
   prime:"Films, séries et créations originales.",
   canal:"Cinéma, séries et compétitions sportives selon la formule.",
   bein:"Football et grandes compétitions sportives.",
   apple:"Productions originales et séries exclusives."
  }
 },
 en:{
  all:"All categories",film:"Movies & Series",sport:"Sports",
  month:"Monthly price",year:"Annual estimate",
  budget:"Maximum budget:",search:"Search",
  favorites:"♡ My favorites",allFavorites:"Show all platforms",
  noResults:"No platform found.",
  noFavorites:"No favorites yet. Click a heart to save a platform.",
  selected:"platforms selected",favorite:"favorite",
  compare:"Selected comparison",reset:"Reset",
  monthUnit:"/ month*",yearUnit:"/ year*",
  discover:"Visit official website ↗",
  compareCheck:"Add to comparison",
  popularity:"Indicative popularity",
  rating:"User reviews unavailable",
  descriptions:{
   netflix:"Movies, series and original productions.",
   disney:"Disney, Marvel, Pixar and Star Wars.",
   prime:"Movies, series and original productions.",
   canal:"Movies, series and sports depending on the plan.",
   bein:"Football and major sports competitions.",
   apple:"Original productions and exclusive series."
  }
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

// Liens affiliés à ajouter uniquement après acceptation officielle.
const affiliateLinks={
 "NETFLIX":null,"DISNEY+":null,"PRIME VIDEO":null,
 "CANAL+":null,"beIN SPORTS":null,"APPLE TV":null
};

let language="fr";
let showOnlyFavorites=false;
let selectedForCompare=[];
let favorites=[];

try{
 favorites=JSON.parse(localStorage.getItem("streamdeals-favorites")||"[]");
 if(!Array.isArray(favorites))favorites=[];
}catch(e){favorites=[]}

const $=id=>document.getElementById(id);
const t=()=>translations[language];

function saveFavorites(){
 try{localStorage.setItem("streamdeals-favorites",JSON.stringify(favorites))}
 catch(e){alert("Le navigateur ne permet pas de sauvegarder les favoris.")}
}

function render(){
 const query=$("search").value.toLowerCase().trim();
 const category=$("category").value;
 const budget=$("maxPrice").value;
 const max=budget===""?Infinity:Number(budget);
 const sort=$("sort").value;
 const period=$("period").value;

 let list=services.filter(s=>{
  const matchesSearch=s.name.toLowerCase().includes(query)||
   t().descriptions[s.key].toLowerCase().includes(query);
  const matchesCategory=category==="all"||s.category===category;
  const matchesBudget=s.price<=max;
  const matchesFavorite=!showOnlyFavorites||favorites.includes(s.name);
  return matchesSearch&&matchesCategory&&matchesBudget&&matchesFavorite;
 });

 if(sort==="asc")list.sort((a,b)=>a.price-b.price);
 if(sort==="desc")list.sort((a,b)=>b.price-a.price);
 if(sort==="popular")list.sort((a,b)=>b.popularity-a.popularity);
 if(sort==="rating")list.sort((a,b)=>(b.rating??-1)-(a.rating??-1));

 $("resultCount").textContent=list.length+" plateforme(s)";
 $("favoriteCount").textContent=favorites.length+" "+t().favorite;

 $("cards").innerHTML=list.length?list.map(s=>{
  const saved=favorites.includes(s.name);
  const checked=selectedForCompare.includes(s.name);
  const price=period==="year"?s.price*12:s.price;
  const unit=period==="year"?t().yearUnit:t().monthUnit;
  const link=affiliateLinks[s.name]||s.official;

  return `
  <article class="card">
   <div class="cardtop">
    <span class="category">${s.category==="film"?t().film:t().sport}</span>
    <button class="heart ${saved?"saved":""}" data-favorite="${s.name}" aria-label="Ajouter ${s.name} aux favoris">${saved?"♥":"♡"}</button>
   </div>
   <div class="brand">${s.name}</div>
   <p class="description">${t().descriptions[s.key]}</p>
   <div class="price">${price.toFixed(2)} € <small>${unit}</small></div>
   <div class="stats">
    ${t().popularity} : ${s.popularity}/100<br>
    ${s.rating===null?t().rating:"⭐ "+s.rating+"/5"}
   </div>
   <div class="cardactions">
    <a href="${link}" target="_blank" rel="noopener noreferrer">${t().discover}</a>
    <button class="secondary" data-favorite="${s.name}">${saved?"♥ Favori":"♡ Favori"}</button>
   </div>
   <label class="comparecheck">
    <input type="checkbox" data-compare="${s.name}" ${checked?"checked":""}>
    ${t().compareCheck}
   </label>
  </article>`;
 }).join(""):`<div class="empty">${showOnlyFavorites?t().noFavorites:t().noResults}</div>`;

 updateComparison();
}

function updateComparison(){
 const box=$("compareBox");
 const items=$("compareItems");
 if(selectedForCompare.length===0){
  box.classList.remove("show");
  return;
 }
 box.classList.add("show");
 $("compareTitle").textContent=t().compare+" ("+selectedForCompare.length+"/3)";
 items.innerHTML=selectedForCompare.map(name=>{
  const s=services.find(x=>x.name===name);
  return `<span><strong>${s.name}</strong> — ${s.price.toFixed(2)} €/mois</span>`;
 }).join("");
}

$("cards").addEventListener("click",e=>{
 const button=e.target.closest("[data-favorite]");
 if(!button)return;
 const name=button.dataset.favorite;
 if(favorites.includes(name)){
  favorites=favorites.filter(x=>x!==name);
 }else{
  favorites.push(name);
 }
 saveFavorites();
 render();
});

$("cards").addEventListener("change",e=>{
 const checkbox=e.target.closest("[data-compare]");
 if(!checkbox)return;
 const name=checkbox.dataset.compare;
 if(checkbox.checked){
  if(selectedForCompare.length>=3){
   checkbox.checked=false;
   alert("Tu peux comparer au maximum 3 plateformes.");
   return;
  }
  selectedForCompare.push(name);
 }else{
  selectedForCompare=selectedForCompare.filter(x=>x!==name);
 }
 updateComparison();
});

["search","category","maxPrice","sort","period"].forEach(id=>{
 $(id).addEventListener("input",render);
 $(id).addEventListener("change",render);
});

$("favoritesOnly").addEventListener("click",()=>{
 showOnlyFavorites=!showOnlyFavorites;
 $("favoritesOnly").classList.toggle("active",showOnlyFavorites);
 render();
});

$("showFavorites").addEventListener("click",()=>{
 showOnlyFavorites=true;
 $("favoritesOnly").classList.add("active");
 $("offres").scrollIntoView({behavior:"smooth"});
 render();
});

$("reset").addEventListener("click",()=>{
 $("search").value="";
 $("category").value="all";
 $("maxPrice").value="";
 $("sort").value="default";
 $("period").value="month";
 showOnlyFavorites=false;
 $("favoritesOnly").classList.remove("active");
 selectedForCompare=[];
 render();
});

$("searchBtn").addEventListener("click",render);

$("lang").addEventListener("change",()=>{
 language=$("lang").value;
 document.documentElement.lang=language;
 const tr=t();
 document.querySelectorAll("[data-fr]").forEach(el=>{
  el.textContent=el.dataset[language];
 });
 $("search").placeholder=language==="fr"?
 "Rechercher une plateforme...":"Search for a platform...";
 $("searchBtn").textContent=tr.search;
 $("budgetLabel").textContent=tr.budget;
 $("category").options[0].text=tr.all;
 $("category").options[1].text=tr.film;
 $("category").options[2].text=tr.sport;
 $("period").options[0].text=tr.month;
 $("period").options[1].text=tr.year;
 $("favoritesOnly").textContent=tr.favorites;
 $("reset").textContent=tr.reset;
 $("showFavorites").textContent=tr.allFavorites;
 render();
});

render();
</script>
</body>
</html>
