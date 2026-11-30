---
theme: default
title: "TP 3 · Le Pokédex rangé"
info: |
  ## TP · Séance 3
  Ranger tout le projet, ajouter un graphique radar des statistiques,
  et filtrer par deux types.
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

<div class="tag mb-6">Go · TP individuel · 1h30</div>

# Le Pokédex rangé

<p class="big">4 consignes, à rendre le 1er janvier 2027</p>

<div class="abs-br m-6 text-sm">
  <span class="kbd">→</span> avancer · <span class="kbd">d</span> thème clair / sombre
</div>

<!--
Présenter les 4 consignes en 5 minutes, puis les laisser travailler.
-->

---

# Les consignes

<p class="big text-left mt-4">Vous partez de <b>votre</b> dossier <code>pokedex-s3</code> de la séance 3.</p>

<div class="grid grid-cols-4 gap-5 mt-6 text-left">

<div class="box info">
<span class="box-label">1</span>

**Ranger** tout le projet en fichiers

</div>

<div class="box info">
<span class="box-label">2</span>

Tous les noms en **anglais**

</div>

<div class="box good">
<span class="box-label">3</span>

Un **graphique radar** des statistiques

</div>

<div class="box trap">
<span class="box-label">4</span>

Une recherche sur **deux types**

</div>

</div>

<!--
Ceux qui n'ont plus leur dossier pokedex-s3 : branche seance-3 du dépôt.
-->

---

# 1 · Ranger le projet

<div class="grid grid-cols-2 gap-8 mt-2 text-left">

<div>

Un fichier par **rôle**. `main.go` ne garde que la fonction **`main`**.

| Fichier | Ce qu'il contient |
| --- | --- |
| `main.go` | `main`, et rien d'autre |
| `api.go` | **déjà fait** en cours |
| `modeles.go` | les **structs** |
| `francais.go` | les fonctions `…Francais` |
| `filtres.go` | la recherche et les filtres |
| `pages.go` | `afficher`, les erreurs, les pages |

</div>

<div>

<div class="box trap">

On **range**, on ne **change** rien. Le site marche comme avant.

</div>

<div class="box info mt-4">

**Un fichier à la fois** : déplacer, `go run .`, tester.

</div>

<div class="box bad mt-4">

`undefined: strings` ? Il manque un `import` dans le nouveau fichier.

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

À tester : / donne 151 Pokémon, /?q=char 3, /pokemon/1 Bulbizarre,
/pokemon/9999 la page 404.

Si VS Code a l'extension Go, il ajoute et enlève les import tout seul à
l'enregistrement.
-->

---

# 2 · Les noms en anglais

<div class="grid grid-cols-2 gap-8 mt-2 text-left">

<div>

Passez **tous** les noms de **variables** et de **fonctions** en
**anglais**.

C'est une bonne pratique : le code se lit pareil dans toutes les équipes,
partout dans le monde.

| Avant | Après |
| --- | --- |
| `recherche` | `search` |
| `rechercher` | `searchPokemons` |
| `filtrerParType` | `filterByType` |
| `afficher` | `render` |
| `accueil` | `home` |

</div>

<div>

<div class="box good">

<span class="kbd">F2</span> sur un nom : VS Code le renomme **partout**
d'un coup.

</div>

<div class="box trap mt-4">

Les **textes affichés** restent en **français** : seul le code change.

</div>

<div class="box info mt-4">

Le site marche **exactement** comme avant.

</div>

</div>

</div>

<style>
.slidev-layout table { font-size: 0.76rem; }
</style>

<!--
Les noms de fichiers peuvent rester tels quels (ils ne sont pas demandés).
Les champs des structs et les tags json ne sont pas concernés : seulement
variables et fonctions. Les templates ne bougent donc pas.

Autres exemples : nomFrancais → frenchName, categorieFrancaise →
frenchCategory, descriptionFrancaise → frenchDescription, erreur →
showError, apiEnPanne → apiDown, introuvable → notFound, fiche →
pokemonPage, tousLesTypes → allTypes, getEspece → getSpecies.

Piège de F2 : renommer rechercher en search alors qu'une variable search
existe déjà dans accueil. D'où searchPokemons.

Les corrigés des consignes 3 et 4 sont écrits avec les noms français :
les traduire si besoin.
-->

---

# 3 · Le graphique radar

<div class="grid grid-cols-5 gap-6 mt-2 text-left">

<div class="col-span-3">

Sur la fiche, remplacez les barres des statistiques par un graphique
**radar**. On utilise **Chart.js**.

1. un **`<canvas id="graphique">`** à la place de `<ul class="stats">`
2. avant `</body>`, ce script à compléter :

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

<div class="box info mt-2">

Les `[ … ]` se remplissent avec **`{{range .Pokemon.Stats}}`**.

</div>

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
.browser img { max-height: 15rem; width: auto; margin: 0 auto; }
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

Pas de graphique ? F12, onglet Console :
- "Chart is not defined" : la ligne script src mal recopiée, ou pas
  d'Internet (cdn.jsdelivr.net, à vérifier sur le réseau de l'école).
- "Cannot read properties of null" : l'id du canvas et celui du
  getElementById ne sont pas les mêmes.
- "Unexpected token" : une virgule ou un crochet manquant.

Ctrl + U sur /pokemon/1 montre ce que Go a écrit :
labels: ["hp", "attack", "defense", "special-attack", "special-defense", "speed", ],
label: "Bulbizarre",
data: [ 45 ,  49 ,  49 ,  65 ,  65 ,  45 , ],

VS Code souligne {{…}} en rouge dans le script : ce n'est pas une erreur.
-->

---

# 4 · La recherche sur deux types

<div class="grid grid-cols-2 gap-8 mt-2 text-left">

<div>

On clique sur **un** ou **deux** types.

- avec deux types, il reste les Pokémon qui ont **les deux**
- les types choisis sont **entourés**
- on reclique sur un type pour l'**enlever**
- la recherche **garde** les types choisis

L'adresse : **`/?q=char&type1=fire&type2=flying`**

<div class="box info mt-4">
<span class="box-label">À tester</span>

`fire` + `flying` : Charizard et Moltres<br/>
`grass` + `poison` : 9 Pokémon<br/>
`fire` + `water` : aucun

</div>

</div>

<div>

<div class="browser">
  <div class="browser-bar">localhost:8080/?type1=fire&type2=flying</div>
  <img src="/img/tp3-double-type.png" />
</div>

<div class="box good mt-4">

Le lien de chaque type change selon ce qui est déjà choisi : **Go** peut le
préparer.

</div>

</div>

</div>

<style>
.browser img { max-height: 15rem; width: auto; margin: 0 auto; }
</style>

<!--
Corrigé (testé le 30/11/2026, go vet sans erreur) :

1. Une struct pour chaque bouton de type, et PageAccueil change :
   type TypeFiltre struct {
       Nom    string
       Choisi bool
       Lien   string
   }
   PageAccueil : Type1 string, Type2 string, Types []TypeFiltre
   (à la place de Type string et Types []string)

2. Go prépare le lien de chaque type (import "net/url") :
   func lien(recherche, type1, type2 string) string {
       return "/?q=" + url.QueryEscape(recherche) + "&type1=" + type1 + "&type2=" + type2
   }

   func filtresDeTypes(recherche, type1, type2 string) []TypeFiltre {
       var filtres []TypeFiltre
       for _, nom := range tousLesTypes {
           filtre := TypeFiltre{Nom: nom}
           if nom == type1 {
               filtre.Choisi = true
               filtre.Lien = lien(recherche, type2, "")   // on l'enlève
           } else if nom == type2 {
               filtre.Choisi = true
               filtre.Lien = lien(recherche, type1, "")   // on l'enlève
           } else if type1 == "" {
               filtre.Lien = lien(recherche, nom, "")     // premier type
           } else {
               filtre.Lien = lien(recherche, type1, nom)  // deuxième type
           }
           filtres = append(filtres, filtre)
       }
       return filtres
   }

3. Dans accueil, à la place du bloc nomType :
   type1 := r.URL.Query().Get("type1")
   type2 := r.URL.Query().Get("type2")
   for _, nomType := range []string{type1, type2} {
       if nomType != "" {
           leType, err := getType(nomType)
           if err != nil {
               apiEnPanne(w, err)
               return
           }
           pokemons = filtrerParType(pokemons, leType)
       }
   }
   (Deux blocs if copiés l'un sous l'autre marchent aussi.)
   Et dans page :
   Type1: type1, Type2: type2, Types: filtresDeTypes(recherche, type1, type2)

4. index.html :
   - dans le form, avant le bouton (la recherche garde les types) :
     <input type="hidden" name="type1" value="{{.Type1}}">
     <input type="hidden" name="type2" value="{{.Type2}}">
   - les boutons de types :
     <a class="type {{.Nom}} {{if .Choisi}}choisi{{end}}" href="{{.Lien}}">{{.Nom}}</a>
   - le compteur :
     {{if .Type1}}de type {{.Type1}}{{end}} {{if .Type2}}et {{.Type2}}{{end}}
   fiche.html : les liens des types deviennent /?type1={{.Type.Name}}

5. style.css :
   .type.choisi {
     outline: 3px solid #222;
     outline-offset: 2px;
   }

Avec deux types déjà choisis, cliquer un troisième remplace le deuxième.

Résultats : fire 12, fire + flying 2 (Charizard, Moltres), flying + fire
pareil, grass + poison 9, water + ice 3 (Dewgong, Cloyster, Lapras),
fire + water 0, q=pi + electric : Pikachu, q=pi + fire : Vulpix et
Rapidash, q=char + fire + flying : Charizard.
-->

---

# Le rendu

<div class="grid grid-cols-2 gap-8 mt-6 text-left">

<div>

Votre **code** dans un **zip**, sur **Moodle**.

Avec un fichier `README.md` :

```md
- NOM Prénom
```

</div>

<div>

<div class="box trap">
<span class="box-label">Date limite</span>

**1er janvier 2027**

</div>

</div>

</div>

<!--
TP individuel : un rendu par étudiant.
-->

---
class: text-center
---

# À vous

<p class="big">Ouvrez votre dossier <code>pokedex-s3</code></p>
