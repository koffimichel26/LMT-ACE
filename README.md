# LMT-ACE
Mon outil de gestion ACE LMT

<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Logiciel de l'ACE</title>

<style>
body{font-family:Arial;background:#eef2f7;margin:0;}
header{background:#1e3799;color:white;text-align:center;padding:15px;}
.container{padding:20px;}
.card{background:white;padding:15px;margin-bottom:20px;border-radius:8px;box-shadow:0 0 6px rgba(0,0,0,0.2);}
table{width:100%;border-collapse:collapse;margin-top:10px;}
th,td{border:1px solid #ddd;padding:8px;text-align:center;}
th{background:#1e3799;color:white;}
input,select{padding:6px;margin:4px;}
button{padding:8px;background:#27ae60;border:none;color:white;cursor:pointer;border-radius:5px;}
</style>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.29/jspdf.plugin.autotable.min.js"></script>

</head>
<body>

<header>
<h2>LYCEE MODERNE DE TREICHVILLE</h2>
<h3>Tableau de bord de l'ACE</h3>
<p>Année scolaire 2025-2026</p>
</header>

<div class="container">

<!-- VISITES -->
<div class="card">
<h3>Visites de classes</h3>
<input type="date" id="dateVisite">
<input type="time" id="heureVisite">
<select id="classeVisite">
<option>6e1</option><option>6e2</option><option>6e3</option><option>6e4</option><option>6e5</option><option>6e6</option>
<option>5e1</option><option>5e2</option><option>5e3</option><option>5e4</option><option>5e5</option><option>5e6</option>
<option>4e1</option><option>4e2</option><option>4e3</option><option>4e4</option><option>4e5</option><option>4e6</option>
<option>3e1</option><option>3e2</option><option>3e3</option><option>3e4</option><option>3e5</option><option>3e6</option><option>3e7</option><option>3e8</option>
<option>2ndeA1</option><option>2ndeA2</option><option>2ndeC1</option><option>2ndeC2</option><option>2ndeC3</option><option>2ndeC4</option><option>2ndeC5</option>
<option>1èreA</option><option>1èreC</option><option>1èreD1</option><option>1èreD2</option><option>1èreD3</option><ootion>1èreD4</ootion><option>1èreD5</option>
<option>TleA</option><option>TleC</option><option>TleD1</option><option>TleD2</option><option>TleD3</option><option>TleD4</option><option>TleD5</option>
</select>
<select id="matiereVisite">
<option>Français</option><option>Mathématiques</option><option>Anglais</option><option>Espagnol</option><option>Allemand</option>
<option>Histoire/Géographie</option><option>Philosophie</option><option>Physique-Chimie</option><option>SVT</option>
<option>Arts Plastiques</option><option>Musique</option><option>EPS</option><option>EDHC</option><option>TIC</option>
</select>
<input type="text" id="profVisite" placeholder="Professeur">
<button onclick="ajouterVisite()">Ajouter</button>

<table id="tableVisite">
<tr><th>Date</th><th>Heure</th><th>Classe</th><th>Matière</th><th>Professeur</th><th>Supprimer</th></tr>
</table>
</div>

<!-- ABSENCES -->
<div class="card">
<h3>Absences / Retards des professeurs</h3>
<input type="date" id="dateAbs">
<input type="time" id="heureAbs">
<input type="text" id="profAbs" placeholder="Professeur">
<input type="text" id="motifAbs" placeholder="Motif">
<input type="text" id="telProf" placeholder="Téléphone">
<br><br>
<label>Date convocation :</label>
<input type="date" id="dateConv">
<label>Heure convocation :</label>
<input type="time" id="heureConv">
<br><br>
<button onclick="ajouterAbs()">Ajouter</button>

<table id="tableAbs">
<tr><th>Date</th><th>Heure</th><th>Professeur</th><th>Motif</th><th>Convocation</th><th>Supprimer</th></tr>
</table>
</div>

<!-- DEVOIRS -->
<div class="card">
<h3>Programmation des devoirs surveillés</h3>
<input type="date" id="dateDev">
<input type="time" id="heureDebut">
<input type="time" id="heureFin">
<select id="niveauDev">
<option>6e</option><option>5e</option><option>4e</option><option>3e</option><option>2ndeA</option><option>2ndeC</option>
<option>1èreA</option><option>1èreC</option><option>1èreD</option><option>TleA</option><option>TleC</option><option>TleD</option>
</select>
<select id="matiereDev">
<option>Français</option><option>Philosophie</option><option>Mathématiques</option><option>Anglais</option>
<option>Espagnol</option><option>Allemand</option><option>Histoire/Géographie</option><option>Physique-Chimie</option>
<option>SVT</option><option>EDHC</option><option>AP/Musique</option>
</select>
<button onclick="ajouterDev()">Ajouter</button>

<table id="tableDev">
<tr><th>Date</th><th>Début</th><th>Fin</th><th>Niveau</th><th>Matière</th><th>Supprimer</th></tr>
</table>
<button onclick="pdfDevoir()">Exporter programme des devoirs</button>
</div>

<!-- STATISTIQUES -->
<div class="card">
<h3>Statistiques des absences</h3>
<canvas id="graphAbs"></canvas>
</div>

<!-- RAPPORT -->
<div class="card">
<h3>Rapport d'activités</h3>
<input type="text" id="nomACE" placeholder="Nom de l'ACE">
<button onclick="genererPDF()">Générer rapport PDF</button>
</div>

</div>

<script>
let nbAbs=0

/* SAUVEGARDE AUTOMATIQUE */
function sauvegarder(){
localStorage.setItem("visites",document.getElementById("tableVisite").innerHTML)
localStorage.setItem("absences",document.getElementById("tableAbs").innerHTML)
localStorage.setItem("devoirs",document.getElementById("tableDev").innerHTML)
}

function charger(){
if(localStorage.getItem("visites")) document.getElementById("tableVisite").innerHTML=localStorage.getItem("visites")
if(localStorage.getItem("absences")) document.getElementById("tableAbs").innerHTML=localStorage.getItem("absences")
if(localStorage.getItem("devoirs")) document.getElementById("tableDev").innerHTML=localStorage.getItem("devoirs")
}
window.onload=charger

function ajouterVisite(){
let table=document.getElementById("tableVisite")
let row=table.insertRow()
row.insertCell(0).innerHTML=dateVisite.value
row.insertCell(1).innerHTML=heureVisite.value
row.insertCell(2).innerHTML=classeVisite.value
row.insertCell(3).innerHTML=matiereVisite.value
row.insertCell(4).innerHTML=profVisite.value
row.insertCell(5).innerHTML="<button onclick='supprimer(this)'>Supprimer</button>"
sauvegarder()
}

function ajouterAbs(){
let table=document.getElementById("tableAbs")
let row=table.insertRow()
row.insertCell(0).innerHTML=dateAbs.value
row.insertCell(1).innerHTML=heureAbs.value
row.insertCell(2).innerHTML=profAbs.value
row.insertCell(3).innerHTML=motifAbs.value
row.insertCell(4).innerHTML="<button onclick='whatsapp(\""+telProf.value+"\",\""+profAbs.value+"\")'>WhatsApp</button>"
row.insertCell(5).innerHTML="<button onclick='supprimer(this)'>Supprimer</button>"
nbAbs++
updateGraph()
sauvegarder()
}

function ajouterDev(){
let table=document.getElementById("tableDev")
let row=table.insertRow()
row.insertCell(0).innerHTML=dateDev.value
row.insertCell(1).innerHTML=heureDebut.value
row.insertCell(2).innerHTML=heureFin.value
row.insertCell(3).innerHTML=niveauDev.value
row.insertCell(4).innerHTML=matiereDev.value
row.insertCell(5).innerHTML="<button onclick='supprimer(this)'>Supprimer</button>"
sauvegarder()
}

function supprimer(btn){
let row=btn.parentNode.parentNode
row.remove()
sauvegarder()
}

function whatsapp(tel,prof){
let message="Bonjour "+prof+", vous êtes convoqué par l'ACE du Lycée Moderne de Treichville le "+
dateConv.value+" à "+heureConv.value+". Merci de vous présenter au bureau de l'ACE."
window.open("https://wa.me/"+tel+"?text="+encodeURIComponent(message))
}

function updateGraph(){
let ctx=document.getElementById("graphAbs")
new Chart(ctx,{type:"bar",data:{labels:["Absences"],datasets:[{label:"Nombre",data:[nbAbs]}]}})
}

function genererPDF(){
const { jsPDF } = window.jspdf
let doc=new jsPDF()
doc.setFontSize(16)
doc.text("LYCEE MODERNE DE TREICHVILLE",20,20)
doc.setFontSize(12)
doc.text("Année scolaire 2025-2026",20,30)
doc.text("Adjoint au Chef d'Etablissement : "+nomACE.value,20,40)
doc.text("Date : "+new Date().toLocaleDateString(),20,50)

/* VISITES */
let visites=[]
let rowsVisite=document.querySelectorAll("#tableVisite tr")
for(let i=1;i<rowsVisite.length;i++){let c=rowsVisite[i].children; visites.push([c[0].innerText,c[1].innerText,c[2].innerText,c[3].innerText,c[4].innerText])}
doc.text("Rapport des visites de classes",20,65)
doc.autoTable({startY:70,head:[["Date","Heure","Classe","Matière","Professeur"]],body:visites})

/* ABSENCES */
let absences=[]
let rowsAbs=document.querySelectorAll("#tableAbs tr")
for(let i=1;i<rowsAbs.length;i++){let c=rowsAbs[i].children; absences.push([c[0].innerText,c[1].innerText,c[2].innerText,c[3].innerText])}
doc.text("Point journalier des absences professeurs",20,doc.lastAutoTable.finalY+10)
doc.autoTable({startY:doc.lastAutoTable.finalY+15,head:[["Date","Heure","Professeur","Motif"]],body:absences})

/* DEVOIRS */
let devoirs=[]
let rowsDev=document.querySelectorAll("#tableDev tr")
for(let i=1;i<rowsDev.length;i++){let c=rowsDev[i].children; devoirs.push([c[0].innerText,c[1].innerText,c[2].innerText,c[3].innerText,c[4].innerText])}
doc.text("Programmation des devoirs surveillés",20,doc.lastAutoTable.finalY+10)
doc.autoTable({startY:doc.lastAutoTable.finalY+15,head:[["Date","Début","Fin","Niveau","Matière"]],body:devoirs})

doc.save("rapport_ACE_2025_2026.pdf")
}

function pdfDevoir(){
const { jsPDF } = window.jspdf
let doc=new jsPDF()
doc.text("PROGRAMME DES DEVOIRS SURVEILLES",20,20)
doc.text("Lycée Moderne de Treichville",20,30)
let devoirs=[]
let rows=document.querySelectorAll("#tableDev tr")
for(let i=1;i<rows.length;i++){let c=rows[i].children; devoirs.push([c[0].innerText,c[1].innerText,c[2].innerText,c[3].innerText,c[4].innerText])}
doc.autoTable({startY:40,head:[["Date","Début","Fin","Niveau","Matière"]],body:devoirs})
doc.save("programme_devoirs.pdf")
}

</script>
</body>
</html>
