# Contrat du dépôt

Dépôt de développement du plugin Claude Code `erom-marketing` : écrire, planifier
et relire la communication des projets eRom. Ce fichier dit comment travailler
ici.

Il ne décrit pas un état atteint. Le plugin contient aujourd'hui du matériau
importé et générique : la section « État actuel » dit précisément ce qui n'est
pas encore conforme au contrat ci-dessous.

## Structure

```
plugin/                          seul dossier distribué (source marketplace git-subdir)
  .claude-plugin/plugin.json     manifeste
  skills/<nom>/SKILL.md          une skill par dossier
  skills/<nom>/references/       matière longue, lue seulement quand la skill tourne
_memory_/                        connaissance de session persistée
```

Pas d'étape de build : les skills sont du Markdown pur, écrit à la main
directement dans `plugin/`. C'est la différence avec `erom-agence-image`, dont
le `plugin/` est un artefact généré qu'on ne touche jamais.

## Les trois personas

Deux personas portent les noms des design systems de la skill `erom-design`
(`institut`, `perso`) ; le troisième, `business`, n'a pas de DS propre. Voix et
rendu visuel sont deux axes découplés depuis le 2026-08-08 : trois voix, deux
design systems. Un persona se détermine AVANT d'écrire le premier mot et ne se
mélange jamais aux autres dans une même sortie.

Un persona est un **registre durable, réutilisable d'un projet à l'autre**. Ce
n'est pas la doctrine éditoriale d'un projet donné. Le test qui sépare les deux :
**si la règle meurt avec le projet, ce n'est pas de la voix.** « Ne jamais taguer
l'Élysée » meurt avec le dossier Macron. « On ne tague jamais la personne qu'on
met en cause » survit, donc c'est de la voix.

| | `institut` | `perso` (alias geek) | `business` |
|---|---|---|---|
| Ce que c'est | sujets sérieux, professionnels ou institutionnels, rien à vendre | Romain constructeur, écrivant pour une communauté de praticiens | Romain entrepreneur, la casquette « my own business » : vendre son travail sans pression |
| Clients connus | `~/dev/macronisme-le-bilan`, courriers banque/état | le Circle de Renaud Dékode, LinkedIn technique | `~/dev/EROM-HQ/_archives_/business/formation-public` |
| Registre | nous, impersonnel, sobre, daté, sourcé, sans adjectif de renfort | direct, première personne, humour qui crève la baudruche | je incarné, chaleureux, concret |
| Jargon technique | traduit ou évité | nommé sans traduction, l'audience le connaît | interdit ou traduit, le public a peur d'être largué |
| Preuve admise | source datée et gradable, évaluation officielle, témoignage attribué | l'architecture montrée, le chiffre mesuré sur son propre cas | scène vécue, témoignage d'ancien, avant/après mesuré |
| CTA | un lien, jamais d'impératif commercial | un lien, ou rien | un seul, sans pression |
| Rendu visuel | DS institut : papier et encre, Spectral, bleu Souverain | DS perso : dark-first, OKLCH, amber | selon le client (formation : DS institut) |
| Matière de référence | `macronisme/reseaux-sociaux/posts-planning.md` | `EROM-HQ/emploi/campaigns/Post_RenaudDekode_*.md` et `Post_LinkedIn_*.md` | `formation-public/02-marketing/` |

**Renaud Dékode n'est pas une marque de Romain.** C'est un tiers, qui anime une
formation IA et une communauté Circle où Romain publie. Le persona `perso` est la
voix de Romain dans ce type de lieu, jamais une imitation de la marque hôte.

**Interdits communs aux trois personas**, portés par le socle
(`~/.config/caserne/marketing/voix-socle.md`) avec le portrait « Il est / Il
n'est pas » : superlatif sans série comparative, chiffre non étayé, promesse
chiffrée de gain, pression commerciale, point d'exclamation en son nom propre.

**Point tranché par Romain le 2026-08-08.** Le dossier Macron (contradicteur
hostile) et la formation publique (public qui a peur d'être largué) ne sont pas
deux clients du même persona : la formation relève de `business`. Décisions,
architecture et verbatim de la déclaration de besoin dans
`.claude/notes/2026-08-08-architecture-voix.md`.

## La voix

Les voix vivent hors du dépôt : un socle commun dont chaque voix hérite sans le
répéter, et trois registres.

```
~/.config/caserne/marketing/voix-socle.md
~/.config/caserne/marketing/voix-institut.md
~/.config/caserne/marketing/voix-perso.md
~/.config/caserne/marketing/voix-business.md
```

Pourquoi hors du dépôt : le plugin est public et MIT alors que la voix est
privée ; une retouche de voix ne doit pas déclencher une republication de plugin
et une purge de cache marketplace ; et les clients vivent dans des dépôts
distincts dont aucun ne doit posséder la voix des autres. `~/.config/caserne` est
déjà le magasin de contexte de l'agence, versionné en git local.

Ce dépôt n'a pas de remote : la voix n'existe que sur ce Mac. Acceptable, parce
qu'elle est réextractible à tout moment depuis la matière de référence, qui elle
est publiée.

Une skill dédiée crée et met à jour ces fichiers. Aucune autre skill ne les
écrit, toutes les lisent. Si le fichier du persona retenu est absent, la skill le
dit et s'arrête : elle n'improvise pas une voix.

## Invariants

1. **Un persona par sortie.** Le déterminer d'abord, l'annoncer, s'y tenir. Un
   doute qui subsiste après lecture du projet cible se règle en demandant à
   Romain, pas en devinant ni en produisant une voix moyenne.
2. **Français.** Le plugin sert des projets français, pour un public français.
   Skills, exemples et sorties en français, y compris les descriptions de
   `SKILL.md`.
3. **La voix est de la donnée, pas de la prose enfouie dans une skill.** Une
   voix décrite à l'intérieur d'une skill n'est lisible que par elle. Écrire et
   juger sont deux skills qui doivent lire la même source : les fichiers de
   `~/.config/caserne/marketing/`.
4. **Aucune capacité dupliquée.** Les images, icônes, cartes de partage et
   filigranes sont au plugin `erom-image` (nanobanana, gpt-image). Ce plugin ne
   génère pas d'image et n'embarque aucun serveur MCP d'image.
5. **La règle vient de ce qui a déjà tourné.** Chaque consigne doit pouvoir se
   rattacher à un artefact réel : le plan de publication de macronisme, la
   stratégie marketing de la formation, un post publié. La littérature
   marketing générique (« case study », « free trial », « demo ») ne décrit
   aucun client réel et ne sert de source à rien.
6. **Seul `plugin/` est distribué.** Tout ce qui est hors de ce dossier reste
   local : notes, matière de travail, mémoire de session.

## État actuel - 2026-08-08

L'architecture des voix est décidée (trois personas + socle) et le socle
existe ; les trois registres restent à extraire. Le plugin contient encore du
matériau importé.

| Élément | État |
|---|---|
| `skills/draft-content` | refondue le 2026-08-08 : française, sans gabarit embarqué. Détermine le persona avant d'écrire, lit socle + voix + brief projet, refuse d'écrire sans fichier de voix, auto-contrôle anti-tics avant livraison. Jamais encore exécutée. |
| `skills/brand-review` | refondue le 2026-08-08 : française, juge contre le magasin de voix en six passes, findings sourcés par sévérité, ne réécrit pas sans demande. Le mélange grille/référentiel de l'importée est résolu au profit de l'invariant 3 : la grille EST le magasin. `references/anti-tics-ia.md` branchée (passe 5, + auto-contrôle de `draft-content`). Jamais encore exécutée. |
| `skills/content-creation` | supprimée le 2026-08-08 (corbeille). Importée non invocable, elle recouvrait `draft-content` ; la refonte a rendu la redondance totale. |
| `skills/voix` | mise à jour le 2026-08-08 : socle + trois personas, parallélisme par sessions isolées. Jamais encore exécutée de bout en bout. Framework en 10 sections dans `references/framework-voix.md`. |
| Les trois personas | connus des trois skills actives : `voix` écrit le magasin, `draft-content` et `brand-review` le lisent. |
| `voix-institut.md` | v3 du 2026-08-08 : registre durable seul, hérite du socle sans le répéter. Le spécifique Macron est versé dans `macronisme-le-bilan/reseaux-sociaux/brief-editorial.md`. Personne d'énonciation tranchée (l'œuvre parle, jamais « je ») ; deux angles morts (canal courrier sans corpus, pronostic). |
| `voix-perso.md` | v2 du 2026-08-08, extrait du corpus `emploi/campaigns/` lu intégralement (7 posts, dont 3 confirmés publiés). Limite en frontmatter : corpus daté de février-mars 2026, servant une campagne de visibilité emploi. Dix angles morts ouverts, cadratin tranché au socle. |
| `voix-socle.md` | v4 du 2026-08-08, complet : portrait « Il est / Il n'est pas », interdits communs (dont cadratin interdit partout, tous personas), preuve avant efficacité, renvoi anti-tics. Zéro angle mort ouvert. |
| `voix-business.md` | v2 du 2026-08-08, extrait du corpus formation complet (`02-marketing/` + manifeste `notes.md` + `README.md`). Limite en frontmatter : corpus pré-publication. Un angle mort (extraire + diff après le premier cycle publié). |
| Design du chantier | `.claude/notes/2026-08-08-architecture-voix.md` : décisions du 2026-08-08, architecture cible, ordre de travail, verbatim de la déclaration de Romain. |
| `plugin/.mcp.json` | supprimé le 2026-08-07, avec la clé `mcpServers` du manifeste. Il déclarait un serveur `nanobanana` vers un chemin inexistant ici, alors que ce serveur appartient au plugin `erom-image`. Ce plugin n'embarque aucun serveur MCP et n'a pas vocation à en embarquer. |
| Planification de campagne | promise par la description du manifeste, absente du plugin. |
| Dépôt | premier commit le 2026-08-08 : `CLAUDE.md`, `plugin/`, `.gitignore` (notes, mémoire de session et settings restent locaux, non suivis). `origin` pointe sur `https://github.com/eRom/erom-agence-marketing.git` (repo public), poussé le 2026-08-08. |

## Publication

Référencé dans la marketplace depuis le 2026-08-08 : entrée `git-subdir` dans
`~/dev/erom-marketplace/.claude-plugin/marketplace.json` (`path: "plugin"`,
`ref: "main"`), commitée localement. Pour activer : pousser ce dépôt et la
marketplace, puis `/plugin marketplace update erom-marketplace` avant
`/plugin install` (le cache local est périmé juste après un push).
