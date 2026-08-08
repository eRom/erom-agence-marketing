# erom-marketing

Plugin Claude Code. Écrire, relire et entretenir les voix de marque eRom :
trois personas strictement séparés, un magasin de voix local, et des skills
qui refusent d'écrire sans lui.

## Le système

```
voix           crée et affine le magasin (socle + trois personas)
draft-content  rédige avec la voix du persona
brand-review   juge un texte contre la même voix
```

| Skill | Invocation |
|---|---|
| `voix` | `/erom-marketing:voix [extraire\|affiner] [institut\|perso\|business\|socle]` |
| `draft-content` | `/erom-marketing:draft-content [persona] <type et sujet>` |
| `brand-review` | `/erom-marketing:brand-review [persona] <texte ou chemin>` |

`voix` est la clé de voûte. Elle extrait chaque voix de la matière déjà écrite
et publiée, jamais d'un entretien sur page blanche : une voix inventée en
réunion est signable par n'importe quelle marque, donc inutile. Ce que la
matière ne tranche pas est consigné en questions fermées (les « angles morts »
de chaque fichier), qui font l'ordre du jour des affinages suivants.

`draft-content` et `brand-review` lisent la même source : l'une écrit avec la
voix, l'autre juge contre elle, en six passes, avec des findings qui citent
leur règle. Une grille anti-tics IA commune
(`skills/brand-review/references/anti-tics-ia.md`) équipe les deux.

## Les trois personas

Un persona se choisit avant d'écrire le premier mot ; une sortie n'en porte
jamais deux.

- **`institut`** : sujets sérieux et institutionnels, rien à vendre. L'œuvre
  qui publie parle, jamais « je » ; l'affirmation est proportionnée à sa
  preuve. Clients types : un dossier d'audit public, un courrier à une
  administration.
- **`perso`** : Romain constructeur, écrivant pour des praticiens. Capot
  ouvert, chiffres mesurés sur son propre cas, ironie qui dégonfle, jargon
  assumé.
- **`business`** : Romain entrepreneur, qui vend son travail sans pression. La
  douleur avant la technologie, donner avant de vendre, rendre autonome plutôt
  que rendre dépendant.

Un socle commun porte ce qui ne change jamais d'un registre à l'autre :
portrait, interdits transverses (dont le tiret cadratin, partout), exigence de
preuve.

## Où vit la voix

Hors du plugin, dans le magasin de contexte local :

```
~/.config/caserne/marketing/voix-socle.md
~/.config/caserne/marketing/voix-institut.md
~/.config/caserne/marketing/voix-perso.md
~/.config/caserne/marketing/voix-business.md
```

Le plugin est public, la voix est privée ; une retouche de voix ne doit pas
republier le plugin. Seule la skill `voix` écrit ces fichiers, toutes les
autres les lisent. Fichier absent : la skill le dit et s'arrête, elle
n'improvise pas une voix.

## Ce que ce plugin ne fait pas

- **Les images.** Visuels, icônes, cartes de partage et filigranes sont au
  plugin [`erom-image`](https://github.com/eRom/erom-image).
- **Le rendu visuel.** Couleurs, typographie et composants relèvent de la
  skill `erom-design` et de ses design systems, qui ne se découpent pas sur le
  même axe que les voix.
- **La publication.** Aucune skill ne poste : elles produisent des textes à
  valider, avec leurs règles de diffusion.

## Installation

```
/plugin marketplace add eRom/erom-marketplace
/plugin install erom-marketing@erom-marketplace
```

## Licence

MIT. Romain Ecarnot.
