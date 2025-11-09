<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>SIGUI CONSULTING – Recrutement hôtellerie / restauration</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
:root{--blue:#003366;--grey:#f5f5f5;--red:#d63031}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--grey);color:#222}
header{background:var(--blue);color:#fff;padding:20px;text-align:center}
header img{height:60px;margin-bottom:10px}
nav{background:#fff;padding:10px;box-shadow:0 2px 4px rgba(0,0,0,.1);text-align:center}
nav button{margin:5px;padding:8px 14px;border:none;background:var(--blue);color:#fff;border-radius:4px;cursor:pointer}
nav button:hover{filter:brightness(1.2)}
.container{max-width:900px;margin:20px auto;padding:10px}
.card{background:#fff;padding:15px;margin:10px 0;border-radius:8px;box-shadow:0 2px 4px rgba(0,0,0,.1)}
input,select{padding:8px;margin:5px 0;width:100%;box-sizing:border-box}
button{width:100%;padding:10px;border:none;border-radius:4px;background:var(--blue);color:#fff;font-size:16px;cursor:pointer}
button:hover{filter:brightness(1.2)}
.hidden{display:none}
a.btn{display:inline-block;margin:5px 0;padding:10px 14px;background:var(--blue);color:#fff;text-decoration:none;border-radius:4px;text-align:center}
a.btn:hover{filter:brightness(1.2)}
h3{margin-top:0}
</style>
</head>
<body>

<header>
  <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAABaCAYAAABaqP+sAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAW6SURBVHhe7Z1NjtswDIafAgvkBHaSW+QGec29oN4BEidwAjuJncROYidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidxAidx
</header>

<nav id="nav" class="hidden">
  <button onclick="aff('accueil')">Accueil</button>
  <button onclick="aff('candidat')">Déposer ma candidature</button>
  <button onclick="aff('recruteur')">Consulter les profils</button>
  <button onclick="aff('admin')">Admin</button>
  <button onclick="logout()">Déconnexion</button>
</nav>

<div class="container">

  <!-- 1. ACCUEIL -->
  <section id="accueil">
    <h2>Bienvenue sur la plateforme de recrutement dédiée aux métiers de l'hôtellerie et de la restauration.</h2>
    <p>Accédez aux profils disponibles ou déposez votre candidature en quelques clics.</p>
    <div class="card">
      <h3>Accès rapide</h3>
      <input type="email" id="emailInput" placeholder="Votre adresse e-mail (facultatif)">
      <button onclick="login()">Accéder</button>
      <hr>
      <button class="btn-secondary" onclick="login(false)">Accéder sans e-mail</button>
    </div>
  </section>

  <!-- 2. CANDIDAT -->
  <section id="candidat" class="hidden">
    <h2>Déposer ma candidature</h2>
    <p>Vous allez être redirigé vers notre WhatsApp afin de recueillir vos informations.</p>
    <a class="btn" id="lienCandidat" href="#">👉 Aller sur WhatsApp</a>
  </section>

  <!-- 3. RECRUTEUR -->
  <section id="recruteur" class="hidden">
    <h2>Consulter les profils</h2>
    <button onclick="aff('hebergement')">Hébergement</button>
    <button onclick="aff('restauration')">Restauration</button>
  </section>

  <!-- 4. HEBERGEMENT -->
  <section id="hebergement" class="hidden">
    <h2>Métiers - Hébergement</h2>
    <div id="listeHebergement"></div>
    <button onclick="aff('recruteur')">Retour</button>
  </section>

  <!-- 5. RESTAURATION -->
  <section id="restauration" class="hidden">
    <h2>Métiers - Restauration</h2>
    <div id="listeRestauration"></div>
    <button onclick="aff('recruteur')">Retour</button>
  </section>

  <!-- 6. LISTE PROFILS PAR METIER -->
  <section id="profils" class="hidden">
    <h2 id="titreProfils"></h2>
    <div id="listeProfils"></div>
    <button onclick="aff('recruteur')">Retour</button>
  </section>

  <!-- 7. ADMIN -->
  <section id="admin" class="hidden">
    <h2>Dashboard administrateur</h2>
    <button onclick="logout()">Déconnexion</button>

    <h3>Ajouter / Modifier un candidat</h3>
    <form id="formCandidat">
      <input type="hidden" id="idEdit">
      <input id="nom" placeholder="Nom" required>
      <input id="prenom" placeholder="Prénom" required>
      <input id="age" type="number" placeholder="Âge" required>
      <input id="metier" placeholder="Métier" required>
      <select id="cat">
        <option>Hébergement</option>
        <option>Restauration</option>
      </select>
      <input id="experience" placeholder="Expérience" required>
      <input id="ville" placeholder="Ville" required>
      <input id="contact" placeholder="Téléphone (non visible publiquement)" required>
      <button type="submit">Enregistrer</button>
    </form>

    <h3>Liste des candidats</h3>
    <div id="listeAdmin"></div>
  </section>

</div>

<script>
/********************************************************************
 *  CONFIG RAPIDE - MODIFIEZ SEULEMENT LES 2 NUMEROS CI-DESSOUS
 *******************************************************************/
const WHATSAPP_CANDIDAT = '223XXXXXXXX';   // ← numéro WhatsApp « candidats »
const WHATSAPP_DRH     = '223YYYYYYYY';   // ← numéro WhatsApp « recruteurs »
const ADMIN_EMAIL      = 'mamadouatt1992@yahoo.com';
const ADMIN_MDP        = 'Sigui2025!';

/********************************************************************
 *  DONNEES (localStorage) - Métier & fake seed
 *******************************************************************/
const metiers = {
  hebergement: ['Réceptionniste','Chef-réceptionniste','Gouvernant(e)','Femme de chambre','Agent d’entretien','Roomier','Agent de blanchisserie','Lingère'],
  restauration:['Serveur','Maître d’hôtel','Barman','Mixologue','Plongeur','Caissier']
};
function seed(){
  if(!localStorage.getItem('candidats')){
    const fake = [
      {id:1,nom:'TRAORE',prenom:'Moussa',age:26,metier:'Serveur',cat:'Restauration',experience:'3 ans',ville:'Bamako',contact:'76777777'},
      {id:2,nom:'COULIBALY',prenom:'Awa',age:30,metier:'Femme de chambre',cat:'Hébergement',experience:'5 ans',ville:'Ségou',contact:'76771111'}
    ];
    localStorage.setItem('candidats', JSON.stringify(fake));
  }
}
seed();

/********************************************************************
 *  NAVIGATION
 *******************************************************************/
function aff(id){
  document.querySelectorAll('section').forEach(s=>s.classList.add('hidden'));
  document.getElementById(id).classList.remove('hidden');
  if(id==='hebergement') listeMetiers('hebergement');
  if(id==='restauration') listeMetiers('restauration');
  if(id==='admin') loadAdmin();
}
function logout(){
  localStorage.removeItem('user'); 
  localStorage.removeItem('admin');
  location.reload();
}

/********************************************************************
 *  LOGIN
 *******************************************************************/
function login(withMail=true){
  const email = document.getElementById('emailInput').value.trim();
  if(withMail && email === ADMIN_EMAIL){
    const mdp = prompt('Mot de passe admin :');
    if(mdp === ADMIN_MDP){
      localStorage.setItem('admin','1');
      localStorage.setItem('user','admin');
      showConnected();
      aff('admin');
      return;
    }else{alert('Mot de passe incorrect'); return;}
  }
  localStorage.setItem('user','visiteur');
  showConnected();
  aff('candidat');
}
function showConnected(){
  document.getElementById('nav').classList.remove('hidden');
  document.getElementById('accueil').classList.add('hidden');
  document.getElementById('lienCandidat').href = `https://wa.me/${WHATSAPP_CANDIDAT}?text=Bonjour,%20je%20souhaite%20déposer%20ma%20candidature.`;
}

/********************************************************************
 *  LISTES METIERS
 *******************************************************************/
function listeMetiers(cat){
  const arr = metiers[cat];
  const div = document.getElementById(cat==='hebergement'?'listeHebergement':'listeRestauration');
  div.innerHTML = arr.map(m=>`<button onclick="voirProfils('${m}')">${m}</button>`).join('');
}
function voirProfils(metier){
  aff('profils');
  document.getElementById('titreProfils').textContent = 'Profils - ' + metier;
  const all = JSON.parse(localStorage.getItem('candidats'));
  const filt = all.filter(c=>c.metier===metier);
  const html = filt.map(c=>`
    <div class="card">
      <h3>${c.prenom} ${c.nom}</h3>
      <p>Âge : ${c.age} ans</p>
      <p>Métier : ${c.metier}</p>
      <p>Expérience : ${c.experience}</p>
      <p>Ville : ${c.ville}</p>
      <a class="btn" href="https://wa.me/${WHATSAPP_DRH}?text=Bonjour,%20je%20suis%20intéressé%20par%20le%20profil%20:%20${c.metier}%20-%20${c.prenom}%20${c.nom}.%20Merci%20de%20me%20mettre%20en%20contact.">Contacter ce candidat</a>
    </div>`).join('');
  document.getElementById('listeProfils').innerHTML = html || '<p>Aucun profil pour le moment.</p>';
}

/********************************************************************
 *  ADMIN CRUD
 *******************************************************************/
const form = document.getElementById('formCandidat');
form.addEventListener('submit', e=>{
  e.preventDefault();
  const id = document.getElementById('idEdit').value || Date.now();
  const candidat = {
    id: Number(id),
    nom: document.getElementById('nom').value.trim(),
    prenom: document.getElementById('prenom').value.trim(),
    age: document.getElementById('age').value.trim(),
    metier: document.getElementById('metier').value.trim(),
    cat: document.getElementById('cat').value,
    experience: document.getElementById('experience').value.trim(),
    ville: document.getElementById('ville').value.trim(),
    contact: document.getElementById('contact').value.trim()
  };
  let all = JSON.parse(localStorage.getItem('candidats'));
  all = all.filter(c=>c.id!==candidat.id);
  all.push(candidat);
  localStorage.setItem('candidats', JSON.stringify(all));
  form.reset();
  document.getElementById('idEdit').value='';
  loadAdmin();
});
function loadAdmin(){
  const all = JSON.parse(localStorage.getItem('candidats'));
  const div = document.getElementById('listeAdmin');
  div.innerHTML = all.map(c=>`
    <div class="card">
      <strong>${c.prenom} ${c.nom}</strong> – ${c.metier} – ${c.ville}
      <br>
      <button onclick="editCandidat(${c.id})">Modifier</button>
      <button onclick="deleteCandidat(${c.id})" style="background:var(--red)">Supprimer</button>
    </div>`).join('');
}
function editCandidat(id){
  const all = JSON.parse(localStorage.getItem('candidats'));
  const c = all.find(x=>x.id===id);
  if(!c)return;
  document.getElementById('idEdit').value = c.id;
  document.getElementById('nom').value = c.nom;
  document.getElementById('prenom').value = c.prenom;
  document.getElementById('age').value = c.age;
  document.getElementById('metier').value = c.metier;
  document.getElementById('cat').value = c.cat;
  document.getElementById('experience').value = c.experience;
  document.getElementById('ville').value = c.ville;
  document.getElementById('contact').value = c.contact;
}
function deleteCandidat(id){
  if(!confirm('Supprimer ce candidat ?'))return;
  let all = JSON.parse(localStorage.getItem('candidats'));
  all = all.filter(c=>c.id!==id);
  localStorage.setItem('candidats', JSON.stringify(all));
  loadAdmin();
}

/********************************************************************
 *  INITIALISATION
 *******************************************************************/
(function(){
  const user = localStorage.getItem('user');
  if(user){
    showConnected();
    if(localStorage.getItem('admin')) aff('admin'); else aff('candidat');
  }else{
    aff('accueil');
  }
})();
</script>
</body>
</html>
<!-- FIN DU FICHIER UNIQUE -->
