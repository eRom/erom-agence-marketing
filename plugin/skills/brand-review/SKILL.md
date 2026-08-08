---
name: brand-review
description: "Juge un contenu contre une voix eRom (institut, perso, business) lue depuis ~/.config/caserne/marketing/, plus la grille anti-tics IA. Cette skill doit être utilisée quand l'utilisateur demande de relire, vérifier ou auditer un texte : 'relis ce post', 'brand review', 'ce texte est-il dans la voix', 'vérifie ce courrier avant envoi', 'passe ce brouillon au crible'. Rapporte des findings sourcés, classés par sévérité ; ne réécrit rien sans demande explicite."
argument-hint: "[institut|perso|business] <texte collé ou chemin de fichier>"
allowed-tools: Read, Glob, Grep, AskUserQuestion
---

# /erom-marketing:brand-review — juger un contenu contre une voix

Cette skill juge ; elle n'écrit pas et ne possède aucun référentiel propre. La
grille de relecture EST le magasin de voix :

```
~/.config/caserne/marketing/voix-socle.md
~/.config/caserne/marketing/voix-institut.md
~/.config/caserne/marketing/voix-perso.md
~/.config/caserne/marketing/voix-business.md
```

`draft-content` écrit et `brand-review` juge en lisant la même source : c'est
l'invariant du dépôt. Si le fichier du persona visé manque, le dire et
s'arrêter ; ne jamais juger contre une voix improvisée ou générique.

## Le contrat

- **Juger, pas corriger.** Le verdict liste les findings ; la réécriture
  n'intervient que sur demande explicite après le verdict.
- **Tout finding cite sa règle.** Fichier et section (`voix-perso.md` §7,
  `voix-socle.md` §2, brief projet, grille anti-tics §14). Un reproche sans
  règle source est une opinion : il se signale comme telle ou se tait.
- **Tout rapporter, classer plutôt qu'omettre.** Le tri se fait par la
  sévérité, jamais en passant un finding sous silence.

## Protocole

### 1. Identifier le persona visé

Dans l'ordre : le persona annoncé par l'utilisateur ; celui du brief éditorial
du projet d'où vient le texte ; celui que le canal et les clients déclarés des
voix suggèrent. Un doute résiduel se règle avec `AskUserQuestion`. Si le texte
ne vise manifestement aucun persona connu, le dire : c'est déjà un finding.

### 2. Charger la grille, en entier

1. `voix-socle.md` et `voix-<persona>.md`, intégralement.
2. Le brief éditorial du projet, s'il existe.
3. La grille anti-tics : `references/anti-tics-ia.md` (dans cette skill).

### 3. Les passes de relecture, dans l'ordre

| Passe | Contre quoi | Sévérité par défaut |
|---|---|---|
| 1. Interdits | socle §2 (dont cadratins, points d'exclamation), voix §8, interdits du brief projet | bloquant |
| 2. Preuve | socle §3 (l'affirmation montre sa pièce), voix §5 (la pièce est recevable pour CE persona) | bloquant |
| 3. Attributs et persona | voix §2 : chaque passage tient les « on est / on n'est pas » ; détecter la voix moyenne et le mélange de personas | majeur |
| 4. Style mécanique | voix §7 : personne grammaticale, ponctuation, formats de chiffres et dates, emphase | majeur ou mineur |
| 5. Tics IA | la grille anti-tics, en cherchant des faisceaux, pas des cas isolés (son guide de détection fait foi) | selon le faisceau |
| 6. Diffusion | voix §9 et brief projet, si le texte est destiné à publication : CTA, hashtags, mentions, liens, image | majeur |

Une affirmation factuelle invérifiable depuis la conversation se marque
« pièce à fournir », sans supposer qu'elle est fausse.

### 4. Le verdict

1. **Synthèse** : une phrase. Conforme ou non au persona visé, et le point
   dominant.
2. **Findings**, classés bloquant, majeur, mineur :

   | Extrait | Règle violée (source) | Correction suggérée |
   |---|---|---|

   La correction suggérée tient en une ligne ; elle montre, elle ne réécrit
   pas le texte entier.
3. **Couverture** : ce que la relecture n'a pas pu juger (pièces absentes,
   canal inconnu, angle mort de la voix touché).

### 5. Après le verdict

Proposer, sans le faire : appliquer les corrections bloquantes, ou relire une
version corrigée. La décision appartient à l'utilisateur.

## Angles morts découverts en jugeant

Quand un texte tombe sur un cas que la voix ne tranche pas (section 10 du
fichier de voix, ou silence complet), ne pas trancher à sa place : rendre le
verdict sur ce qui est jugeable, et signaler le cas comme candidat pour
`/erom-marketing:voix affiner <persona>`. C'est ainsi que les voix
s'améliorent : par l'usage, jamais par improvisation en cours de relecture.

## Ce que cette skill ne fait pas

- Documenter ou modifier une voix : c'est la skill `voix`.
- Rédiger un contenu neuf : c'est `draft-content`.
- Réécrire sans demande explicite.

## Ressource

- **`references/anti-tics-ia.md`** : la grille anti-tics IA commune (21
  schémas, guide de détection, faux positifs). Chargée à chaque relecture,
  passe 5 ; également utilisée par `draft-content` en auto-contrôle.
