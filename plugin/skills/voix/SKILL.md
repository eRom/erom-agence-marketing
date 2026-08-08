---
name: voix
description: "Crée et met à jour le socle commun et les trois voix de marque eRom (personas institut, perso, business), stockés dans ~/.config/caserne/marketing/. Deux modes : extraire une voix depuis la matière déjà écrite (posts publiés, stratégie, manifeste), ou affiner un fichier existant par entretien ciblé sur ses angles morts. Seule skill autorisée à écrire ces fichiers ; toutes les autres les lisent. Triggers : /erom-marketing:voix, 'crée ma voix de marque', 'documente le ton', 'mets à jour la voix institut', 'affine le socle'."
user-invocable: true
argument-hint: "[extraire|affiner] [institut|perso|business|socle]"
allowed-tools: Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash
---

# /erom-marketing:voix — écrire et tenir à jour les deux voix de marque

Cette skill produit et entretient les seuls fichiers qui définissent comment
eRom écrit : un socle commun et trois voix. Elle est la seule à les écrire.
`draft-content`, `brand-review` et toute skill future les lisent sans jamais
les modifier.

```
~/.config/caserne/marketing/voix-socle.md      la personne derrière les trois registres
~/.config/caserne/marketing/voix-institut.md
~/.config/caserne/marketing/voix-perso.md
~/.config/caserne/marketing/voix-business.md
```

Le magasin est un dépôt git local (`~/.config/caserne`, sans remote). Une voix se
modifie donc de façon tracée, et une modification malheureuse se rattrape.

## Ce que fait cette skill, et ce qu'elle ne fait pas

Elle documente une voix. Elle n'écrit aucun contenu marketing, ne relit rien et
ne publie rien. Un texte à produire relève de `draft-content`, un texte à juger
de `brand-review`.

Elle ne fabrique pas non plus une voix à partir de rien. Une voix inventée en
entretien produit un document que n'importe quelle marque pourrait signer, donc
inutile. Le mode par défaut est l'extraction depuis ce qui a déjà été écrit et
publié.

## Le socle d'abord

`voix-socle.md` porte ce qui est vrai dans les trois registres : le portrait
« Il est / Il n'est pas », les « Évite absolument », l'exigence de preuve, le
renvoi à la grille anti-tics IA. Chaque voix en hérite sans le répéter.

Conséquences pour la skill :

- Avant d'extraire ou d'affiner une voix, lire le socle en entier.
- Une règle qui vaut pour les trois registres ne s'écrit pas dans une voix :
  elle remonte au socle, par `affiner` du socle.
- Une voix ne contredit pas le socle ; si la matière d'un persona semble le
  contredire, c'est un arbitrage à soumettre à Romain, pas une exception à
  écrire.

## Choisir le mode

| Situation | Mode |
|---|---|
| Le fichier du persona n'existe pas | `extraire` |
| Il existe et la matière a bougé (nouveaux posts, repositionnement) | `extraire` puis diff |
| Il existe et il reste des angles morts à trancher | `affiner` |
| Le fichier existe et l'utilisateur demande de le « créer » | proposer `affiner`, ne jamais écraser |

Vérifier l'existence avant tout : `ls ~/.config/caserne/marketing/`.

## Mode `extraire`

Le principe : la voix est déjà écrite quelque part, sous forme de règles de
publication, de manifeste, de posts qui ont marché. On la lit, on la remonte, on
la fait valider. Romain corrige un brouillon dense au lieu de remplir une page
blanche.

1. **Réunir la matière.** Demander les chemins si l'utilisateur ne les donne pas.
   Le `CLAUDE.md` du dépôt courant déclare la matière de référence de chaque
   persona. Prendre en priorité, dans cet ordre : les textes réellement publiés,
   les règles de publication écrites avant publication, les documents de
   stratégie et de positionnement, le manifeste d'origine. Un document jamais
   confronté au public pèse moins qu'un post qui a tourné.

2. **Lire intégralement.** Pas d'échantillonnage : les interdits de langage et
   les garde-fous sont presque toujours enfouis dans une parenthèse, une note
   « ne pas faire » ou une réponse de secours préparée.

3. **Remplir les dix sections** du framework, décrit dans
   [`references/framework-voix.md`](references/framework-voix.md). Le lire en
   entier avant de rédiger : chaque section a son format, son test de validité et
   un exemple calibré sur la matière eRom.

4. **Passer le test de discrimination sur chaque phrase produite.** Si une phrase
   reste vraie en remplaçant eRom par un concurrent quelconque, elle est vide :
   la couper ou la remplacer par la version qui ne l'est pas. Ce test est la
   seule chose qui sépare un document de voix utile d'un gabarit.

5. **Citer la matière.** Toute règle non triviale porte entre parenthèses le
   fichier d'où elle vient. Une règle sans source est une invention de la session
   en cours : la marquer `[à confirmer]` plutôt que la faire passer pour acquise.

6. **Lister les angles morts.** Toute section que la matière ne permet pas de
   remplir va en section 10, formulée en question fermée. C'est l'ordre du jour
   du prochain `affiner`, et ça évite de meubler.

7. **Écrire le fichier**, puis afficher à l'utilisateur : les angles morts, et
   les règles marquées `[à confirmer]`. Proposer la commande de commit sans la
   lancer :
   `git -C ~/.config/caserne add marketing/ && git -C ~/.config/caserne commit -m "voix <persona> : <ce qui change>"`

## Mode `affiner`

1. Lire le fichier existant en entier.
2. Ouvrir sur les angles morts de la section 10, un par un, en question fermée.
   Utiliser `AskUserQuestion` quand le choix est un arbitrage à deux ou trois
   options ; poser la question en clair quand la réponse est un texte libre.
3. Proposer un diff. Jamais de réécriture complète : une voix se corrige par
   retouches, et un fichier entièrement réécrit rend la revue impossible.
4. Mettre à jour la date et la version en frontmatter, retirer de la section 10
   ce qui vient d'être tranché.
5. Proposer le commit, sans le lancer.

## Garde-fous

- **Un persona par session de rédaction.** La contamination est un phénomène de
  contexte : écrire `perso` juste après `institut` dans la même passe teinte la
  seconde par la première. Terminer, faire valider, puis ouvrir l'autre. Deux
  extractions peuvent en revanche tourner en parallèle dans deux sessions
  isolées, chacune n'ayant qu'un persona en tête.
- **Jamais d'écrasement silencieux.** Un fichier existant se met à jour par
  `Edit`, ou se remplace après avoir montré le diff et obtenu un accord explicite.
- **Ne jamais compléter par du plausible.** Si la matière ne dit pas quelle est
  la politique d'emoji, la réponse est « la matière ne le dit pas », section 10.
  Un document de voix rempli de suppositions est pire que lacunaire : les skills
  aval y obéiront comme à une règle validée.
- **Créer le dossier si besoin** : `mkdir -p ~/.config/caserne/marketing`.
- **Ne pas y ranger autre chose.** Ce dossier contient les voix, rien d'autre :
  ni brouillons, ni calendriers de campagne, ni contenus produits.
