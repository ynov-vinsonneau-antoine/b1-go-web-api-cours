---
theme: default
title: "Pokédex · Séance 3 · Recherche, types et code rangé"
info: |
  ## Pokédex · Séance 3
  Une recherche, un filtre par type, et un main.go découpé en fichiers.
  Cours 4h · Bachelor 1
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

<div class="tag mb-6">Go · Séance 3 sur 3</div>

# Pokédex

<p class="big">Aujourd'hui : une recherche, un filtre par type,<br/>et un code bien rangé</p>

<div class="abs-br m-6 text-sm">
  <span class="kbd">→</span> avancer · <span class="kbd">d</span> thème clair / sombre
</div>

<!--
Même méthode qu'aux séances 1 et 2 : ils recopient le code de chaque slide,
lancent, et comparent avec la capture. Rien à inventer.

Cette fois, tout le monde repart du corrigé du TP 2 (slide 3), pour que
chacun ait exactement le même code que les slides.
-->

---

# Ce qu'on construit aujourd'hui

<div class="grid grid-cols-5 gap-6 mt-2 text-left">

<div class="col-span-3">
<div class="browser">
  <div class="browser-bar">localhost:8080</div>
  <img src="/img/s3-etape-6.png" />
</div>
</div>

<div class="col-span-2">

Sur l'accueil :

- une **barre de recherche** : on tape `char`, il reste Charmander,
  Charmeleon, Charizard
- les **types** : un clic sur Fire, il reste les 12 Pokémon de feu

<div class="box info mt-5">
<span class="box-label">Et dans le code</span>

`main.go` est devenu **trop long**. On commence à le **ranger** en
plusieurs fichiers.

</div>

</div>

</div>

<!--
Vraie capture du site en fin d'étape 6. L'étape 7 ne change rien à
l'écran : elle range le code.
-->

---

# Avant de commencer

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

Aujourd'hui, **tout le monde** part du **corrigé du TP 2** : le même code
pour toute la salle, le même que sur les slides.

Il est sur la **branche `tp-2`** du dépôt. Dans un terminal :

<div class="term mt-3"><span class="prompt">$</span> git clone -b tp-2 https://github.com/ynov-vinsonneau-antoine/b1-go-web-api-pokedex pokedex-s3<br/><span class="prompt">$</span> cd pokedex-s3<br/><span class="prompt">$</span> code .</div>

<div class="box trap mt-4">

Ouvrez bien le dossier **`pokedex-s3`** dans VS Code, pas votre ancien
`pokedex`.

</div>

</div>

<div>

<div class="box info">
<span class="box-label">La règle, toujours</span>

`main.go` modifié : <span class="kbd">Ctrl</span> + <span class="kbd">C</span>, `go run .`, <span class="kbd">F5</span>.<br/>
`.html` ou `.css` modifié : <span class="kbd">F5</span> suffit.

</div>

<div class="box good mt-4">
<span class="box-label">Votre code du TP 2</span>

Gardez votre dossier `pokedex` : on n'y touche pas. Vous pourrez comparer
votre TP avec le corrigé.

</div>

</div>

</div>

<!--
Le -b tp-2 du clone les place directement sur la branche du corrigé.
pokedex-s3 évite d'écraser leur dossier pokedex.

Si un serveur de la séance 2 tourne encore dans un autre terminal, le
nouveau ne démarrera pas (port 8080 déjà pris) : Ctrl + C dans l'ancien.
-->

---

# Comment ça marche

<div class="flow mt-8">
  <div class="flow-node"><b>Le navigateur</b>demande /?q=char ou /?type=fire</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node"><b>Votre programme Go</b>demande la liste, et garde ceux qui correspondent</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node"><b>L'API</b>renvoie les 151 Pokémon, et ceux du type</div>
</div>

<div class="text-left mt-10">

1. Le visiteur cherche `char` : le navigateur demande **`/?q=char`**
2. Go demande **les 151 Pokémon** à l'API, comme d'habitude
3. Go **garde seulement** ceux dont le nom contient `char`, et renvoie la page

</div>

<div class="box good mt-6 text-left">

**Filtrer**, c'est partir d'une liste et **garder** ce qui correspond. L'API
envoie tout : c'est notre programme Go qui trie.

</div>

<!--
Le même schéma qu'aux séances 1 et 2. Pour le type, Go fait un appel de plus
à l'API (étape 5) : la liste des Pokémon de ce type.
-->

---

# Les 7 étapes

<div class="steps mt-6">
  <div><b>1</b>Le corrigé du TP 2</div>
  <div><b>2</b>Une barre de recherche</div>
  <div><b>3</b>Filtrer en Go</div>
  <div><b>4</b>Garder la recherche</div>
  <div><b>5</b>Les Pokémon d'un type</div>
  <div><b>6</b>Des types cliquables</div>
  <div><b>7</b>Ranger le code</div>
</div>

<div class="box info mt-10 text-left">
<span class="box-label">À chaque étape, comme d'habitude</span>

1. Vous **écrivez** le code de la slide, dans le fichier indiqué en violet
2. Vous **lancez**
3. Vous **vérifiez** que vous voyez la même chose que sur la slide

</div>

<!--
Étapes 2 à 4 : la recherche. Étapes 5 et 6 : les types. Étape 7 : on
range main.go en plusieurs fichiers (rien ne change à l'écran).

Le graphique des statistiques n'est plus dans le cours : il est dans le
TP 3.
-->

---
class: text-center
---

<div class="step-num">Étape 1</div>

# Le corrigé du TP 2

<div class="steps mt-6">
  <div class="on"><b>1</b>Le corrigé du TP 2</div>
  <div><b>2</b>Une barre de recherche</div>
  <div><b>3</b>Filtrer en Go</div>
  <div><b>4</b>Garder la recherche</div>
  <div><b>5</b>Les Pokémon d'un type</div>
  <div><b>6</b>Des types cliquables</div>
  <div><b>7</b>Ranger le code</div>
</div>

<p class="mt-8">À la fin : le corrigé tourne sur <code>localhost:8080</code></p>

---

# Lancez le corrigé

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

Dans le dossier `pokedex-s3` :

```bash
go run .
```

Puis ouvrez **http://localhost:8080**.

<div class="box info mt-6">
<span class="box-label">Essayez</span>

Cliquez sur une carte : la fiche complète du TP 2, avec les talents, les
statistiques et les évolutions.

</div>

</div>

<div>

<div class="box good">
<span class="box-label">Vous devez voir</span>

<div class="browser">
  <div class="browser-bar">localhost:8080</div>
  <img src="/img/s3-etape-1.png" />
</div>

</div>

</div>

</div>

<!--
Faire lever la main à ceux qui voient les cartes. Ne pas commencer l'étape 2
tant que tout le monde n'a pas le site.
-->

---

# Ce qu'il y a dans le corrigé

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Par rapport à votre séance 2, le corrigé ajoute :

| Dans `main.go` | Pour afficher |
| --- | --- |
| `Talent`, `Stat` | les talents et les statistiques |
| `Taille`, `Poids` dans `PagePokemon` | la taille en m, le poids en kg |
| `Categorie`, `TexteDescription` | la catégorie et la description |
| `Maillon`, `ChaineEvolution`, `getEvolutions` | les évolutions |
| `Precedent`, `Suivant` | les liens ← et → |

</div>

<div>

<div class="box info">
<span class="box-label">Et un nouveau CSS</span>

`static/style.css` est entièrement refait : l'en-tête rouge, les cartes,
**une couleur par type** (`.fire`, `.water`…).

</div>

<div class="box good mt-4">

Aujourd'hui, on travaille surtout sur **l'accueil** (étapes 2 à 6), puis
on **range `main.go`** (étape 7).

</div>

</div>

</div>

<style>
.slidev-layout table { font-size: 0.78rem; }
</style>

<!--
Prendre 5 minutes pour faire défiler main.go au vidéoprojecteur, sans
détailler : c'est le TP qu'ils ont fait (ou essayé).

Les couleurs par type serviront à l'étape 6 : les classes existent déjà
dans le CSS.
-->

---
class: text-center
---

<div class="step-num">Étape 2</div>

# Une barre de recherche

<div class="steps mt-6">
  <div><b>1</b>Le corrigé du TP 2</div>
  <div class="on"><b>2</b>Une barre de recherche</div>
  <div><b>3</b>Filtrer en Go</div>
  <div><b>4</b>Garder la recherche</div>
  <div><b>5</b>Les Pokémon d'un type</div>
  <div><b>6</b>Des types cliquables</div>
  <div><b>7</b>Ranger le code</div>
</div>

<p class="mt-8">À la fin : on tape <code>char</code>, et l'adresse devient <code>/?q=char</code></p>

---

# Ajoutez le formulaire

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Dans `index.html`, **au début** de `<main>`, ajoutez le formulaire :

<div class="file">templates/index.html</div>

```html
<main class="page">
  <form class="recherche" action="/">
    <input type="text" name="q" placeholder="Nom du Pokémon">
    <button>Rechercher</button>
  </form>

  <p class="compteur">{{len .}} Pokémon</p>
```

| On écrit | Ça veut dire |
| --- | --- |
| `action="/"` | à l'envoi, le navigateur ouvre l'accueil |
| `name="q"` | le nom du champ : il apparaîtra dans l'adresse |
| `<button>` | le bouton qui envoie (la touche Entrée aussi) |

</div>

<div>

À la fin de `style.css`, avant `Sur téléphone` :

<div class="file">static/style.css</div>

```css
.recherche {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.recherche input {
  flex: 1;
  padding: 0.7rem 1rem;
  border: 2px solid var(--bordure);
  border-radius: 999px;
  font-size: 1rem;
}

.recherche button {
  background: var(--rouge);
  color: white;
  border: none;
  padding: 0.7rem 1.5rem;
  border-radius: 999px;
  font-weight: 700;
  font-size: 1rem;
}
```

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.5rem !important; line-height: 1.3 !important; }
.slidev-layout table { font-size: 0.72rem; }
.slidev-layout td, .slidev-layout th { padding: 0.24rem 0.6rem; }
</style>

<!--
Copier-coller autorisé pour le CSS, comme d'habitude.

Le CSS peut aussi aller tout à la fin du fichier : le placer avant le bloc
"Sur téléphone" garde le fichier rangé, c'est tout.

var(--bordure) et var(--rouge) : les couleurs définies en haut du CSS du
corrigé.
-->

---

# Cherchez `char`

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

On n'a modifié que le HTML et le CSS : <span class="kbd">F5</span> suffit.

Tapez **`char`** dans la barre, puis **Rechercher**.

<div class="box info mt-6">
<span class="box-label">Regardez l'adresse</span>

Elle devient **`localhost:8080/?q=char`** : le navigateur a mis le nom du
champ (`q`) et ce que vous avez tapé (`char`) après un **`?`**.

</div>

<div class="box trap mt-4">

Les **151** Pokémon sont toujours là : Go **ne lit pas encore** la
recherche. C'est l'étape 3.

</div>

</div>

<div>

<div class="box good">
<span class="box-label">Vous devez voir</span>

<div class="browser">
  <div class="browser-bar">localhost:8080/?q=char</div>
  <img src="/img/s3-etape-2.png" />
</div>

</div>

</div>

</div>

<!--
Ce qui suit le ? s'appelle les paramètres de l'adresse (query string). Un
formulaire sans method envoie en GET : les champs vont dans l'adresse.

On peut aussi taper l'adresse /?q=char directement, sans le formulaire :
c'est exactement la même chose pour Go.

POUR TOI : ?q=char ≈ @Query('q').
-->

---
class: text-center
---

<div class="step-num">Étape 3</div>

# Filtrer en Go

<div class="steps mt-6">
  <div><b>1</b>Le corrigé du TP 2</div>
  <div><b>2</b>Une barre de recherche</div>
  <div class="on"><b>3</b>Filtrer en Go</div>
  <div><b>4</b>Garder la recherche</div>
  <div><b>5</b>Les Pokémon d'un type</div>
  <div><b>6</b>Des types cliquables</div>
  <div><b>7</b>Ranger le code</div>
</div>

<p class="mt-8">À la fin : <code>/?q=char</code> n'affiche plus que 3 Pokémon</p>

---

# La fonction `rechercher`

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Ajoutez cette fonction **au-dessus** de `accueil` :

<div class="file">main.go</div>

```go
func rechercher(pokemons []Pokemon, recherche string) []Pokemon {
	var resultat []Pokemon
	for _, pokemon := range pokemons {
		if strings.Contains(pokemon.Name, strings.ToLower(recherche)) {
			resultat = append(resultat, pokemon)
		}
	}
	return resultat
}
```

<div class="box info mt-4">

`strings` est **déjà** dans `import` : le corrigé s'en sert pour les
évolutions.

</div>

</div>

<div>

| On écrit | Ça veut dire |
| --- | --- |
| `var resultat []Pokemon` | une liste **vide**, pour ranger ceux qu'on garde |
| `for _, pokemon := range pokemons` | pour chaque Pokémon… |
| `strings.Contains(a, b)` | …si son nom **contient** la recherche… |
| `strings.ToLower(…)` | (en minuscules : les noms de l'API le sont) |
| `append(resultat, pokemon)` | …on l'**ajoute** au résultat |
| `return resultat` | on renvoie ceux qu'on a gardés |

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.5rem !important; }
.slidev-layout table { font-size: 0.78rem; }
</style>

<!--
La même forme de boucle que nomFrancais en séance 2, sauf qu'on ne s'arrête
pas au premier : on les garde tous.

ToLower : sans lui, "Char" ne trouve rien, car l'API écrit "charmander".

POUR TOI : ≈ pokemons.filter(p => p.name.includes(recherche.toLowerCase())).
-->

---

# Lisez la recherche dans `accueil`

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Dans `accueil`, ajoutez le bloc **entre** la vérification de l'erreur et le
template :

<div class="file">main.go</div>

```go
func accueil(w http.ResponseWriter, r *http.Request) {
	pokemons, err := getPokemons()
	if err != nil {
		apiEnPanne(w, err)
		return
	}

	recherche := r.URL.Query().Get("q")
	if recherche != "" {
		pokemons = rechercher(pokemons, recherche)
	}

	tmpl := template.Must(template.ParseFiles("templates/index.html"))
	tmpl.Execute(w, pokemons)
}
```

</div>

<div>

| On écrit | Ça veut dire |
| --- | --- |
| `r.URL.Query()` | les paramètres de l'adresse, après le `?` |
| `.Get("q")` | la valeur de `q` : `char`. Un texte vide s'il n'y en a pas |
| `if recherche != ""` | on filtre **seulement** si on a cherché quelque chose |
| `pokemons = rechercher(…)` | on **remplace** la liste par celle des Pokémon gardés |

<div class="box trap mt-4">

`"q"` dans Go, `name="q"` dans le formulaire : **le même nom**.

</div>

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.5rem !important; line-height: 1.34 !important; }
.slidev-layout table { font-size: 0.78rem; }
</style>

<!--
Sans recherche (l'accueil normal), Get renvoie "" : on ne filtre pas, et les
151 Pokémon s'affichent comme avant.

r, c'est la requête, comme en séance 2 avec r.PathValue("id"). PathValue lit
un morceau de l'adresse ; Query lit ce qui suit le ?.
-->

---

# Et si rien ne correspond ?

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Dans la boucle de `index.html`, ajoutez `{{else}}` et sa ligne **juste avant**
le `{{end}}` :

<div class="file">templates/index.html</div>

```html
{{range .}}
  <a class="carte" href="/pokemon/{{.ID}}">
    …
  </a>
{{else}}
  <p>Aucun Pokémon trouvé.</p>
{{end}}
```

</div>

<div>

<div class="box info">

**`{{else}}`** dans un **`{{range}}`** : ce qui s'affiche quand la liste est
**vide**.

</div>

<div class="box good mt-4">

Sans lui, une recherche qui ne trouve rien donne une page **vide**, sans
explication.

</div>

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.66rem !important; }
</style>

<!--
Les trois points : l'image, le numéro et le nom de la carte, qui ne changent
pas.
-->

---

# Relancez, puis cherchez

<div class="grid grid-cols-5 gap-8 mt-2">

<div class="col-span-2">

On a modifié `main.go` :

1. <span class="kbd">Ctrl</span> + <span class="kbd">C</span>, puis `go run .`
2. Cherchez **`char`**

<div class="box info mt-4">
<span class="box-label">Essayez</span>

`pika`, `saur`, `Char` (avec une majuscule), puis `zzz` : « Aucun Pokémon
trouvé ».

</div>

<div class="box trap mt-4">

Après la recherche, la barre est **vide** : on règle ça à l'étape 4.

</div>

</div>

<div class="col-span-3">

<div class="box good">
<span class="box-label">Vous devez voir</span>

<div class="browser">
  <div class="browser-bar">localhost:8080/?q=char</div>
  <img src="/img/s3-etape-3.png" />
</div>

</div>

</div>

</div>

<!--
"3 Pokémon" : le compteur {{len .}} compte la liste filtrée, sans rien
changer.

On cherche dans le nom anglais (celui de la liste). "salam" ne trouve rien :
les noms français ne sont que sur la fiche, il faudrait 151 appels à l'API
pour les avoir tous.
-->

---
layout: center
---

# Pause · 10 minutes

<p class="big">Au retour : la recherche reste dans la barre, puis les types.</p>

---
class: text-center
---

<div class="step-num">Étape 4</div>

# Garder la recherche

<div class="steps mt-6">
  <div><b>1</b>Le corrigé du TP 2</div>
  <div><b>2</b>Une barre de recherche</div>
  <div><b>3</b>Filtrer en Go</div>
  <div class="on"><b>4</b>Garder la recherche</div>
  <div><b>5</b>Les Pokémon d'un type</div>
  <div><b>6</b>Des types cliquables</div>
  <div><b>7</b>Ranger le code</div>
</div>

<p class="mt-8">À la fin : après la recherche, <code>char</code> reste écrit dans la barre</p>

---

# Envoyez deux données à la page

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

**1.** Sous la struct `PagePokemon`, ajoutez :

<div class="file">main.go</div>

```go
type PageAccueil struct {
	Recherche string
	Pokemons  []Pokemon
}
```

**2.** Dans `accueil`, **juste au-dessus** de la ligne `tmpl := …`,
ajoutez :

<div class="file">main.go</div>

```go
	page := PageAccueil{
		Recherche: recherche,
		Pokemons:  pokemons,
	}
```

</div>

<div>

**3.** Sur la **dernière ligne** de `accueil`, `pokemons` devient
**`page`** :

<div class="file">main.go</div>

```go
	tmpl.Execute(w, page)
```

<div class="box trap mt-4">

Oublié le 3 ? Go refuse de démarrer : `declared and not used: page`.

</div>

<div class="box trap mt-4">

Dans `index.html`, le point `.` est maintenant **la `PageAccueil`** : la
liste devient `.Pokemons`. On met à jour juste après.

</div>

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.54rem !important; }
</style>

<!--
Comme PagePokemon en séance 2 : Execute n'accepte qu'une seule donnée. On
range la recherche et la liste dans une struct.

Le même principe que PagePokemon : "tout ce dont la page a besoin". On y
ajoutera deux champs aux étapes 5 et 6.
-->

---

# Mettez à jour `index.html`

<div class="grid grid-cols-5 gap-8 mt-2">

<div class="col-span-3">

<div class="file">templates/index.html</div>

```html
<form class="recherche" action="/">
  <input type="text" name="q" placeholder="Nom du Pokémon" value="{{.Recherche}}">
  <button>Rechercher</button>
</form>

<p class="compteur">{{len .Pokemons}} Pokémon</p>

<div class="grille">
  {{range .Pokemons}}
```

</div>

<div class="col-span-2">

Trois changements :

| Où | Ce qui change |
| --- | --- |
| `<input>` | on ajoute `value="{{.Recherche}}"` |
| le compteur | `{{len .}}` devient `{{len .Pokemons}}` |
| la boucle | `{{range .}}` devient `{{range .Pokemons}}` |

<div class="box info mt-4">

**`value`** : le texte déjà écrit dans le champ quand la page s'ouvre.

</div>

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.56rem !important; }
.slidev-layout table { font-size: 0.76rem; }
</style>

<!--
Dans {{range .Pokemons}}, le point redevient un Pokémon : {{.ID}} et
{{.Name}} dans la carte ne changent pas.
-->

---

# Relancez

<div class="grid grid-cols-5 gap-8 mt-2">

<div class="col-span-2">

On a modifié `main.go` :

1. <span class="kbd">Ctrl</span> + <span class="kbd">C</span>, puis `go run .`
2. Cherchez **`char`**

`char` **reste** dans la barre. On peut corriger sa recherche sans tout
retaper.

<div class="box info mt-4">

L'accueil normal (**localhost:8080**) affiche toujours les 151 Pokémon, avec
une barre vide.

</div>

</div>

<div class="col-span-3">

<div class="box good">
<span class="box-label">Vous devez voir</span>

<div class="browser">
  <div class="browser-bar">localhost:8080/?q=char</div>
  <img src="/img/s3-etape-4.png" />
</div>

</div>

</div>

</div>

<!--
Page blanche ou coupée : il reste un {{len .}} ou un {{range .}} sans
.Pokemons. Le terminal n'affiche rien, la page s'arrête à cet endroit.
-->

---
class: text-center
---

<div class="step-num">Étape 5</div>

# Les Pokémon d'un type

<div class="steps mt-6">
  <div><b>1</b>Le corrigé du TP 2</div>
  <div><b>2</b>Une barre de recherche</div>
  <div><b>3</b>Filtrer en Go</div>
  <div><b>4</b>Garder la recherche</div>
  <div class="on"><b>5</b>Les Pokémon d'un type</div>
  <div><b>6</b>Des types cliquables</div>
  <div><b>7</b>Ranger le code</div>
</div>

<p class="mt-8">À la fin : <code>/?type=fire</code> affiche les 12 Pokémon de type feu</p>

---

# Regardez un type dans l'API

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Ouvrez cette adresse dans un nouvel onglet :

<p class="big"><a href="https://pokeapi.co/api/v2/type/fire">pokeapi.co/api/v2/type/fire</a></p>

Dans **`pokemon`** : la liste des Pokémon de ce type. Pour chacun, un objet
**`pokemon`** avec son **`name`**.

<div class="box info mt-4">

Un **nouvel endpoint** : le **type**. Il relie un type à ses Pokémon.

</div>

<div class="box trap mt-4">

Il y a **tous** les Pokémon de feu (109), pas seulement nos 151. On gardera
ceux qui sont **dans notre liste**.

</div>

</div>

<div>

```json
{
  "id": 10,
  "name": "fire",
  …
  "pokemon": [
    {
      "pokemon": {
        "name": "charmander",
        "url": "…"
      },
      "slot": 1
    },
    {
      "pokemon": {
        "name": "charmeleon",
        "url": "…"
      },
      "slot": 1
    },
    …
  ]
}
```

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.56rem !important; line-height: 1.3 !important; }
</style>

<!--
"pokemon" deux fois : la liste s'appelle pokemon, et chaque élément contient
un objet pokemon. C'est le même cas que "types" et "type" en séance 2.

Le type relie deux entités (type et Pokémon) : c'est le "filtre par relation
entre entités" du syllabus.
-->

---

# Décrivez le type en Go

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

**1.** Au-dessus de `PageAccueil`, ajoutez :

<div class="file">main.go</div>

```go
type Membre struct {
	Pokemon Nom `json:"pokemon"`
}

type PokemonsDuType struct {
	Pokemon []Membre `json:"pokemon"`
}
```

`Nom` : la struct de la séance 2, qui n'a qu'un `name`. L'`url` est ignorée.

</div>

<div>

**2.** Sous `getEvolutions`, ajoutez :

<div class="file">main.go</div>

```go
func getType(nom string) (PokemonsDuType, error) {
	var leType PokemonsDuType
	err := appelerAPI("type/"+nom, &leType)
	return leType, err
}
```

<div class="box info mt-4">

La même forme que `getPokemon` et `getEspece`. Seuls l'adresse et le type
changent.

</div>

<div class="box trap mt-4">

`type` est un **mot réservé** de Go : on ne peut pas appeler une variable
`type`. D'où **`leType`**.

</div>

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.56rem !important; }
</style>

<!--
Membre : un élément de la liste "pokemon", donc un Pokémon membre du type.

Le slot (1 ou 2 : type principal ou secondaire) ne nous sert pas : on ne le
met pas dans la struct.

POUR TOI : ≈ interface PokemonsDuType { pokemon: { pokemon: { name: string } }[] }.
-->

---

# La fonction `filtrerParType`

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Sous `rechercher`, ajoutez :

<div class="file">main.go</div>

```go
func filtrerParType(pokemons []Pokemon, leType PokemonsDuType) []Pokemon {
	var resultat []Pokemon
	for _, pokemon := range pokemons {
		for _, membre := range leType.Pokemon {
			if membre.Pokemon.Name == pokemon.Name {
				resultat = append(resultat, pokemon)
			}
		}
	}
	return resultat
}
```

</div>

<div>

La même forme que `rechercher`, avec **deux boucles** :

1. pour chacun de **nos 151** Pokémon…
2. …on parcourt **les Pokémon du type**…
3. …s'ils ont **le même nom**, on le garde

<div class="box info mt-4">

On garde l'**ordre de nos 151** et **leur numéro** : le type ne donne que des
noms.

</div>

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.48rem !important; }
</style>

<!--
151 × 109 comparaisons : quelques millièmes de seconde, aucun problème.

membre.Pokemon.Name : on suit le JSON, comme traduction.Language.Name en
séance 2.
-->

---

# Lisez le type dans `accueil`

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

**1.** Dans `accueil`, sous le bloc de la recherche :

<div class="file">main.go</div>

```go
	nomType := r.URL.Query().Get("type")
	if nomType != "" {
		leType, err := getType(nomType)
		if err != nil {
			apiEnPanne(w, err)
			return
		}
		pokemons = filtrerParType(pokemons, leType)
	}
```

**2.** Dans la struct `PageAccueil`, ajoutez la ligne `Type` :

<div class="file">main.go</div>

```go
type PageAccueil struct {
	Recherche string
	Type      string
	Pokemons  []Pokemon
}
```

</div>

<div>

**3.** Dans `page`, en bas de `accueil`, ajoutez la ligne `Type` :

<div class="file">main.go</div>

```go
	page := PageAccueil{
		Recherche: recherche,
		Type:      nomType,
		Pokemons:  pokemons,
	}
```

**4.** Dans `index.html`, remplacez le compteur :

<div class="file">templates/index.html</div>

```html
<p class="compteur">
  {{len .Pokemons}} Pokémon
  {{if .Type}}de type {{.Type}}{{end}}
</p>
```

`{{if .Type}}…{{end}}` : affiché **seulement** si on a choisi un type.

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.5rem !important; line-height: 1.32 !important; }
.grid > div > :last-child { margin-bottom: 0; }
</style>

<!--
Le bloc du 1 : le même que pour la recherche, avec un appel à l'API en
plus. Si l'API ne répond pas : la page 500 de la séance 2.

Un type qui n'existe pas (/?type=abc) : l'API répond 404, appelerAPI renvoie
nil et une liste vide. On affiche "0 Pokémon" et "Aucun Pokémon trouvé".
-->

---

# Relancez, puis tapez l'adresse

<div class="grid grid-cols-5 gap-8 mt-2">

<div class="col-span-2">

On a modifié `main.go` :

1. <span class="kbd">Ctrl</span> + <span class="kbd">C</span>, puis `go run .`
2. Ouvrez **localhost:8080/?type=fire**

<div class="box info mt-4">
<span class="box-label">Essayez</span>

`?type=water`, `?type=dragon` (3 Pokémon), `?type=fairy`.

Et les deux ensemble : `/?q=char&type=fire`. Le `&` sépare deux
paramètres.

</div>

</div>

<div class="col-span-3">

<div class="box good">
<span class="box-label">Vous devez voir</span>

<div class="browser">
  <div class="browser-bar">localhost:8080/?type=fire</div>
  <img src="/img/s3-etape-5.png" />
</div>

</div>

</div>

</div>

<!--
Les 12 de feu : Charmander, Charmeleon, Charizard, Vulpix, Ninetales,
Growlithe, Arcanine, Ponyta, Rapidash, Magmar, Flareon, Moltres.

0 Pokémon de type fire : json:"pokemon" mal écrit (il y en a deux), ou
membre.Pokemon.Name. Ouvrir pokeapi.co/api/v2/type/fire à côté pour
comparer.
-->

---
layout: center
---

# Pause · 10 minutes

<p class="big">Au retour : des types cliquables, puis on range le code.</p>

---
class: text-center
---

<div class="step-num">Étape 6</div>

# Des types cliquables

<div class="steps mt-6">
  <div><b>1</b>Le corrigé du TP 2</div>
  <div><b>2</b>Une barre de recherche</div>
  <div><b>3</b>Filtrer en Go</div>
  <div><b>4</b>Garder la recherche</div>
  <div><b>5</b>Les Pokémon d'un type</div>
  <div class="on"><b>6</b>Des types cliquables</div>
  <div><b>7</b>Ranger le code</div>
</div>

<p class="mt-8">À la fin : un badge par type sur l'accueil, et les badges de la fiche sont des liens</p>

---

# La liste des types, en Go

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

**1.** Sous la struct `PageAccueil`, ajoutez :

<div class="file">main.go</div>

```go
var tousLesTypes = []string{"normal", "fire", "water", "grass",
	"electric", "ice", "fighting", "poison", "ground", "flying",
	"psychic", "bug", "rock", "ghost", "dragon", "steel", "fairy"}
```

**2.** Dans la struct `PageAccueil`, ajoutez la ligne `Types` :

<div class="file">main.go</div>

```go
type PageAccueil struct {
	Recherche string
	Type      string
	Types     []string
	Pokemons  []Pokemon
}
```

</div>

<div>

**3.** Dans `page`, en bas de `accueil`, ajoutez la ligne `Types` :

<div class="file">main.go</div>

```go
	page := PageAccueil{
		Recherche: recherche,
		Type:      nomType,
		Types:     tousLesTypes,
		Pokemons:  pokemons,
	}
```

| On écrit | Ça veut dire |
| --- | --- |
| `[]string{…}` | une liste de textes, écrite directement |
| `var` en dehors d'une fonction | une variable **pour tout le programme** |
| `"fire"` | les noms de **l'API**, pas `feu` |

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.5rem !important; line-height: 1.32 !important; }
</style>

<!--
Les 17 types de nos 151 Pokémon. Pas de dark : aucun des 151 premiers
Pokémon n'est de ce type.

On pourrait demander la liste à l'API (/type), mais elle contient aussi des
types inutiles ici (dark, stellar, unknown) : une liste écrite à la main est
plus simple.

Le var client du corrigé est déjà une variable de ce genre.
-->

---

# Les badges sur l'accueil

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Dans `index.html`, **juste sous** la ligne `</form>`, au-dessus de
`<p class="compteur">`, ajoutez :

<div class="file">templates/index.html</div>

```html
<nav class="filtres">
  <a class="type" href="/">Tous</a>
  {{range .Types}}
    <a class="type {{.}}" href="/?type={{.}}">{{.}}</a>
  {{end}}
</nav>
```

| On écrit | Ça veut dire |
| --- | --- |
| `{{range .Types}}` | pour chaque type de la liste… |
| `{{.}}` | …le type lui-même : `fire` |
| `class="type {{.}}"` | la classe `fire` donne la couleur du feu |
| `href="/?type={{.}}"` | le lien de l'étape 5 |

</div>

<div>

À la fin de la partie séance 3 de `style.css` :

<div class="file">static/style.css</div>

```css
.filtres {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.type {
  display: inline-block;
  text-decoration: none;
}
```

<div class="box info mt-4">

Les couleurs (`.fire`, `.water`…) sont **déjà** dans le CSS du corrigé.

</div>

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.54rem !important; line-height: 1.32 !important; }
.slidev-layout table { font-size: 0.74rem; }
.slidev-layout td, .slidev-layout th { padding: 0.24rem 0.6rem; }
</style>

<!--
Dans {{range .Types}}, le point est un simple texte (un string) : on
l'écrit {{.}} tout seul, comme le message de erreur.html.

"Tous" n'a pas de classe de couleur : il prend le gris par défaut de .type.

text-decoration: none enlève le soulignement des liens.
-->

---

# Les badges de la fiche

Dans `fiche.html`, à la **ligne 40** (dans `<ul class="types">`),
**remplacez** la ligne `<li …>` :

<div class="file">templates/fiche.html · avant</div>

```html
<li class="type {{.Type.Name}}">{{.Type.Name}}</li>
```

par ces trois lignes, où le badge devient un **lien** :

<div class="file">templates/fiche.html · après</div>

```html
<li>
  <a class="type {{.Type.Name}}" href="/?type={{.Type.Name}}">{{.Type.Name}}</a>
</li>
```

<div class="grid grid-cols-2 gap-8 mt-4">

<div class="box info">

La classe **`type {{.Type.Name}}`** passe du `<li>` au lien `<a>` : c'est
le lien qui a la couleur.

</div>

<div class="box good">

Sur la fiche de Salamèche, un clic sur **Fire** ouvre **tous les Pokémon de
feu**.

</div>

</div>

<p v-pre class="text-xs opacity-70 mt-2">
Du rouge sur <code>style="width: {{.BaseStat}}px"</code> (ligne 82) ? Pas une erreur :
VS Code ne connaît pas les <code>{{…}}</code>, Go les remplace avant le navigateur.
</p>

<style>
.slidev-layout pre.slidev-code { font-size: 0.66rem !important; }
</style>

<!--
Le li reste juste un élément de la liste ; le lien a porte la classe type
et la couleur.
-->

---

# Relancez, puis cliquez

<div class="grid grid-cols-2 gap-6 mt-2">

<div class="box good">
<span class="box-label">Sur l'accueil, après Ctrl + C et go run .</span>

<div class="browser">
  <div class="browser-bar">localhost:8080</div>
  <img src="/img/s3-etape-6.png" />
</div>

Un clic sur **Water**, puis sur **Tous**.

</div>

<div class="box good">
<span class="box-label">Sur une fiche</span>

<div class="browser">
  <div class="browser-bar">localhost:8080/pokemon/4</div>
  <img src="/img/s3-etape-6-fiche.png" />
</div>

Un clic sur le badge **Fire**.

</div>

</div>

<!--
main.go a changé (tousLesTypes) : il faut relancer.

Les badges de l'accueil sont en anglais, comme les noms : ce sont les noms
de l'API, ceux qu'on met dans l'adresse.
-->

---
class: text-center
---

<div class="step-num">Étape 7</div>

# Ranger le code

<div class="steps mt-6">
  <div><b>1</b>Le corrigé du TP 2</div>
  <div><b>2</b>Une barre de recherche</div>
  <div><b>3</b>Filtrer en Go</div>
  <div><b>4</b>Garder la recherche</div>
  <div><b>5</b>Les Pokémon d'un type</div>
  <div><b>6</b>Des types cliquables</div>
  <div class="on"><b>7</b>Ranger le code</div>
</div>

<p class="mt-8">À la fin : <code>main.go</code> est plus court, et le site marche exactement pareil</p>

---

# `main.go` est trop long

<div class="grid grid-cols-2 gap-8 mt-4 text-left">

<div>

Votre `main.go` fait **plus de 300 lignes** : les structs, les appels à
l'API, les filtres, les pages… **tout est mélangé**.

Pour retrouver une fonction, il faut faire défiler tout le fichier.

<div class="box info mt-6">
<span class="box-label">La règle de Go</span>

Tous les fichiers `.go` d'un dossier qui commencent par **`package main`**
forment **un seul programme**. Une fonction d'un fichier s'utilise dans
les autres, **sans rien importer**.

</div>

</div>

<div>

<div class="box good">
<span class="box-label">Deux bonnes pratiques</span>

1. **Un fichier par rôle** : tout ce qui parle à l'API va dans `api.go`
2. **Ne pas se répéter** : le code écrit 3 fois devient une fonction

</div>

<div class="box trap mt-4">
<span class="box-label">La règle d'or</span>

On **range**, on ne **change** rien : à la fin, le site doit marcher
**exactement** comme avant.

</div>

</div>

</div>

<!--
Le mot : factoriser (ou refactoriser). On améliore le code sans changer ce
que fait le programme.

Aujourd'hui, on ne range qu'une partie, pour montrer la méthode. Le reste
(les structs, les filtres, les pages) est la consigne 1 du TP 3.

C'est pour ça qu'on lance go run . depuis la séance 1 : le point veut dire
« tout le dossier ».

POUR TOI : ≈ découper en modules, sauf qu'en Go le package est le dossier :
pas d'import entre fichiers du même dossier.
-->

---

# Créez `api.go`

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

**1.** Dans VS Code, créez un fichier **`api.go`** à côté de `main.go`, et
écrivez :

<div class="file">api.go</div>

```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"strings"
	"time"
)
```

<div class="box info mt-4">

`package main`, comme dans `main.go` : c'est ce qui en fait **le même
programme**.

</div>

</div>

<div>

**2.** Dans `main.go`, **coupez** (<span class="kbd">Ctrl</span> +
<span class="kbd">X</span>) tout le bloc qui va de cette ligne :

```go
var client = &http.Client{Timeout: 5 * time.Second}
```

jusqu'à la **fin** de `getType` :

```go
func getType(nom string) (PokemonsDuType, error) {
	…
}
```

**3.** **Collez**-le dans `api.go`, sous les `import`.

<div class="box good mt-4">

Dans ce bloc : `client`, `appelerAPI` et les 5 fonctions `get…`. Tout ce
qui **parle à l'API**.

</div>

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.54rem !important; line-height: 1.32 !important; }
</style>

<!--
Si on a suivi les slides, ces fonctions sont à la suite dans main.go
(getType a été ajouté sous getEvolutions à l'étape 5). Sinon, les déplacer
une par une.

Pourquoi ces import dans api.go : json (Decode), fmt (Errorf), http (Client,
Get), strings (TrimPrefix de getEvolutions), time (le Timeout du client).
-->

---

# Nettoyez les `import` de `main.go`

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

`main.go` ne se sert plus de `encoding/json` ni de `time` : ils sont partis
avec le code, dans `api.go`.

En haut de `main.go`, **supprimez ces deux lignes** :

<div class="file">main.go</div>

```go
import (
	"encoding/json" // ← à supprimer
	"fmt"
	"html/template"
	"log"
	"net/http"
	"strings"
	"time"          // ← à supprimer
)
```

</div>

<div>

<div class="box trap">

Go **refuse de démarrer** s'il reste un import qui ne sert pas :

```txt
"encoding/json" imported and not used
"time" imported and not used
```

</div>

<div class="box info mt-4">

En enregistrant, VS Code **ajoute ou enlève parfois les `import` tout
seul**. C'est normal : vérifiez seulement que vous avez la même chose que
sur la slide.

</div>

</div>

</div>

<style>
.slidev-layout pre.slidev-code { font-size: 0.6rem !important; }
</style>

<!--
Les autres import restent dans main.go : fmt (apiEnPanne, main), template
(les pages), log (main), http (partout), strings (Numero, rechercher).

L'extension Go de VS Code range les import à l'enregistrement (gopls). Si
elle est installée, ils n'ont souvent rien à faire ici.
-->

---

# Relancez

<div class="grid grid-cols-5 gap-8 mt-2">

<div class="col-span-2">

On a modifié du Go :

1. <span class="kbd">Ctrl</span> + <span class="kbd">C</span>, puis `go run .`
2. Cherchez `char`, cliquez sur **Fire**, ouvrez une fiche

<div class="box good mt-4">

**Rien n'a changé** à l'écran : c'est exactement ce qu'on voulait.

</div>

<div class="box trap mt-4">

`undefined: getPokemons` ? Vous avez lancé `go run main.go`. Le **point**
de `go run .` veut dire « **tous** les fichiers du dossier ».

</div>

</div>

<div class="col-span-3">

<div class="box good">
<span class="box-label">Vous devez voir : comme à l'étape 6</span>

<div class="browser">
  <div class="browser-bar">localhost:8080</div>
  <img src="/img/s3-etape-6.png" />
</div>

</div>

</div>

</div>

<!--
Testé le 29/11/2026 : après le découpage, /?q=char donne 3 Pokémon,
/?type=fire 12, et /pokemon/1 la fiche de Bulbizarre.
-->

---

# Le même code, trois fois

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Ces deux lignes sont écrites **3 fois** dans `main.go` : dans `erreur`,
`accueil` et `fiche`.

```go
tmpl := template.Must(template.ParseFiles("templates/index.html"))
tmpl.Execute(w, page)
```

Seuls **le fichier** et **la donnée** changent.

<div class="box trap mt-4">

Pour changer la façon d'afficher une page, il faudrait modifier
**3 endroits**… et on en oublie toujours un.

</div>

</div>

<div>

**Au-dessus** de `erreur`, ajoutez :

<div class="file">main.go</div>

```go
func afficher(w http.ResponseWriter, fichier string, donnees any) {
	tmpl := template.Must(template.ParseFiles("templates/" + fichier))
	tmpl.Execute(w, donnees)
}
```

| On écrit | Ça veut dire |
| --- | --- |
| `fichier string` | le nom du template : `"index.html"` |
| `donnees any` | la donnée de la page, **de n'importe quel type** |
| `"templates/" + fichier` | colle les deux textes |

<div class="box info mt-4">

`any`, vous l'avez déjà vu : c'est le `resultat any` de `appelerAPI`.

</div>

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.5rem !important; }
.slidev-layout table { font-size: 0.72rem; }
.slidev-layout td, .slidev-layout th { padding: 0.24rem 0.5rem; }
</style>

<!--
Une donnée de n'importe quel type : un string pour erreur (le message), une
PageAccueil pour l'accueil, une PagePokemon pour la fiche.

POUR TOI : ≈ une fonction render(res, view, props).
-->

---

# Utilisez `afficher`

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

Dans `main.go`, **remplacez** les deux lignes `tmpl` des 3 fonctions par
**une seule** :

<div class="file">main.go</div>

**1.** Dans `erreur` :

```go
	afficher(w, "erreur.html", message)
```

**2.** À la fin de `accueil` :

```go
	afficher(w, "index.html", page)
```

**3.** À la fin de `fiche` :

```go
	afficher(w, "fiche.html", page)
```

</div>

<div>

<div class="box good">

Chaque page se termine maintenant par **une ligne**, et on lit tout de
suite **quel template** elle affiche.

</div>

<div class="box trap mt-4">

`"templates/"` est **déjà** dans `afficher` : écrivez `"index.html"`, pas
`"templates/index.html"`.

</div>

<div class="box info mt-4">
<span class="box-label">Relancez</span>

<span class="kbd">Ctrl</span> + <span class="kbd">C</span>, `go run .`,
puis testez `/`, `/?type=fire`, `/pokemon/1` et **`/pokemon/9999`** (la page
404 passe par `erreur`). Rien ne doit changer.

</div>

</div>

</div>

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout pre.slidev-code { font-size: 0.62rem !important; }
</style>

<!--
Avec "templates/index.html", Go cherche templates/templates/index.html : le
navigateur n'affiche rien, et le terminal montre
« http: panic serving … open templates/templates/index.html ».

main.go perd une cinquantaine de lignes au total (le bloc de l'API, puis
les tmpl). Testé le 29/11/2026.
-->

---

# Votre projet : qui fait quoi

<div class="grid grid-cols-2 gap-8 mt-2">

<div>

| Fichier | Ce qu'il contient |
| --- | --- |
| `api.go` | `client`, `appelerAPI`, les 5 fonctions `get…` |
| `main.go` | les structs, les filtres, les pages, `afficher`, `main` |

<div class="box info mt-4">
<span class="box-label">Ajouté aujourd'hui</span>

`rechercher`, `filtrerParType`, `getType`, `PageAccueil`, `tousLesTypes`,
`afficher`

</div>

<div class="box info mt-4">
<span class="box-label">Les adresses du site</span>

`/` · `/?q=char` · `/?type=fire` · `/pokemon/1`

</div>

</div>

<div>

<div class="box good">
<span class="box-label">Backend / frontend</span>

**Go** (backend) : appelle l'API, filtre, choisit la page.<br/>
**Templates** : écrivent le HTML.<br/>
**CSS** (frontend) : la mise en forme, dans le navigateur.

</div>

<div class="box trap mt-4">

`main.go` mélange encore structs, filtres et pages : vous le rangerez
**entièrement** dans le TP 3.

</div>

<div class="box good mt-4">
<span class="box-label">Le projet complet</span>

Sur GitHub, branche **seance-3** :<br/>
github.com/ynov-vinsonneau-antoine/b1-go-web-api-pokedex

</div>

</div>

</div>

<style>
.slidev-layout table { font-size: 0.74rem; }
</style>

<!--
Celui qui est perdu compare son code avec la branche seance-3, fonction par
fonction.
-->

---

# Ça ne marche pas ?

| Ce que vous voyez | La solution |
| --- | --- |
| L'adresse devient `/?q=char`, mais les 151 Pokémon restent | `main.go` pas relancé : <span class="kbd">Ctrl</span> + <span class="kbd">C</span>, `go run .` |
| La recherche ne trouve jamais rien | `"q"` dans Go et `name="q"` dans le formulaire : le même nom |
| `Char` ne trouve rien, `char` oui | le `strings.ToLower` dans `rechercher` |
| La page est blanche ou coupée | un `{{len .}}` ou `{{range .}}` sans `.Pokemons` dans `index.html` |
| `syntax error: unexpected keyword type` | une variable appelée `type` : écrivez `nomType`, `leType` |
| `0 Pokémon de type fire` | ``json:"pokemon"`` (deux fois), et `membre.Pokemon.Name` |
| Les badges sont soulignés | la règle `.type` du CSS (`text-decoration: none`) |
| `undefined: getPokemons` | lancez `go run .` (avec le point), pas `go run main.go` |
| `"time" imported and not used` | supprimez cet import dans `main.go` |
| `open templates/templates/…` | dans `afficher(…)`, écrivez `"index.html"`, sans `templates/` |
| `bind: address already in use` | un autre serveur tourne encore : <span class="kbd">Ctrl</span> + <span class="kbd">C</span> dans l'autre terminal |

<style>
h1 { margin-bottom: 0.3rem; }
.slidev-layout table { font-size: 0.6rem; }
.slidev-layout td, .slidev-layout th { padding: 0.16rem 0.6rem; }
</style>

<!--
La slide à garder ouverte pendant que tu circules.
-->

---

# Ce que vous avez fait en 3 séances

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

- un **serveur Go** et des **templates** HTML
- **4 endpoints** de l'API : la liste, un Pokémon, son espèce, un type
- des **structs** qui décrivent du JSON, même imbriqué
- des pages d'erreur **404** et **500**, et un **timeout**
- aujourd'hui : une **recherche**, un **filtre par type**, et un code
  **rangé**

</div>

<div>

<div class="box info">
<span class="box-label">Le TP 3</span>

Sur votre Pokédex : rangez **tout** le projet, ajoutez un **graphique**
des statistiques, et une recherche sur **deux types**.

</div>

<div class="box good mt-4">
<span class="box-label">Gardez votre dossier pokedex-s3</span>

C'est le point de départ du TP 3.

</div>

</div>

</div>

<!--
Le TP 3 est sur le Pokédex (diapo-tp3.md) : factorisation complète,
graphique radar Chart.js, recherche sur deux types. Rendu le 1er janvier 2027.

4 endpoints : pokemon?limit=151, pokemon/{id}, pokemon-species/{id},
type/{nom}. Plus evolution-chain dans le corrigé du TP 2.
-->
