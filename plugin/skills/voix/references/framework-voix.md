# Framework de voix de marque

Le gabarit complet d'un fichier `voix-<persona>.md`. Dix sections. Chacune a un
rôle, un format, un test de validité, et un exemple calibré sur la matière eRom.

Ce gabarit décrit les fichiers de persona (`institut`, `perso`, `business`).
`voix-socle.md` a sa structure propre (portrait commun, interdits communs,
exigence de preuve, hygiène anti-IA, angles morts) : les voix héritent du socle
sans le répéter, et leurs sections ne portent que le spécifique du registre.

Les exemples cités viennent de documents réels du dépôt de chaque persona. Ils
montrent le niveau de précision attendu ; ils ne sont pas des règles déjà
validées.

## La règle qui gouverne tout le document

**Test de discrimination.** Une phrase qui reste vraie en remplaçant eRom par
n'importe quel concurrent ne dit rien. « Nous sommes clairs et authentiques » est
signable par tout le monde, donc ne pilote aucune décision d'écriture.

Une phrase discrimine quand elle interdit quelque chose que quelqu'un d'autre
ferait volontiers. « On n'écrit jamais scandale, même quand le fait est
scandaleux, parce que la pièce établit la légalité » interdit un réflexe que la
moitié des comptes politiques auraient. Elle discrimine.

Appliquer ce test à chaque phrase avant de l'écrire. Ce qui échoue se coupe.

---

## Frontmatter

Traçabilité. Sans elle, personne ne sait si le document décrit encore la marque.

```yaml
---
persona: institut | perso | business
version: 1
mise_a_jour: AAAA-MM-JJ
matiere_source:
  - chemin/du/fichier.md          # lu le AAAA-MM-JJ
  - chemin/de/l/autre.md          # lu le AAAA-MM-JJ
---
```

`matiere_source` sert à ré-extraire plus tard sans repartir en enquête.

---

## 1. Personnalité

**Rôle.** La marque décrite comme une personne, en trois ou quatre phrases. Sert
d'arbitre quand aucune règle explicite ne tranche : « est-ce que cette personne
écrirait ça ? »

**Format.** Prose. Un portrait, pas une liste d'adjectifs.

**Test.** Le portrait doit contenir au moins un trait que la marque paierait cher,
un défaut assumé. Un portrait uniquement flatteur n'arbitre rien.

**Exemple, esprit tiré de `METHODE.md` et `README.md` (institut)** : quelqu'un qui
préfère perdre un argument plutôt que de le gagner avec une source faible, qui
publie ses propres objections sur la même page que ses conclusions, et qui trouve
normal qu'on rejette ses verdicts tant qu'on garde ses pièces. Le défaut assumé :
c'est austère, et ça ne cherche pas à plaire.

---

## 2. Attributs de voix

**Rôle.** Trois à cinq attributs qui décrivent *comment* la marque parle. C'est le
cœur opérationnel du document.

**Format.** Pour chacun, quatre lignes obligatoires :

```
### <Attribut>
- **On est** : ce que ça veut dire en pratique
- **On n'est pas** : le contresens le plus probable, celui vers lequel un
  rédacteur dériverait naturellement
- **Ça sonne comme** : une phrase réelle qui l'incarne
- **Ça ne sonne pas comme** : une phrase plausible qui le trahit
```

**Test.** Le « on n'est pas » doit désigner une dérive qu'un rédacteur de bonne foi
commettrait. Si personne ne risque de commettre ce contresens, l'attribut est
décoratif. « Nous sommes rigoureux, nous ne sommes pas négligents » ne protège de
rien.

**Exemple, matière `strategie-marketing.md` (business)** :

```
### Accessible
- On est : on explique avec une machine à café, pas avec un schéma d'architecture
- On n'est pas : simplificateur au point de mentir, ni condescendant
- Ça sonne comme : « La différence entre un chatbot et un agent, avec une
  machine à café »
- Ça ne sonne pas comme : « Maîtrisez le prompt engineering et exploitez la
  puissance de l'IA »
```

### Positionnement sur les spectres

Situer la marque sur chaque axe, avec une justification d'une ligne. Un axe
laissé au milieu sans justification est un axe non tranché : il va en section 10.

| Spectre | Un bout | L'autre bout |
|---|---|---|
| Formalité | institutionnelle | conversationnelle |
| Autorité | experte, surplombante | à hauteur du lecteur |
| Émotion | chaleureuse | factuelle |
| Complexité | technique, précise | simple, accessible |
| Énergie | affirmée, dense | calme, posée |
| Humour | joueuse | sérieuse |
| Rapport au neuf | à la pointe | éprouvé, établi |

---

## 3. Audience

**Rôle.** À qui on parle, et ce que cette personne redoute. Une voix se règle sur
une peur, pas sur une cible marketing.

**Format.** Audience primaire et secondaire. Pour chacune : qui, ce qu'elle
craint, son niveau d'expertise réel, la façon dont elle veut être adressée, et ce
qui la fait décrocher.

**Test.** Nommer ce qui fait décrocher. Une audience décrite uniquement par ce
qu'elle veut ne protège d'aucune faute.

**Exemple, matière `strategie-marketing.md` (business)** : Martine, 52 ans,
assistante administrative, vingt ans d'Excel, n'a jamais ouvert ChatGPT de peur
de faire une bêtise. Ce qu'elle craint : être la plus nulle du groupe. Ce qui la
fait décrocher : un mot anglais non traduit, ou le sous-entendu que c'est facile.

---

## 4. Piliers de message

**Rôle.** Les trois à cinq idées que la marque répète sans se lasser, classées.
Un contenu qui ne sert aucun pilier n'a pas de raison d'exister.

**Format.** Pilier, hiérarchie, et le besoin d'audience auquel il répond.

**Test.** Les piliers doivent être hiérarchisés. Trois piliers d'égale importance
ne tranchent rien le jour où un texte ne peut en porter qu'un.

**Exemple (institut)** : la séparation des faits et des jugements passe avant le
verdict lui-même. Un post qui doit choisir porte la séparation, pas le verdict.

---

## 5. Preuve admise

**Rôle.** Ce qui compte comme argument dans ce persona, et ce qui n'en est pas
un. Section absente des frameworks génériques, et pourtant celle qui sépare le
plus nettement les deux voix eRom.

**Format.** Deux listes : preuves recevables, par ordre de force ; et les
arguments explicitement irrecevables, avec la raison.

**Test.** La liste des irrecevables doit contenir au moins un argument efficace.
Écarter un argument faible ne coûte rien et ne prouve rien.

**Exemple (institut), matière `METHODE.md` et `posts-planning.md`** : recevable,
un document officiel (grade A), puis plusieurs sources de presse indépendantes
(grade B), puis une allégation à source unique qui impose le conditionnel (grade
C). Irrecevable bien qu'efficace : un taux global de promesses tenues, écarté
parce qu'il repose sur des observatoires de grade C, alors même qu'il ferait un
bon post.

**Exemple (business), matière `strategie-marketing.md`** : recevable, un témoignage
d'ancien, une réalisation montrable, une attestation. Irrecevable bien
qu'efficace : toute promesse chiffrée de gain de temps, écartée pour
incompatibilité avec la marque et avec le droit des pratiques commerciales.

---

## 6. Spectre de ton

**Rôle.** Comment la voix se module selon le canal et la situation sans changer
d'attributs. Les attributs sont fixes ; le ton monte ou baisse leur volume.

**Format.** Deux tableaux : ton par canal, ton par situation. Chaque ligne dit
quel attribut on monte et lequel on baisse, avec un exemple de phrase.

**Test.** Une modulation qui ferait disparaître un attribut n'est pas une
modulation, c'est une seconde voix. Elle signale soit une erreur, soit un persona
manquant.

**Exemple (institut)** : au lancement d'une pièce, on monte la densité factuelle ;
face à une contestation, on monte la transparence et on baisse la densité, en
renvoyant vers la décharge déjà publiée. Dans les deux cas la sobriété reste.

---

## 7. Règles de style

**Rôle.** Les arbitrages mécaniques, tranchés une fois pour toutes, pour ne pas
les rejouer à chaque texte.

**Format.** Un tableau règle / choix / exemple. Couvrir au minimum : virgule
sérielle, casse des titres, contractions et élisions, tirets, chiffres en
lettres ou en chiffres, pourcentages, format de date et d'heure, ponctuation des
listes, point d'exclamation, majuscules d'insistance, emphase, emoji, texte des
liens, longueur de phrase et de paragraphe.

**Test.** Chaque ligne doit être vérifiable par quelqu'un qui ne connaît pas la
marque. « Ton professionnel » n'est pas une règle de style. « Un point
d'exclamation maximum par texte, zéro sur le persona institut » en est une.

---

## 8. Terminologie

**Rôle.** Le lexique. C'est la section la plus consultée en relecture.

**Format.** Cinq blocs.

1. **Termes préférés** : tableau « on écrit / on n'écrit pas / pourquoi ».
2. **Termes interdits** : le mot, et la raison de l'interdiction. La raison est
   obligatoire, sans elle l'interdit sera contourné de bonne foi.
3. **Noms propres** : casse exacte des produits, projets et titres, usage de
   l'article, gestion des versions.
4. **Jargon** : ce que l'audience comprend sans explication, ce qui doit toujours
   être traduit, ce qui doit être développé à la première occurrence.
5. **Langage inclusif et neutre** : les conventions retenues.

**Test.** La liste des interdits doit contenir des formules que la marque serait
tentée d'employer. Interdire des mots que personne n'écrirait ne sert à rien.

**Exemple (business), matière `strategie-marketing.md`** : interdits
« révolutionnaire », « prompt engineering », « transformer votre business »,
« exploitez la puissance de l'IA ». Raison explicite : ces formules appartiennent
aux vendeurs de rêve dont le positionnement se démarque.

**Exemple (institut), matière `posts-planning.md`** : interdits « scandale »,
« illégal », « coup d'État ». Raison explicite : les pièces établissent la
légalité constitutionnelle, et c'est la première décharge qui tient. Le mot
détruirait la crédibilité du dossier avant d'avoir été lu.

---

## 9. Règles de diffusion qui contraignent l'écriture

**Rôle.** Les contraintes de publication qui changent le texte lui-même. Le
calendrier, les créneaux et la cadence n'ont rien à faire ici : ils relèvent de
la planification de campagne.

**Format.** Politique de hashtags, mentions autorisées et interdites, nombre et
nature des appels à l'action, traitement des liens, arbitrage entre image jointe
et carte de partage, réponses de secours à préparer avant publication, et ce
qu'on ne publie jamais.

**Test.** Chaque règle doit avoir un effet visible sur le texte produit. « Publier
le mardi » n'en a aucun et n'appartient pas à ce document. « Zéro ou un hashtag,
le reste est du bruit » en a un.

**Exemple (institut), matière `posts-planning.md`** : ne jamais taguer l'Élysée,
un ministre ou un président de chambre, parce que ça déclenche du ratio stérile
et zéro lecture du dossier. Ne jamais publier un post avant que la pièce qu'il
cite existe dans la base. Préparer les réponses de secours avant d'envoyer, pas
après la première contestation.

**Exemple (business), matière `posts-de-lancement.md`** : un post porte une idée et
une seule. Un appel à l'action maximum. Le lien sort du corps du post et va en
commentaire quand la plateforme pénalise les liens sortants.

---

## 10. Angles morts

**Rôle.** Ce que la matière ne tranche pas encore. Cette section est la preuve
que le document est honnête, et l'ordre du jour du prochain `affiner`.

**Format.** Une liste de questions fermées, chacune rattachée à la section
qu'elle bloque.

**Test.** Une question ouverte du type « quelle est notre personnalité ? » n'a
rien à faire ici : elle ne se répond pas en une phrase et ne débloque rien.
Reformuler en arbitrage : « emoji sur institut, zéro ou tolérés dans les listes
de chiffres ? »

Une section vide est un bon signal. Une section 10 vide dès la première
extraction est un mauvais signal : la matière a probablement été survolée.

---

## Squelette à produire

```markdown
---
persona:
version: 1
mise_a_jour:
matiere_source:
---

# Voix <persona>

## 1. Personnalité
## 2. Attributs de voix
### Positionnement sur les spectres
## 3. Audience
## 4. Piliers de message
## 5. Preuve admise
## 6. Spectre de ton
## 7. Règles de style
## 8. Terminologie
## 9. Règles de diffusion qui contraignent l'écriture
## 10. Angles morts
```
