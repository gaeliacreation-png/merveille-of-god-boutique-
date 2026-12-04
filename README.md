# merveille-of-god-boutique-<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Merveille of God Boutique</title>
<style>
:root{--ciel:#00BFFF;--ciel-clair:#87CEEB;--bleu:#0099cc;--or:#FFD700;--or-fonce:#FFA500;--fond:#f5faff;--texte:#1d2b36;--gris:#6b7c88;--vert:#25D366}
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
body{background:var(--fond);color:var(--texte);padding-bottom:90px}
header{background:linear-gradient(135deg,var(--ciel-clair),var(--ciel));color:#fff;padding:18px 16px 20px;border-bottom:5px solid var(--or)}
.marque{display:flex;gap:14px;align-items:center;max-width:900px;margin:auto}
.logo{width:56px;height:56px;border-radius:14px;background:rgba(255,255,255,.25);display:grid;place-items:center;font-size:30px;flex:none}
.marque h1{font-size:24px}
.marque p{font-size:14px;opacity:.95;margin-top:2px}
.infos{display:flex;flex-wrap:wrap;gap:8px;max-width:900px;margin:14px auto 0}
.infos span{background:rgba(255,255,255,.25);padding:6px 12px;border-radius:20px;font-size:13px}
.recherche{max-width:900px;margin:14px auto 0}
.recherche input{width:100%;border:0;border-radius:14px;padding:14px 16px;font-size:16px;color:var(--texte)}
.recherche input:focus-visible,select:focus-visible,button:focus-visible,.chip:focus-visible{outline:3px solid var(--or);outline-offset:2px}
.categories{display:flex;gap:8px;overflow-x:auto;padding:14px 16px;background:#fff;border-bottom:1px solid #dcecf5;scrollbar-width:none}
.categories::-webkit-scrollbar{display:none}
.chip{flex:none;border:1px solid #cfe6f3;background:#fff;color:var(--texte);padding:10px 18px;border-radius:22px;font-size:15px;cursor:pointer}
.chip.actif{background:var(--bleu);border-color:var(--bleu);color:#fff;font-weight:bold}
main{max-width:900px;margin:auto;padding:16px}
.grille{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
@media(min-width:700px){.grille{grid-template-columns:repeat(3,1fr);gap:16px}}
.carte{background:#fff;border:1px solid #dcecf5;border-top:4px solid var(--or);border-radius:16px;overflow:hidden;display:flex;flex-direction:column;position:relative}
.visuel{aspect-ratio:1/1;background:#eaf6ff;display:grid;place-items:center;font-size:56px;overflow:hidden}
.visuel img{width:100%;height:100%;object-fit:cover}
.pastille{position:absolute;top:10px;left:10px;font-size:12px;font-weight:bold;padding:5px 10px;border-radius:14px;color:#fff;background:var(--bleu)}
.pastille.epuise{background:#6b7c88}
.corps{padding:12px;display:flex;flex-direction:column;gap:6px;flex:1}
.corps h2{font-size:16px}
.corps .desc{font-size:13.5px;color:var(--gris);line-height:1.35;flex:1}
.prix{font-size:18px;font-weight:bold;min-height:24px}
select{width:100%;padding:10px;border:1px solid #cfe6f3;border-radius:10px;font-size:15px;background:#fff;color:var(--texte)}
.ajout{border:0;border-radius:12px;padding:12px;font-size:15px;font-weight:bold;cursor:pointer;background:var(--bleu);color:#fff}
.ajout.or{background:linear-gradient(135deg,var(--or),var(--or-fonce));color:#333}
.ajout:disabled{background:#cfd8de;color:#8a98a2;cursor:not-allowed}
.vide{text-align:center;color:var(--gris);padding:40px 10px;grid-column:1/-1}
.panier-bouton{position:fixed;left:16px;right:16px;bottom:16px;max-width:600px;margin:auto;background:var(--bleu);color:#fff;border:0;border-radius:30px;padding:15px 20px;font-size:16px;font-weight:bold;display:none;justify-content:space-between;cursor:pointer;box-shadow:0 6px 18px rgba(0,153,204,.4);z-index:5}
.panier-bouton.visible{display:flex}
.fond{position:fixed;inset:0;background:rgba(0,0,0,.45);display:none;z-index:10}
.fond.ouvert{display:block}
.tiroir{position:absolute;left:0;right:0;bottom:0;max-width:600px;margin:auto;background:#fff;border-radius:20px 20px 0 0;padding:18px 16px 20px;max-height:80vh;overflow:auto}
.tiroir h3{font-size:19px;margin-bottom:12px;color:var(--bleu)}
.ligne{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid #e6f1f8}
.ligne .nom{flex:1;font-size:15px}
.ligne .nom small{display:block;color:var(--gris);font-size:13px}
.qte{display:flex;align-items:center;gap:8px}
.qte button{width:32px;height:32px;border-radius:50%;border:1px solid #cfe6f3;background:#fff;font-size:18px;cursor:pointer}
.total{display:flex;justify-content:space-between;font-weight:bold;font-size:18px;margin:14px 0}
.commander{display:block;width:100%;background:var(--vert);color:#fff;text-align:center;padding:15px;border-radius:30px;text-decoration:none;font-weight:bold;font-size:16px}
.fermer{display:block;margin:12px auto 0;background:none;border:0;color:var(--gris);font-size:15px;cursor:pointer;padding:8px}
footer{text-align:center;padding:10px 16px 20px;color:#7d8d98;font-size:13px}
</style>
</head>
<body>
<header>
<div class="marque">
<div class="logo" aria-hidden="true">✨</div>
<div>
<h1>Merveille of God Boutique</h1>
<p>Parfums, savons, beauté &amp; accessoires</p>
</div>
</div>
<div class="infos">
<span id="statut">Horaires</span>
<span>🛵 Livraison Porto-Novo</span>
</div>
<div class="recherche"><input id="recherche" type="search" placeholder="Rechercher un produit…" aria-label="Rechercher un produit"></div>
</header>

<nav class="categories" id="categories" aria-label="Catégories"></nav>
<main><div class="grille" id="grille"></div></main>
<footer>Merveille of God Boutique · WhatsApp : +229 01 97 67 45 32<br>© 2026 – Tous droits réservés</footer>

<button class="panier-bouton" id="panierBouton" type="button"><span id="panierNb">0 article</span><span id="panierTotal">0 F</span></button>

<div class="fond" id="fond">
<div class="tiroir" role="dialog" aria-label="Mon panier">
<h3>Mon panier</h3>
<div id="lignes"></div>
<div class="total"><span>Total</span><span id="total">0 F</span></div>
<a class="commander" id="commander" href="#" target="_blank" rel="noopener">Commander sur WhatsApp</a>
<button class="fermer" id="fermer" type="button">Continuer mes achats</button>
</div>
</div>

<script>
var NUMERO = "2290197674532";
var OUVERTURE = 8;
var FERMETURE = 21;
var PRODUITS = [
 {id:1,nom:"Parfum Saint-Michel",cat:"Parfums",emoji:"🧴",img:"parfum.jpg",desc:"Parfum de qualité, plusieurs tailles disponibles.",opts:[["1L",6000],["1/2L",3000],["1/4L",1500],["1/8L",750]]},
 {id:2,nom:"Savon liquide",cat:"Savons",emoji:"🧼",img:"savon-liquide.jpg",desc:"Propre, doux et parfumé pour toute la famille.",opts:[["1L",2000],["1/2L",1000]]},
 {id:3,nom:"Savon de beauté",cat:"Savons",emoji:"🧼",img:"savon-beaute.jpg",desc:"Pour une peau douce et éclatante.",opts:[["1 000 F",1000],["2 000 F",2000],["5 000 F",5000]]},
 {id:4,nom:"Vinaigre",cat:"Entretien",emoji:"🫙",img:"vinaigre.jpg",desc:"Vinaigre de qualité.",opts:[["1L",500],["1/2L",200]]},
 {id:5,nom:"Zoro",cat:"Entretien",emoji:"✨",img:"zoro.jpg",desc:"Zoro petit et grand modèle.",opts:[["Petit",100],["Grand",500]]},
 {id:6,nom:"Collier",cat:"Accessoires",emoji:"💎",img:"collier.jpg",desc:"Beau collier."},
 {id:7,nom:"Montre",cat:"Accessoires",emoji:"⌚",img:"montre.jpg",desc:"Belle montre."},
 {id:8,nom:"Porte-clés en résine",cat:"Accessoires",emoji:"🔑",img:"porte-cle.jpg",desc:"Porte-clés en résine fait avec amour."}
];
var CATS = ["Tout","Parfums","Savons","Entretien","Accessoires"];
var cat = "Tout", panier = [];
var $ = function(id){return document.getElementById(id)};
function F(n){return n.toLocaleString("fr-FR").replace(/\u202f/g," ")+" F"}
function wa(txt){return "https://wa.me/"+NUMERO+"?text="+encodeURIComponent(txt)}
function statut(){
  var h = new Date().getHours(), ouvert = h>=OUVERTURE && h<FERMETURE;
  $("statut").textContent = (ouvert?"🟢 Ouvert":"🔴 Fermé")+" : "+OUVERTURE+" h – "+FERMETURE+" h";
}
function chips(){
  $("categories").innerHTML = CATS.map(function(c){
    return '<button type="button" class="chip'+(c===cat?' actif':'')+'" data-c="'+c+'">'+c+'</button>';
  }).join("");
}
function grille(){
  var q = $("recherche").value.trim().toLowerCase();
  var liste = PRODUITS.filter(function(p){
    return (cat==="Tout"||p.cat===cat) && (!q || (p.nom+" "+p.desc).toLowerCase().indexOf(q)>-1);
  });
  if(!liste.length){ $("grille").innerHTML='<p class="vide">Aucun produit trouvé.</p>'; return; }
  $("grille").innerHTML = liste.map(function(p){
    var badge = p.epuise ? '<span class="pastille epuise">Épuisé</span>' : (p.promo ? '<span class="pastille">'+p.promo+'</span>' : '');
    var prix = p.opts ? F(p.opts[0][1]) : 'Prix sur WhatsApp';
    var select = p.opts ? '<select aria-label="Choisir une taille" data-s="'+p.id+'">'+p.opts.map(function(o,i){return '<option value="'+i+'">'+o[0]+' – '+F(o[1])+'</option>'}).join("")+'</select>' : '';
    var bouton = p.epuise ? '<button class="ajout" disabled type="button">Épuisé</button>'
      : p.opts ? '<button class="ajout" type="button" data-a="'+p.id+'">Ajouter au panier</button>'
      : '<a class="ajout or" style="text-align:center;text-decoration:none" target="_blank" rel="noopener" href="'+wa("Bonjour, je veux le prix de : "+p.nom)+'">Demander le prix</a>';
    return '<article class="carte">'+badge+
      '<div class="visuel"><img src="'+p.img+'" alt="'+p.nom+'" loading="lazy" onerror="this.parentNode.textContent=\''+p.emoji+'\'"></div>'+
      '<div class="corps"><h2>'+p.nom+'</h2><p class="desc">'+p.desc+'</p><div class="prix" data-p="'+p.id+'">'+prix+'</div>'+select+bouton+'</div></article>';
  }).join("");
}
function majPanier(){
  var nb = panier.reduce(function(s,l){return s+l.q},0);
  var tot = panier.reduce(function(s,l){return s+l.q*l.p},0);
  $("panierNb").textContent = nb+" article"+(nb>1?"s":"");
  $("panierTotal").textContent = F(tot);
  $("panierBouton").classList.toggle("visible",nb>0);
  $("total").textContent = F(tot);
  $("lignes").innerHTML = panier.map(function(l,i){
    return '<div class="ligne"><div class="nom">'+l.nom+'<small>'+l.o+' · '+F(l.p)+'</small></div>'+
      '<div class="qte"><button type="button" data-m="'+i+'" aria-label="Retirer un">−</button><span>'+l.q+'</span><button type="button" data-pl="'+i+'" aria-label="Ajouter un">+</button></div></div>';
  }).join("") || '<p class="vide">Ton panier est vide.</p>';
  var msg = "Bonjour, je veux commander :\n"+panier.map(function(l){return "- "+l.q+" × "+l.nom+" ("+l.o+") = "+F(l.q*l.p)}).join("\n")+"\nTotal : "+F(tot);
  $("commander").href = wa(msg);
  if(!nb) $("fond").classList.remove("ouvert");
}
document.addEventListener("click",function(e){
  var t = e.target.closest("[data-c],[data-a],[data-m],[data-pl]");
  if(e.target.closest("#panierBouton")){ $("fond").classList.add("ouvert"); return; }
  if(e.target.id==="fond"||e.target.id==="fermer"){ $("fond").classList.remove("ouvert"); return; }
  if(!t) return;
  if(t.dataset.c){ cat = t.dataset.c; chips(); grille(); return; }
  if(t.dataset.a){
    var p = PRODUITS.filter(function(x){return x.id==t.dataset.a})[0];
    var i = document.querySelector('[data-s="'+p.id+'"]').value, o = p.opts[i];
    var l = panier.filter(function(x){return x.id===p.id&&x.o===o[0]})[0];
    if(l) l.q++; else panier.push({id:p.id,nom:p.nom,o:o[0],p:o[1],q:1});
    t.textContent="Ajouté ✓"; setTimeout(function(){t.textContent="Ajouter au panier"},900);
    majPanier(); return;
  }
  if(t.dataset.pl){ panier[t.dataset.pl].q++; majPanier(); return; }
  if(t.dataset.m){ var k=t.dataset.m; panier[k].q--; if(panier[k].q<1) panier.splice(k,1); majPanier(); }
});
document.addEventListener("change",function(e){
  var id = e.target.dataset && e.target.dataset.s; if(!id) return;
  var p = PRODUITS.filter(function(x){return x.id==id})[0];
  document.querySelector('[data-p="'+id+'"]').textContent = F(p.opts[e.target.value][1]);
});
$("recherche").addEventListener("input",grille);
statut(); chips(); grille(); majPanier();
</script>
</body>
</html>
