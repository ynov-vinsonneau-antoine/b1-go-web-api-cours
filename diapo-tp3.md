---
theme: default
title: "TP 3 · Le Pokédex rangé"
info: |
  ## TP · Séance 3
  Ranger tout main.go en fichiers, garder le type pendant la recherche,
  et ajouter un graphique des statistiques.
  Bachelor 1
class: text-center
transition: slide-left
colorSchema: auto
highlighter: shiki
lineNumbers: false
mdc: true
fonts:
  sans: Outfit
  mono: JetBrains Mono
  weights: '400,600,700,800'
drawings:
  persist: false
---

<div class="tag mb-6">Go · TP en groupe de 3 · 1h30</div>

# Le Pokédex rangé

<p class="big">On range tout le code, et on ajoute un graphique</p>

<div class="abs-br m-6 text-sm">
  <span class="kbd">→</span> avancer · <span class="kbd">d</span> thème clair / sombre
</div>

<!--
Présenter en 5 minutes, puis lancer le niveau 1. Présenter le niveau
suivant quand la majorité a fini.
-->

---

# Le programme

<p class="big text-left mt-4">Vous partez de <b>votre</b> dossier <code>pokedex-s3</code> de la séance 3.</p>

<div class="grid grid-cols-3 gap-6 mt-6 text-left">

<div class="box info">
<span class="box-label">Niveau 1</span>

- ranger **tout** `main.go` en fichiers

</div>

<div class="box good">
<span class="box-label">Niveau 2</span>

- garder le **type** pendant la recherche

</div>

<div class="box trap">
<span class="box-label">Niveau 3</span>

- un **graphique** des statistiques sur la fiche

</div>

</div>

<!--
Ceux qui n'ont plus leur dossier pokedex-s3 : branche seance-3 du dépôt.
-->

---

# Rappel : ranger le code

<div class="grid grid-cols-2 gap-8 mt-4 text-left">

<div>

| Ce qu'on a vu | Pourquoi |
| --- | --- |
| `package main` en haut | tous ces fichiers forment **un seul programme** |
| `go run .` | le point : **tous** les fichiers du dossier |
| les `import` | **chaque fichier** a les siens |
| `afficher` | le code écrit 3 fois devient **une fonction** |

</div>

<div>

<div class="box good">

**Un fichier par rôle** : on doit deviner ce qu'il y a dedans rien qu'avec
son nom.

</div>

<div class="box trap mt-4">

On **range**, on ne **change** rien : le site doit marcher **exactement**
comme avant.

</div>

<div class="box bad mt-4">

`imported and not used` ou `undefined: strings` ? Un `import` en trop, ou
qui manque.

</div>

</div>

</div>

---

# Niveau 1

<div class="grid grid-cols-2 gap-8 mt-2 text-left">

<div>

Rangez **tout** `main.go` en fichiers, un par **rôle**.

À la fin, `main.go` ne contient plus que la fonction **`main`**.

| Fichier | Ce qu'il contient |
| --- | --- |
| `main.go` | `main`, et rien d'autre |
| `api.go` | **déjà fait** en cours |
| `modeles.go` | toutes les **structs** |
| `francais.go` | les 3 fonctions `…Francais(e)` |
| `filtres.go` | `tousLesTypes`, `rechercher`, `filtrerParType` |
| `pages.go` | `afficher`, les erreurs, et les 3 pages |

</div>

<div>

<div class="box info">
<span class="box-label">À tester, à la fin</span>

`/` : 151 Pokémon<br/>
`/?q=char` : 3 Pokémon<br/>
`/?type=fire` : 12 Pokémon<br/>
`/pokemon/1` : Bulbizarre<br/>
`/pokemon/9999` : la page 404

</div>

<div class="box good mt-4">

Vous pouvez choisir d'autres noms de fichiers, s'ils disent **ce qu'il y a
dedans**.

</div>

</div>

</div>

<style>
.slidev-layout table { font-size: 0.76rem; }
</style>

<!--
Corrigé (testé le 29/11/2026, go vet sans erreur) :

modeles.go  : toutes les structs, avec la méthode Numero de LienEspece.
              import "strings" (pour Numero).
francais.go : nomFrancais, categorieFrancaise, descriptionFrancaise.
              Aucun import.
filtres.go  : tousLesTypes, rechercher, filtrerParType.
              import "strings".
pages.go    : afficher, erreur, apiEnPanne, accueil, fiche, introuvable.
              import "fmt", "html/template", "net/http".
main.go     : main seulement (17 lignes).
              import "fmt", "log", "net/http".
-->

---

# Niveau 1 · Indices

<div class="grid grid-cols-3 gap-6 mt-6 text-left">

<div class="box info">

**Un fichier à la fois** : déplacez, `go run .`, testez. Puis le
suivant.

</div>

<div class="box info">

La méthode `Numero` va **avec sa struct** `LienEspece`, dans
`modeles.go`.

</div>

<div class="box bad">

`undefined: strings` : le nouveau fichier utilise `strings`, mais ne
l'importe pas.

</div>

</div>

<!--
L'erreur classique : déplacer tout d'un coup, puis avoir 15 erreurs
d'import. Un fichier à la fois, et on relance à chaque fois.

Si VS Code a l'extension Go, il ajoute et enlève les import tout seul à
l'enregistrement : vérifier qu'ils enregistrent bien chaque fichier.
-->

---

# Niveau 2

<div class="grid grid-cols-2 gap-8 mt-2 text-left">

<div>

Sur **`/?type=electric`**, cherchez **`pi`** :

- aujourd'hui, la recherche **oublie** le type : 9 Pokémon (Caterpie,
  Pidgey…)
- il ne doit rester que **Pikachu**

L'adresse doit devenir **`/?q=pi&type=electric`**.

<div class="box info mt-4">
<span class="box-label">À tester</span>

`/?type=fire`, puis `pi` : Vulpix et Rapidash<br/>
`/` (sans type), puis `pi` : les 9

</div>

</div>

<div>

<div class="box good">
<span class="box-label">Indice</span>

Le formulaire n'envoie que **ses champs**. Il faut un champ en plus, qui
contient le type… mais qu'on ne **voit pas**.

</div>

<div class="box trap mt-4">

Aucune ligne de Go : `accueil` sait **déjà** lire `q` et `type`
ensemble.

</div>

</div>

</div>

<!--
Corrigé, dans le formulaire de index.html :

<input type="hidden" name="type" value="{{.Type}}">

Sur l'accueil normal, il envoie type= vide : Go ne filtre pas, car on
teste nomType != "".

Testé le 29/11/2026 : /?q=pi donne 9 Pokémon, /?q=pi&type=electric
donne Pikachu, /?q=pi&type=fire donne Vulpix et Rapidash.
-->

---

# Niveau 3

<div class="grid grid-cols-5 gap-6 mt-2 text-left">

<div class="col-span-3">

Sur la fiche, les **statistiques** sont des barres depuis le TP 2.
Transformez-les en graphique **radar**, dessiné par **Chart.js** (une
bibliothèque JavaScript).

1. un **`<canvas id="graphique">`** à la place des barres du TP 2
   (`<ul class="stats">`)
2. avant `</body>`, un script qui **charge** Chart.js, puis un qui
   **dessine**, à compléter :

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script>
  new Chart(document.getElementById("graphique"), {
    type: "radar",
    data: {
      labels: [ … ],   // les noms des statistiques
      datasets: [{
        label: …,      // le nom du Pokémon
        data: [ … ]    // les valeurs
      }]
    }
  });
</script>
```

</div>

<div class="col-span-2">

<div class="box good">
<span class="box-label">Sur /pokemon/1</span>

<div class="browser">
  <div class="browser-bar">localhost:8080/pokemon/1</div>
  <img src="/img/s3-etape-7.png" />
</div>

</div>

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.5rem !important; line-height: 1.3 !important; }
.browser img { max-height: 17rem; width: auto; margin: 0 auto; }
</style>

<!--
Corrigé (testé le 29/11/2026) :

Dans le bloc Statistiques, à la place de toute la liste ul class="stats" :
<canvas id="graphique"></canvas>

Avant </body> :
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script>
  new Chart(document.getElementById("graphique"), {
    type: "radar",
    data: {
      labels: [{{range .Pokemon.Stats}}{{.Stat.Name}}, {{end}}],
      datasets: [{
        label: {{.NomFr}},
        data: [{{range .Pokemon.Stats}}{{.BaseStat}}, {{end}}],
        backgroundColor: "rgba(227, 53, 13, 0.25)",
        borderColor: "#e3350d"
      }]
    },
    options: {
      scales: { r: { beginAtZero: true } }
    }
  });
</script>

Il faut Internet pour charger Chart.js (cdn.jsdelivr.net) : le vérifier
sur le réseau de l'école avant la séance.
-->

---

# Niveau 3 · Indices

<div class="grid grid-cols-3 gap-6 mt-6 text-left">

<div class="box info">

Les `[ … ]` se remplissent avec un **`{{range .Pokemon.Stats}}`**, comme
les barres du TP 2. Un pour les noms, un pour les valeurs.

</div>

<div class="box info">

<span class="kbd">Ctrl</span> + <span class="kbd">U</span> sur la fiche :
regardez ce que Go a **écrit** dans le script.

</div>

<div class="box bad">

Pas de graphique ? <span class="kbd">F12</span>, onglet **Console** : le
message d'erreur y est.

</div>

</div>

<!--
Les erreurs de la console :
- "Chart is not defined" : la ligne script src mal recopiée, ou pas
  d'Internet.
- "Cannot read properties of null" : l'id du canvas et celui du
  getElementById ne sont pas les mêmes.
- "Unexpected token" : une virgule ou un crochet manquant dans le script.

Dans un script, html/template ajoute tout seul les guillemets autour des
textes : {{.NomFr}} donne "Bulbizarre". La virgule après la dernière
valeur est acceptée par JavaScript.

Ce que Go écrit sur /pokemon/1 (Ctrl + U) :
labels: ["hp", "attack", "defense", "special-attack", "special-defense", "speed", ],
label: "Bulbizarre",
data: [ 45 ,  49 ,  49 ,  65 ,  65 ,  45 , ],

VS Code souligne {{…}} en rouge dans le script : ce n'est pas une erreur,
il ne connaît pas les templates Go.
-->

---

# Le rendu

<div class="grid grid-cols-2 gap-8 mt-6 text-left">

<div>

Votre **code** dans un **zip**, sur **Moodle**.

Avec un fichier `README.md` :

```md
- NOM Prénom
- NOM Prénom
- NOM Prénom
```

</div>

<div>

<div class="box trap">
<span class="box-label">Date limite</span>

**À définir**

</div>

</div>

</div>

<!--
Un seul dépôt par groupe.
-->

---
class: text-center
---

# À vous

<p class="big">Formez des groupes de 3,<br/>et ouvrez votre dossier <code>pokedex-s3</code></p>
