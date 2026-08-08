---
name: draft-content
description: "Rédige un contenu de communication eRom avec une des trois voix du magasin (institut, perso, business) : post LinkedIn ou Circle, courrier banque ou administration, email, page de présentation, article. Cette skill doit être utilisée quand l'utilisateur demande de rédiger, écrire ou adapter un contenu : 'rédige un post', 'écris ce courrier', 'prépare l'email de démarchage', 'adapte ce texte pour LinkedIn'. Détermine le persona AVANT d'écrire, lit la voix depuis ~/.config/caserne/marketing/, et refuse d'écrire si le fichier de voix manque."
argument-hint: "[institut|perso|business] <type et sujet du contenu>"
allowed-tools: Read, Glob, Grep, Write, AskUserQuestion
---

# /erom-marketing:draft-content — rédiger avec une voix eRom

Cette skill écrit du contenu ; elle ne possède aucune voix. Les voix sont de la
donnée, stockées hors du plugin :

```
~/.config/caserne/marketing/voix-socle.md      la personne, commune aux trois registres
~/.config/caserne/marketing/voix-institut.md
~/.config/caserne/marketing/voix-perso.md
~/.config/caserne/marketing/voix-business.md
```

Ces fichiers se lisent, jamais ne se modifient : leur écriture appartient à la
seule skill `voix`.

## Le contrat

- **Un persona par sortie.** Le déterminer avant le premier mot, l'annoncer,
  ne jamais le mélanger aux autres. Un doute qui subsiste se règle en
  demandant, pas en devinant ni en produisant une voix moyenne.
- **Si le fichier du persona manque, s'arrêter.** Dire : « la voix <persona>
  n'existe pas encore ; l'extraire d'abord avec `/erom-marketing:voix` ». Ne
  jamais improviser une voix de substitution.
- **La preuve avant l'efficacité** (règle du socle). Une affirmation sans
  pièce ne s'écrit pas : elle se demande à l'utilisateur ou se retire.

## Protocole

### 1. Déterminer le persona

Dans l'ordre, s'arrêter à la première source qui tranche :

1. Le persona donné en argument ou dans la demande.
2. Le brief éditorial du projet courant, s'il existe (chercher un
   `brief-editorial.md` ou équivalent déclaré par le `CLAUDE.md` du projet) :
   il nomme son persona.
3. Les clients déclarés dans les chapeaux des fichiers de voix : lire les
   quatre fichiers du magasin et rapprocher le projet courant.
4. Sinon, demander avec `AskUserQuestion`, en décrivant les trois registres en
   une ligne chacun.

Annoncer le persona retenu avant d'écrire.

### 2. Charger la matière, en entier

1. `voix-socle.md` : portrait, interdits communs, exigence de preuve.
2. `voix-<persona>.md` : attributs, audience, piliers, preuve admise, spectre
   de ton, style, terminologie, diffusion.
3. Le brief éditorial du projet, s'il existe : vocabulaire maison, interdits
   propres, règles de publication du projet.

Pas d'échantillonnage : les interdits et les angles morts sont souvent en fin
de fichier. Si la section 10 de la voix laisse ouvert un point dont le contenu
demandé dépend, poser la question plutôt que trancher à la place de la voix.

### 3. Cadrer la demande

Établir avant d'écrire : le type de contenu et son canal (le spectre de ton
par canal de la voix, section 6, fixe le format), le sujet, et les pièces
disponibles : faits, chiffres, dates, sources, liens. Tout élément factuel du
texte doit provenir de l'utilisateur, du projet ou d'une pièce vérifiable. Ce
qui manque se demande ; rien ne s'invente, pas même un placeholder plausible.

### 4. Écrire

- Le format vient de la voix (section 6, spectre par canal) et du brief
  projet, jamais d'un gabarit embarqué : cette skill n'en contient aucun.
- Les règles de style (section 7) et la terminologie (section 8) s'appliquent
  mécaniquement, y compris aux titres et aux appels à l'action.
- Les règles de diffusion qui contraignent l'écriture (section 9) s'appliquent
  si le contenu est destiné à publication : nombre de CTA, hashtags, mentions,
  liens.

### 5. Auto-contrôle avant livraison

Trois passes, dans l'ordre :

1. **Interdits** : ceux du socle (section 2, cadratins compris) et de la voix
   (section 8). Zéro tolérance.
2. **Grille anti-tics IA** : appliquer
   `skills/brand-review/references/anti-tics-ia.md` (dans ce plugin) en mode
   embarqué : boucle interne, seul le texte final est livré.
3. **Attributs** : relire chaque paragraphe contre les « Ça ne sonne pas
   comme » de la voix. Un paragraphe qui sonne comme le contre-exemple se
   réécrit.

### 6. Livrer

Présenter le texte, puis en trois lignes maximum : le persona et le canal, les
règles notables appliquées (par exemple : lien en commentaire, zéro hashtag),
et ce qui manque encore (pièces demandées, décisions en attente). Le texte est
un brouillon à valider, jamais un contenu publié : la publication appartient à
l'utilisateur.

## Ce que cette skill ne fait pas

- Aucune image, carte de partage ou visuel : capacité du plugin `erom-image`.
- Aucune planification de campagne (calendrier, créneaux, séquencement).
- Aucune écriture dans `~/.config/caserne/marketing/`.
- Aucune relecture formelle : juger un texte existant appartient à
  `brand-review`.
