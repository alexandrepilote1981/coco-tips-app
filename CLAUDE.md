# Déclara — suivi des pourboires et horaires

Application web pour un petit groupe de restaurants au Québec. Chaque employé déclare ses
ventes et ses pourboires par un lien privé ; le gérant voit l'ensemble, suit les virements
dus et publie l'horaire de la semaine. Interface bilingue français/anglais, le français
étant la langue par défaut.

En production sur Railway, à `declara.tips`, depuis la branche `main`.

## Démarrer et vérifier

```bash
npm install
npm start                 # écoute sur PORT, 3000 par défaut
npm test                  # node --test : tout ce qui est sous test/
```

Variables d'environnement (toutes avec une valeur de repli, l'app démarre sans configuration) :

| Variable            | Défaut                 | Rôle                                              |
| ------------------- | ---------------------- | ------------------------------------------------- |
| `PORT`              | `3000`                 | port d'écoute                                     |
| `ADMIN_PASSWORD`    | `changeme`             | accès à `/admin`                                  |
| `SCHEDULE_PASSWORD` | `horaire2026`          | accès à `/horaire` (horaire seulement, sans les montants) |
| `DB_PATH`           | `./data.sqlite`        | fichier SQLite ; sur Railway, il vit sur le volume |
| `PHOTOS_DIR`        | `<dossier de DB_PATH>/photos` | justificatifs téléversés                   |
| `RESEND_API_KEY`    | *(vide)*               | clé Resend pour les notifications par courriel ; vide = aucune notification |
| `NOTIF_EMAIL`       | *(vide)*               | adresse qui reçoit les notifications ; vide = aucune notification |
| `NOTIF_FROM`        | `Declara <notifications@declara.tips>` | expéditeur des courriels (domaine à vérifier dans Resend) |
| `APP_URL`           | `https://declara.tips` | base des liens dans les courriels                 |

Pour lancer une instance jetable sans toucher aux données locales :

```bash
DB_PATH=/tmp/essai.sqlite PORT=3999 ADMIN_PASSWORD=changeme node server.js
```

La base se crée et se migre toute seule au démarrage (`db.js`), il n'y a aucune étape de
migration manuelle.

## Ce qui existe

```
server.js                 toutes les routes HTTP, un seul fichier
db.js                     ouverture SQLite, schéma, migrations idempotentes
backup.js                 archive .zip téléchargeable (base + CSV lisibles)
pdf-horaire.js            PDF de l'horaire hebdomadaire (pdfkit)
rate-limit.js             plafond de tentatives en mémoire, sur les échecs seulement
mdp.js                    le mot de passe du lien gérant cuisine : le poser, le vérifier
notifications.js          courriels au gérant (congé demandé, message) ; off sans clé Resend
public/admin.html         tableau de bord du gérant
public/employee.html      page d'un employé, atteinte par /e/<code>
public/horaire.html       horaire seul, atteint par /horaire/<code>
public/landing.html       page de présentation publique
public/conge.html         page Accepter/Refuser ouverte depuis le courriel d'une demande de congé
public/shared/tip-math.js calcul des pourboires — chargé par le serveur ET le navigateur
public/shared/schedule-ui.js  grille d'horaire — partagée par /admin et /horaire
public/shared/noms.js     découpage prénom / nom de famille
public/shared/code-acces.js  lit le code dans l'adresse, en tolérant un lien abîmé en chemin
public/shared/secteurs.js  qui travaille où ; c'est le POSTE d'un quart qui dit son secteur
public/shared/horaire-mise-en-page.js  mise en page de la feuille — dessinée en PDF et en image
public/shared/horaire-image.js  export de la feuille en PNG (surface canvas)
public/shared/cout-main-oeuvre.js  masse salariale d'une semaine (cuisine seulement)
public/shared/absences.js  congés et vacances : plages, conflits, mise en forme des dates
public/shared/disponibilites.js  l'habitude déclarée par chaque employé, et ses accrocs
public/shared/feries.js    fériés du Québec et grosses journées de restaurant — calculés, pas saisis
public/shared/periode-paye.js  les payes aux deux semaines, ancrées à un lundi
public/shared/alerte-ferie.js  la fenêtre qui rappelle la commande avant un férié
public/shared/nouvelle-version.js  la bande « une nouvelle version est prête »
public/shared/tirer-pour-actualiser.js  « tirer pour actualiser », les trois écrans
test/                     tests node:test
```

### Les pages sont des fichiers autonomes

Chaque page de `public/` contient son HTML, son CSS et son JavaScript dans un seul fichier.
Il n'y a **ni build, ni bundler, ni framework** : le serveur sert `public/` en statique, et
ce qui est dans le dépôt est exactement ce que le navigateur reçoit. Un changement dans une
page est donc en ligne dès le déploiement, sans étape de compilation.

Chaque page suit le même patron :

- un objet `I18N = { fr: {...}, en: {...} }` et une fonction `t(cle, ...args)` ; une valeur
  peut être une chaîne ou une fonction pour les phrases à trous ;
- la langue est gardée dans `localStorage` (`coco-lang-admin` pour l'admin, `coco-lang`
  ailleurs) ;
- une fonction `render()` qui construit **toute** la page dans une chaîne de gabarit, l'écrit
  dans `#app`, puis rebranche les écouteurs d'événements ;
- l'état vit dans quelques variables au niveau du module (`overview`, `period`, `messages`…).

Conséquence à garder en tête : après un `render()`, tous les nœuds sont neufs. Une référence
DOM gardée d'avant ne pointe plus sur rien, et tout écouteur doit être rebranché. `render()`
mémorise et restaure la position de défilement, sinon chaque rafraîchissement renverrait en
haut de page.

### Ne jamais dupliquer un calcul entre le serveur et le navigateur

`public/shared/tip-math.js` est chargé par les deux côtés — `require()` sous Node,
`window.TipMath` dans le navigateur. Ce fichier existe précisément parce que le calcul avait
déjà été écrit en double et que les deux versions avaient divergé en silence : la page
affichait un montant, la base en gardait un autre. Même principe pour
`public/shared/schedule-ui.js`, partagé par `/admin` et `/horaire`.

Si une logique doit vivre des deux côtés, elle va dans `public/shared/`, avec des tests.

Le même soin vaut pour les DEUX chemins d'écriture d'une journée. La correction du gérant
(`PATCH /api/admin/entries/:id`) bornait déjà tout par `TipMath.toNumber` + `Math.max(0, …)` +
pct plafonné à 100, mais la saisie de l'employée (`POST /api/employee/:code/entries`) passait
encore par `ventes || 0` — qui gardait « abc » (une chaîne truthy), un négatif ou un pct à 300.
C'est littéralement le piège raconté en tête de `tip-math.js`, du côté écriture : la page
montrait un chiffre, la base en gardait un autre. Les deux chemins appliquent maintenant les
mêmes bornes. Couvert par `test/effacer-journee.test.mjs`, qui déclare une journée de travers
par le lien de l'employée et la relit propre.

## Salle et cuisine

Chaque employé porte un `secteur` : `salle` ou `cuisine`. Tout en découle.

La **salle** déclare des pourboires ; son horaire n'affiche que l'heure de début, parce qu'une
serveuse part quand la salle est vide et que l'heure écrite serait une promesse fausse.

La **cuisine** ne déclare rien. Son horaire affiche `début → fin`, parce qu'un cuisinier finit
à l'heure — et c'est cette heure de fin qui rend possible le calcul de la masse salariale
(`public/shared/cout-main-oeuvre.js`). C'est le coût du PLAN, pas du réel : personne ne
poinçonne. Les postes diffèrent aussi (Cuisinier / Plongeur contre Serveur / Hôtesse).

### Une couleur par poste

Chaque poste a sa teinte, et les quatre se rangent en deux familles — la couleur dit donc
**deux choses d'un coup** : le poste par la teinte exacte, le bord par la famille.

| Poste | Teinte | Famille |
| --- | --- | --- |
| Serveur | vert `#6FBF93` | froide → salle |
| Hôtesse | bleu `#6F9FDE` | froide → salle |
| Cuisinier | or `#D4A857` | chaude → cuisine |
| Plongeur | magenta `#CE6FA8` | — |

Il n'y en avait que deux avant — « poste principal » en vert, « second » en or — et le
propriétaire a mis le doigt sur ce que ça cachait : « quand un employé de la cuisine a un
chiffre cuisinier c'est vert, s'il fait un chiffre serveuse c'est aussi vert ». Pour
quelqu'un qui travaille des deux bords, ses deux sortes de quarts se ressemblaient
exactement.

**Le Plongeur a d'abord été cuivre `#C8804A`, et c'était une erreur** — signalée ainsi :
« les couleurs dans la cuisine sont trop ressemblantes ». L'or et le cuivre sont deux
oranges ; dans une barre de 4 px, c'est une seule couleur. Les candidats écartés disent
pourquoi le magenta : le **violet** tire vers le bleu de l'Hôtesse (« le problème avec ton
violet c'est que ça ressemble au bleu »), et le **turquoise** aurait déplacé le problème sur
le vert du Serveur au lieu de le régler. Le magenta ne touche aucune des trois autres
teintes, ni le rouge des alertes, qui penche vers l'orange.

Du coup l'idée des deux familles (froide = salle, chaude = cuisine) ne tient plus, et c'est
assumé : une grille ne montre jamais les quatre postes à la fois, donc la famille ne servait
à rien là où on la regardait. Lire le poste exact, oui.

`test/ui-smoke.test.mjs` mesure maintenant l'écart RVB entre les quatre barres, deux par
deux, et refuse une paire sous 70. L'ancienne paire or/cuivre était à 44 ; la plus serrée
aujourd'hui (vert et bleu) dépasse 80. Sans ce test, rien n'empêchait de recréer deux
jumelles — l'ancien test ne comparait que le Serveur et l'Hôtesse, donc il passait au vert
sur le bogue même.

**Dans la grille, la couleur passe par une BARRE sur le côté, jamais par le fond.** Le fond
appartient aux alertes, qui sont toutes rouges : colonne d'un férié, rangée d'un dépassement
d'heures, contour d'un quart posé pendant un congé. Mesuré en maquette avant de choisir :
les quatre couleurs dans le fond noyaient complètement la colonne rouge d'un férié — on
gagnait le poste et on perdait les alertes. Le test d'interface vérifie les deux, la barre
ET la neutralité du fond.

**Sur la page de l'employé, elles remplissent la pastille**, parce que cette page-là ne porte
aucune alerte rouge : le fond y est libre. Quand quelqu'un a deux quarts le même jour, c'est
le PREMIER qui teinte la journée — les quarts sont triés par heure de début, donc c'est celui
par lequel la journée commence ; les deux postes restent écrits l'un sous l'autre.

« Aujourd'hui » y a quitté l'or pour le blanc : depuis qu'un quart de cuisine est or, une
journée de cuisine avait l'air d'être aujourd'hui.

**Le vert et l'or servent aussi aux congés** (Vacances en vert, Congé en or) — la question
a été posée, et vérifiée en maquette. Ils ne se confondent pas parce qu'ils ne prennent
jamais la même forme : une absence est une CASE entière teintée qui porte son mot écrit, un
poste est un TRAIT sur une case qui porte une heure en gros.

Chaque quart peut aussi porter une **tâche** — « Prép » ou « Commande à défaire » en cuisine,
« Fermeture » ou « Terrasse » en salle. Elle n'a d'abord existé qu'en cuisine, où elle est
née ; la salle l'a eue ensuite, à la demande du propriétaire : « comme pour la cuisine, être
capable d'ajouter une note dans horaire salle ». Rien n'a été ajouté à la base pour ça — la
colonne `shifts.note` et sa validation serveur étaient déjà partagées, seul l'affichage
gardait la porte fermée.

Les **suggestions** de tâches déjà écrites (`tachesRecentes`) restent séparées par équipe, et
l'exemple du champ aussi : proposer « Commande à défaire » à une hôtesse rendrait la liste
inutilisable des deux bords.

Elle s'ajoute au poste sans le remplacer : on avait d'abord misé sur la couleur de la
pastille pour dire le poste, mais dans une grille de quatorze personnes on lit les mots, pas
les teintes. Les deux partagent **une seule ligne** (« Cuisinier · Prép »), à l'écran comme
sur la feuille — une case ne doit pas s'allonger parce qu'on a écrit une tâche, sinon la
grille ne tient plus sur un écran.

À l'écran, la tâche a sa propre ligne sous le poste, et les corps de texte de la pastille
sont serrés exprès pour que les trois lignes tiennent dans la hauteur que la case avait
déjà : écrire une tâche ne doit pas allonger la grille. Ni le poste ni la tâche ne reviennent
à la ligne (`white-space: nowrap` + ellipsis).

Les colonnes de jour ont une largeur minimale (`COLONNE_MIN` dans `schedule-ui.js`) et la
grille glisse latéralement en dessous. Les laisser rétrécir librement coupait tout sur un
téléphone — « 08:00 » devenait « 08:0 », « Serveur » devenait « Ser… ». Les 100 px ne sont pas
un chiffre rond : c'est ce qu'il faut pour qu'une plage horaire (« 17:30–01:30 ») tienne sur
une ligne.

**Les deux équipes sont à 100 px**, et c'est une décision du propriétaire : « ça fonctionne
bien côté cuisine, fais la même chose en salle ». La salle était à 62 px, ce qui suffisait à
une heure de début et un poste ; depuis qu'un quart de salle porte une note, 62 px coupent
« Fermeture » en « Ferm… ». Il y a eu entre les deux une version où la salle ne s'élargissait
que les semaines portant une note — elle épargnait le défilement aux équipes qui n'en écrivent
jamais, mais elle donnait deux grilles de salle différentes selon la semaine. Une seule
configuration est plus facile à vivre.

Ce que ça coûte, et c'est assumé : sur un téléphone la grille de salle laisse voir 2,2 jours
à la fois au lieu de 3,5. Elle glissait **déjà** latéralement à 62 px — 96 px de noms plus
sept colonnes ne tiennent sur aucun téléphone — donc c'est un glissement plus long, pas un
glissement qui apparaît.

**Ce qui reste faux, et qui est connu** : une tâche de longueur maximale ne rentre PAS dans
100 px. Mesuré à l'écran, la pastille laisse 78 px au texte et « Commande à défaire » en
demande 84 ; « Vérifie jus d'orange » en demande 79 et s'affiche « Vérifie jus d'oran ». Le
`text-overflow: ellipsis` fait son travail, mais le mot est perdu. Il faudrait 106 px de
colonne, ou rogner le rembourrage de la pastille. La feuille imprimée, elle, mesure avant
d'écrire et laisse tomber le POSTE plutôt que la tâche — elle n'a pas ce défaut.

La feuille imprimée porte **les mêmes quatre teintes**, en version papier : un fond très
pâle et une encre soutenue par poste (`COULEURS.posteFond` / `posteEncre` dans
`horaire-mise-en-page.js`). Elle était restée à l'ancien système à deux couleurs bien après
que l'écran en ait quatre — le Serveur avec le Cuisinier, l'Hôtesse avec le Plongeur — donc
le bogue d'origine y survivait intact. Le magenta du Plongeur y est choisi franchement
violet : le pâle d'une journée marquée (`marqueFond`) tire vers le saumon, et deux roses
voisins sur une feuille punaisée au mur se confondraient.

Sur la feuille imprimée il n'y a de place que pour deux lignes (une case fait 26 points de
haut), alors le poste et la tâche partagent la seconde : « Cuisinier · Prép », « Serveur ·
Fermeture ». Les DEUX feuilles les portent (`avecTaches`), le PDF comme l'image. Quand les deux
ne rentrent pas dans la colonne, mesurée par `surface.mesurer`, c'est le POSTE qui cède — sa
couleur le dit encore, la tâche n'est écrite nulle part ailleurs. Sa longueur maximale (`TACHE_MAX`) vit dans `horaire-mise-en-page.js` parce que
c'est la largeur d'une colonne de jour qui la dicte ; le champ de saisie et le serveur s'y
réfèrent tous les deux.

### L'heure de fin proposée

Une fenêtre de quart neuf arrive avec une fin déjà remplie : `finParDefaut()` dans
`schedule-ui.js`. Dans les mots du propriétaire : « mets l'heure de fin de quart à 14h30 par
défaut, et si c'est différemment je le ferai manuellement — même mieux, 14h30 ou 8h max ».

Deux règles, et c'est la **plus courte** des deux qui gagne : le service finit à **14 h 30**,
et un quart ne dépasse pas **8 h** parce qu'au-delà ça se paie en temps supplémentaire. Un
05:30 finit donc à 13:30, un 09:00 à 14:30, et à 06:30 les deux règles tombent sur la même
heure. 14 h 30 n'est retenue que si elle vient APRÈS le début — pour un quart de soir elle est
déjà passée, et la proposer donnerait un quart de 23 heures une fois passé par le calcul qui
traverse minuit.

La fin **suit le début tant qu'on n'y a pas touché**. Dès qu'on choisit une fin soi-même
(`finTouchee`), elle cesse de bouger : c'est exactement le « je le ferai manuellement ». Et
elle ne bouge **jamais sur un quart existant** (`estNeuf`) — déplacer en silence une fin déjà
enregistrée changerait des heures cédulées, le plafond de la personne et la masse salariale.

Chaque employé — **de cuisine comme de salle** — peut porter un **plafond d'heures par
semaine** (`employees.heures_max`, 0 = aucun plafond). Quand la semaine cédulée le dépasse, toute la
rangée de la personne rougit dans la grille, et ses heures s'écrivent sous son nom sous la
forme `24 h / 20 h`. Les heures s'affichent pour toute la grille et pas seulement pour ceux
qui ont un plafond : sinon les rangées n'auraient pas la même hauteur. Être pile au plafond
n'est pas un dépassement.

**Le défaut est 40 h**, et c'est la paie qui le dicte : au-delà de 40 h dans une semaine, les
heures se paient en temps supplémentaire. Tomber dedans sans s'en apercevoir coûte de
l'argent, alors « aucun plafond » (0) devient l'exception qu'on choisit. Les employés déjà en
place y sont passés par une migration marquée dans `PRAGMA user_version` — **une seule fois** :
sans ce garde, quelqu'un qu'on remet volontairement à 0 repasserait à 40 h au prochain
redéploiement et le réglage ne tiendrait jamais.

**Le plafond est un total par NUMÉRO d'employé**, pas par fiche. Quelqu'un inscrit des deux
bords a deux fiches ; son 20 h de visa ne se divise pas en deux. Le serveur recopie donc la
valeur sur toutes les fiches du même numéro (`ecrirePlafondSurToutesSesFiches`), en se servant
du numéro qui vient d'être enregistré et non de l'ancien — sinon changer le numéro et le
plafond du même coup écrirait sur les fiches de quelqu'un d'autre. Côté grille, `plafondDe()`
retient le plus PETIT plafond non nul parmi ses fiches, pour les données antérieures à cette
règle : un plafond de visa est une limite légale, et se tromper vers le haut la ferait
dépasser en silence.

**Le plafond compte les heures des DEUX équipes.** Dans les mots du propriétaire : « si un
employé dit qu'il peut faire 20 h, c'est 20 h total, c'est souvent des restrictions de visa
étudiant, et le reste est indiqué à 40 h vu que je veux pas payer de overtime ». Un plafond
porte donc sur la PERSONNE, pas sur un poste : une limite de visa ne se divise pas entre la
cuisine et la salle, et l'overtime non plus.

Ça oblige chaque grille à connaître des heures qu'elle n'affiche pas. Une porte par code ne
reçoit que les quarts de son secteur ; le serveur lui envoie donc, à côté, `heuresAilleurs` —
`{employee_id, date, heures}` et rien d'autre, seulement pour les employés `les_deux`. La
porte apprend que la personne a travaillé 7 h ailleurs ce jour-là, jamais ce qu'elle y
faisait. Sans ça, quelqu'un à 15 h de cuisine et 16 h de salle s'affichait « 15 h / 20 h »,
en vert, alors qu'il était à 31 h — et on lui ajoutait un quart en croyant qu'il restait de
la place.

La barre du haut, elle, reste à 15 h : c'est la masse salariale de la CUISINE, des heures
qu'on multiplie par un taux. Les deux chiffres ne mesurent pas la même chose — l'un est un
budget, l'autre est une personne.

Les heures et les montants sont deux permissions séparées (`avecHeures` et `voitMontants`
dans `renderWeekGrid`). Le tableau de bord montre les heures de la salle sans lui inventer de
masse salariale ; le lien de salle, partagé à toute l'équipe, n'en montre aucune — « 15 h /
20 h » sur la rangée de quelqu'un dirait à ses collègues qu'il est limité, et pourquoi.

La page d'un EMPLOYÉ n'en reçoit pas non plus (`ficheEmploye()`), et ce n'est pas pour le
protéger de lui-même : c'est sa fiche, ouverte avec son code, et personne n'y voit le taux
d'un collègue. Mais sa page ne les a jamais affichés — ils partaient parce que la requête
fait `SELECT *`, donc chaque colonne ajoutée à la table se mettait à voyager toute seule.
Un lien personnel se fait suivre plus souvent qu'on pense.

Les taux horaires et les plafonds ne sont jamais envoyés aux portes qui n'y ont pas droit — ils ne sont pas
seulement cachés à l'écran. Voir `porteParCode()` dans `server.js`, couvert par
`test/portes-horaire.test.mjs`.

## Travailler des deux bords

Certaines personnes font la cuisine ET la salle. Un employé porte donc un `secteur` qui vaut
`salle`, `cuisine` ou **`les_deux`**, et `public/shared/secteurs.js` tient toute la règle.

### Le changement de règle, et pourquoi il fallait le faire

Partout, le secteur d'un QUART se déduisait du secteur de la PERSONNE : les requêtes
filtraient sur `e.secteur`, la page employé décidait d'afficher l'heure de fin d'après
`employee.secteur`. Tant qu'une personne n'était que d'un bord, les deux revenaient au même.

Dès qu'elle est des deux, ils se séparent — et **c'est le QUART qui a raison**. Une serveuse
qui fait un midi à la plonge ne devient pas plongeuse ; c'est ce quart-là qui est en cuisine.
Le poste du quart le disait déjà : `Secteurs.duRole()` le lit, et plus rien ne devine.

Ce que ça règle du même coup, sans rien ajouter :

- le lien du gérant de cuisine ne reçoit que les quarts de cuisine, **même ceux d'un employé
  mixte** — un quart de salle ne fuit pas vers une porte qui n'y a pas droit ;
- la masse salariale ne compte que les heures de cuisine, parce qu'un quart de salle n'a pas
  d'heure de fin ;
- **« effacer la semaine » n'efface que les quarts de SA grille.** C'est le piège du lot :
  un effacement en lot n'a aucune annulation possible, et filtrer sur le secteur de la
  personne aurait emporté les quarts de salle d'un employé mixte sans que personne ne s'en
  aperçoive avant le service. Vérifié dans `test/portes-horaire.test.mjs`.

Un poste inconnu compte comme **salle**, jamais comme cuisine : se tromper vers la salle fait
apparaître un quart au mauvais endroit, se tromper vers la cuisine le ferait entrer dans un
calcul d'argent.

### Deux façons d'être des deux bords, et pourquoi les deux existent

`les_deux` sur **une seule fiche** est la façon la plus propre : un code, un lien, un
plafond, rien à rapprocher.

Mais le propriétaire travaille autrement, et c'est sa demande explicite : « il faut en créer
2, sinon la cuisine voit pas son nom dispo pour horaire… je veux que la personne soit
indiquée dans les 2, et toi tu fais les horaires perso en fonction de la collecte d'info des
numéros d'employé. » Une fiche par équipe, **le même matricule de paie sur les deux**.

`fichesDeLaMemePersonne()` dans `server.js` réunit donc les fiches par
`employee_number`, et `/api/employee/:code/shifts` rend les quarts de toutes. Les deux liens
de la personne donnent alors le MÊME horaire complet, et sa page l'écrit sous la bande —
sans cette ligne, voir apparaître des quarts qu'on n'a jamais reçus par ce lien-là ressemble
à une erreur.

**Trois bornes, parce qu'un rapprochement qui se trompe montre à quelqu'un l'horaire d'un
autre :** jamais sur un numéro vide (sinon toutes les fiches sans matricule n'en feraient
qu'une), jamais entre deux restaurants (deux commerces numérotent à partir de 1), et sur le
texte exact du numéro. Les quatre cas sont dans `test/portes-horaire.test.mjs`.

Le plafond d'heures suit la même règle : `heuresAilleursDe()` couvre les DEUX façons — les
quarts de l'autre équipe sur une fiche `les_deux`, et tout ce que fait la fiche jumelle.
Sans ça, chaque fiche resterait sous son plafond pendant que la personne le double.

Ce qui reste vrai avec deux fiches, et qu'il faut savoir : deux codes, deux liens, et les
déclarations de pourboires vivent sur la fiche de SALLE.

### Ce que ça donne à l'écran

Un employé `les_deux` apparaît dans les DEUX listes du tableau de bord et les DEUX grilles,
avec une marque « Les deux » sur sa fiche — sans elle, le voir deux fois se lirait comme un
doublon. Son secteur se change par un menu à trois choix plutôt que par les anciens boutons
« → Cuisine » / « → Salle », qu'il aurait fallu multiplier.

Sur **sa page à lui**, une seule bande d'horaire porte ses deux sortes de quarts : chacun
s'affiche d'après SON poste, donc un quart de cuisine montre `05:30 → 15:00` et un quart de
salle montre `16:00` tout court. La bande montre TOUS les quarts d'une journée et non le
premier trouvé : quelqu'un peut faire la cuisine le matin et la salle le soir, et n'en
montrer qu'un se lirait comme un quart annulé.

Et il **garde son formulaire de déclaration** (`Secteurs.declarePourboires()`) : seule la
cuisine PURE n'en a pas. Quelqu'un qui met le pied sur le plancher fait des pourboires.

### Les liens personnels

Le lien du gérant de cuisine porte les codes d'accès de son équipe, **employés mixtes
compris** — demande explicite du propriétaire : « je veux que les gérants soient en mesure de
distribuer les liens perso des employés ».

Le lien de la SALLE, lui, n'en reçoit toujours aucun, et c'est une décision, pas un oubli :
la cuisine a deux liens (gérant et lecture), la salle n'en a qu'un, partagé à toute l'équipe.
Y mettre les codes donnerait à chaque serveuse la page de ses collègues, pourboires déclarés
compris. Le propriétaire a tranché : « le code gérant salle doit pouvoir juste gérer
l'horaire, je vais gérer par mon code admin perso ».

## Ce qui se détruit, et le filet

**« Effacer la semaine » s'annule.** Le serveur renvoie les quarts qu'il vient d'effacer, la
page les garde en mémoire, et un bandeau offre « Annuler » pendant **30 secondes**. Rien
n'est gardé côté serveur : pas de corbeille à vider, pas de ligne à expirer.

Trente secondes, et pas « jusqu'au prochain rafraîchissement » : au-delà, le gérant a déjà
recommencé à poser des quarts, et remettre les anciens par-dessus ferait un mélange des deux
semaines que personne ne saurait démêler.

Les quarts reviennent avec **leurs identifiants d'origine** (`INSERT OR IGNORE`). Un quart
remis avec un id neuf casserait les liens que la page garde en mémoire, et remettre deux fois
— un double clic sur « Annuler » — créerait des doublons.

`restaurerShifts()` accepte des lignes venues du NAVIGATEUR, donc deux bornes :
l'employé doit appartenir au restaurant visé, et — pour une porte par code — le POSTE du
quart doit appartenir à son secteur. Sans ça, le lien du gérant de cuisine écrirait des
quarts de salle, ou chez le voisin. Couvert par `test/effacer-semaine.test.mjs`.

**Le piège d'Express, vu en vrai :** `/shifts/restaurer` tombait sur la route `/shifts/:id`,
déclarée plus haut. La mise à jour tournait sur un quart inexistant et répondait « ok » —
l'annulation disait « c'est fait » et ne remettait rien. Les routes de restauration doivent
rester **avant** celles en `:id`, et un test le verrouille.

Le bouton lui-même a quitté la rangée des exports pour sa propre `zone-dangereuse`. Il était
collé à « Photo de la semaine », qui est inoffensif, dans des boutons de 29 px de haut : sur
un téléphone, une tape à côté séparait publier son horaire de le détruire. Il fait maintenant
44 px et vit sous un trait.

## Le rappel de sauvegarde

Le bouton « Télécharger une sauvegarde complète » était à **4 409 px du haut** — cinq écrans
et demi de défilement — et rien ne disait jamais qu'il était temps. Un bandeau apparaît donc
en haut des Déclarations au bout de **7 jours**, ou tout de suite si aucune sauvegarde n'a
jamais été prise, **avec le bouton dedans** : un rappel qui dit « va voir plus bas » fait
défiler cinq écrans et on abandonne en chemin.

Sept jours, parce que c'est le cycle du restaurant : une semaine de déclarations, c'est ce
qu'on accepte de refaire à la main si le pire arrive. Pas moins — un bandeau qui s'affiche
tous les jours devient un meuble, et c'est exactement ce qu'on reproche au bandeau des
retards.

La date vit dans la table `reglages` (clé/valeur) et **pas dans le navigateur** : le gérant
change de téléphone, ouvre `/admin` de l'ordinateur du bureau, et un rappel qui repartirait à
zéro à chaque appareil ne vaudrait rien. Elle s'écrit **après** que l'archive soit
construite : une sauvegarde qui a planté n'en est pas une, et effacer le rappel sans que rien
ne soit sauvé est pire que pas de rappel du tout.

`jamais` et `il y a longtemps` ne se disent pas de la même façon à l'écran — c'est « jamais »
qui doit alarmer le plus, donc la valeur reste `null` tant que rien n'a été pris.

## Congés et absences

Quatre types : `conge`, `vacances`, `maladie`, `cnesst`. Quand deux absences se chevauchent,
c'est la plus lourde de conséquences qui s'affiche (`PRIORITE` dans `absences.js`) — un
accident de travail passe avant une maladie, qui passe avant des vacances. Chacune a sa
teinte dans la grille et dans la liste.

Une absence est une PLAGE (`absences.date_debut` → `date_fin`), pas une date : une semaine de
vacances est une seule entrée, pas sept. Une fin laissée vide veut dire « une seule journée »,
le cas le plus courant.

Une liste qu'on consulte ne suffit pas — personne ne la relit à chaque quart. Ce qui compte
est le marquage dans la grille : une journée d'absence s'y affiche à la place du « + », et un
quart cédulé pendant une absence notée reçoit un contour rouge. C'est précisément l'oubli
qu'on cherche à empêcher.

La section est dépliante, au-dessus de chaque grille : menu déroulant des employés, deux
calendriers, type, et la liste des absences à venir. Elle vit dans `schedule-ui.js`, donc elle
apparaît d'elle-même dans le tableau de bord ET sur les liens horaire. Les portes en lecture
seule voient les absences mais n'ont ni formulaire ni bouton pour les retirer : savoir qui est
en vacances n'est un secret pour personne dans un restaurant.

Une période déjà commencée mais pas terminée reste « à venir » — on est en plein dedans.

### L'employé demande, le gérant répond

Jusqu'ici, seul le gérant pouvait inscrire un congé, et l'employé ne voyait même pas celui
qu'on avait noté pour lui. Sa page le disait elle-même sous ses disponibilités — « pour une
semaine différente, écris au gérant » — et le gérant retranscrivait le message à la main dans
sa grille. Rapporté ainsi : « un employé n'est pas disponible comment il fait pour placer sa
demande dans horaire, je vois les demandes de mon côté mais quand je regarde côté employé je
vois rien ». Ce qu'il voyait de son côté, c'était ce qu'il avait tapé lui-même.

**Une demande EST une absence**, avec `statut = 'en_attente'` (plus `reponse` et `repondu_at`).
Accepter ne change que le statut : la journée devient alors une absence ordinaire, marquée
dans la grille et signalée si on cédule quelqu'un par-dessus. Rien n'est recopié, donc il n'y a
jamais deux vérités à tenir d'accord — et la ligne garde son identifiant d'origine, ce qu'un
test vérifie.

Le prix de ce choix : **chaque requête d'absences doit porter `statut = 'accepte'`**. Il y en a
deux, `absencesDuRestaurant()` et la branche « tous les restaurants » de
`GET /api/admin/absences` ; j'ai oublié la seconde en écrivant la première, et une demande
encore en attente marquait des journées dans la grille. Les deux sont couvertes.

**Une demande en attente ne marque RIEN dans la grille**, et c'est délibéré : une case qui
afficherait « Congé » pendant que le gérant hésite encore se lirait comme un congé accordé, et
il bâtirait sa semaine autour d'une journée qu'il n'a pas donnée. CLAUDE.md interdit par
ailleurs une cinquième couleur dans la grille. Elle se signale donc par trois choses qui ne
coûtent aucune teinte : un **bloc or en tête de la section Congés**, une **pastille sur l'en-tête
de la section** (sinon, repliée, elle ne dirait rien), et une **ligne de texte au-dessus de la
grille** — c'est celle-là qu'on voit sans rien déplier.

**Deux types seulement se demandent** : `conge` et `vacances` (`TYPES_DEMANDABLES`). `maladie` et
`cnesst` se constatent après coup — personne ne demande la permission d'être malade la semaine
prochaine — et ils changent la paie ; le gérant les inscrit lui-même comme avant. Un type
refusé ne lève pas : il **retombe sur `conge`**, parce qu'une demande rejetée en silence
disparaîtrait sans que personne ne le voie.

**Une réponse ne se donne qu'une fois** (409 au second envoi). Sans ça, un refus déjà envoyé
deviendrait une acceptation d'un double clic, et l'employé ne saurait pas laquelle des deux
vaut. Le mot du gérant est facultatif, se garde dans `reponse`, et s'affiche en italique sur la
page de la personne — un refus sans un mot fait rappeler le gérant pour rien.

Côté employé, `GET /api/employee/:code/conges` remonte **30 jours dans le passé** : une demande
refusée hier doit rester lisible, la faire disparaître le lendemain donnerait l'impression
qu'elle n'a jamais existé. Il peut **annuler la sienne tant qu'elle attend**, et plus après
(409) : le gérant a bâti sa semaine autour d'un congé accepté, le lui retirer d'un clic la
veille le lui enlèverait sous les pieds sans qu'il l'apprenne. L'effacement cherche sur
`(id, employee_id)` et pas sur l'id seul — sans ça, n'importe quel code valide effacerait la
demande de n'importe qui.

Les demandes passent par les **mêmes bornes que les absences** : il faut `peutModifier`, et une
porte ne voit que son secteur. Le lien de LECTURE des cuisiniers n'en reçoit donc aucune et
reçoit 403 s'il tente de répondre — c'est le lien qu'on envoie dans le groupe, et y laisser
répondre, c'est laisser un cuisinier s'accorder son propre congé. Tout est dans
`test/demandes-conge.test.mjs`.

Le refus se tape dans un `prompt()`, et **annuler ce prompt n'est pas un refus** : `null` veut
dire « j'ai changé d'idée », une chaîne vide veut dire « refusé sans un mot ».

Sur **sa page à lui**, une carte « Mes congés » porte le bouton « Demander un congé » et la liste
de ses demandes avec leur état — en attente, accepté, refusé — plus le mot du gérant. Le
bouton « Retirer la demande » ne s'affiche que tant qu'elle attend : un bouton qui répondrait
409 se lirait comme un bouton brisé.

## Disponibilités

`public/shared/disponibilites.js`. Ce que ça répond : « le lundi je peux rentrer à 5h30, le
mardi pas avant 9h, le jeudi pas pantoute ».

C'est **l'habitude** d'une personne, pas sa semaine. Elle la remplit une fois sur son lien
personnel et n'y retouche presque jamais — un formulaire à remplir chaque semaine, personne
ne le remplit, et au bout d'un mois la grille est à moitié vide. Les **congés** servent aux
exceptions. L'un dit la règle, l'autre dit l'exception, et les deux ne se marchent pas sur
les pieds.

Une ligne par jour de semaine (0 = lundi), trois états : pas disponible, toute la journée
(heures vides), ou une plage. La case « toute la journée » existe parce que c'est le cas de
la majorité : sans elle, il faudrait choisir deux heures sept fois pour dire « je suis
toujours là ».

### La règle à ne pas casser

**Une disponibilité n'interdit rien.** Un samedi matin où quelqu'un lâche, le gérant appelle
la personne qui avait écrit « pas le samedi » et elle dit oui pour cette fois. Si l'app
bloquait, il faudrait aller modifier sa disponibilité déclarée pour pouvoir la placer — donc
falsifier ce qu'elle a dit, juste pour contourner l'app. Et une disponibilité vieillit : une
session de cours finit, personne ne met à jour.

La grille **avertit** : la case pâlit, et à l'enregistrement d'un quart en accroc une
question sort — « Marie Tremblay a indiqué ne pas être disponible le mercredi. L'ajouter
quand même ? ». La même question sort pour un **congé**, qui est plus fort qu'une
disponibilité générale ; ce serait bizarre d'avertir pour le petit et pas pour le gros.

La question se pose **à l'enregistrement, pas au clic** : tant que l'heure n'est pas choisie,
on ne peut pas savoir s'il y a un accroc. Une seule règle, un seul moment.

### Déjà cédulé de l'autre bord

Troisième cas, né de « les deux » : la grille de cuisine ne montre pas les quarts de salle et
l'inverse, donc **rien à l'écran ne dit qu'on inscrit quelqu'un deux fois le même jour**.
Enregistrer un quart pendant qu'il y en a déjà un dans l'autre équipe sort la question
« Noémie a déjà un quart dans l'autre équipe le 28 septembre (9,5 h). L'ajouter quand même ? »

L'ordre des trois questions n'est pas arbitraire — **congé, puis double quart, puis
disponibilité**. Un congé veut dire que la personne ne rentre pas du tout, dans aucune des
deux équipes ; un double quart est un fait de CETTE semaine ; une disponibilité n'est qu'une
habitude. On ne pose qu'une question à la fois, la plus forte.

Comme les deux autres, elle n'interdit rien : un 05:30-15:00 en cuisine puis un souper en
salle, ça arrive. `quartsAilleursLeMemeJour()` lit les quarts que la grille a déjà plus les
`heuresAilleurs` des portes par code, et ne compte évidemment pas comme un double le quart
qu'on est en train de modifier.

**Et il faut réunir les fiches jumelles**, sinon l'avertissement ne sort jamais dans le cas
le plus courant. Rapporté ainsi : « Try était cédulée mardi cuisine. Je l'ai ajoutée
serveuse et ça rien fait. » Ses deux fiches portent le même matricule mais ont deux id
différents, et la grille ne cherchait que l'id de la fiche ouverte — le quart de mardi vivait
sur l'autre.

`autresFichesDe()` retrouve les fiches de même numéro dans l'effectif que le host expose. Ça
ne marche que là où l'effectif COMPLET est connu, c'est-à-dire le tableau de bord ; une porte
par code ne reçoit que son secteur, et c'est le serveur qui lui envoie `heuresAilleurs`. Les
deux chemins ne se recouvrent jamais, donc rien n'est compté deux fois. Le plafond d'heures
passe par la même fonction, pour la même raison.

### Le défaut, et « qui n'a jamais répondu »

Sans aucune ligne en base, la personne est **disponible partout**. Quelqu'un qui n'a jamais
ouvert sa page n'est donc jamais barré ni questionné.

Du coup « a dit oui à tout » et « n'a jamais ouvert la page » donneraient la même
disponibilité effective. On les distingue par l'**existence** des lignes (`aRepondu`), pas
par leur contenu — c'est ce qui permet d'afficher au gérant la liste de ceux qu'il reste à
relancer, au-dessus de la grille.

### Un quart déjà placé qui tombe hors dispo se BARRE

Demandé ainsi : « quand l'horaire est déjà fait et après l'employé se met pas disponible ».
Le quart était déjà détecté en conflit (`Disponibilites.conflit`, déjà appelé par la grille)
mais marqué trop discrètement — un contour pointillé gris que personne ne voyait. Il est
maintenant **barré d'une diagonale rouge, d'un coin à l'autre** de la case (`.shift-chip.hors-dispo`
dans `admin.html` et `horaire.html`). La diagonale est un SVG étiré (`preserveAspectRatio=none`)
pour toucher les coins quelle que soit la taille de la case ; le texte et la barre de poste
passent dessous. C'est unique à ce cas — le contour plein rouge reste réservé aux congés, plus
forts (voir « Une couleur par poste »).

**Et une alerte en tête de grille** (`.quarts-hors-dispo`, calculée dans `schedule-ui.js`) nomme
la personne et le jour : « ⚠ Marie (jeudi 30) ». Sans elle, une seule case barrée se perd dans
une grille de quatorze, et c'est justement le cas où le gérant ne regarde plus cette
semaine-là. Elle ne sort que pour les portes qui modifient (`peutModifier`).

**La détection regarde l'ÉTAT, pas les horodatages.** Un quart existe un jour où la personne
dit maintenant « pas dispo » → conflit, peu importe l'ordre dans le temps. Comparer
`disponibilites.updated_at` à la date du quart mentirait : une seule sauvegarde de dispos
réécrit les sept lignes d'un coup, donc tout aurait l'air « changé après ». L'état actuel suffit
et couvre le cas demandé.

**Ça n'INTERDIT toujours rien** — c'est la règle de `disponibilites.js` : le gérant garde le
quart, appelle la personne, ou le déplace. On avertit, fort cette fois. Couvert par
`test/ui-smoke.test.mjs` (on cédule, PUIS on met la personne « pas dispo », et le quart se barre
avec l'alerte en haut).

**Avertir hors de l'app (e-mail / texto) n'a PAS été ajouté**, et c'est une décision : l'app n'a
aucun service externe ni aucune clé API, et c'est une force — rien à exposer. L'incident Railway
d'octobre 2026 (variables d'environnement lues, clés API fuitées) l'a rappelé. Un e-mail ou un
texto demanderait un fournisseur, une clé en base/variable, le contact du gérant et la gestion
des échecs. Le signal in-app (diagonale + alerte + pastille de l'onglet) reste le canal fiable et
gratuit, comme la bande « nouvelle version ». À rouvrir seulement sur demande explicite.

### Un jour « pas dispo » doit se VOIR dans la grille

Rapporté ainsi : « on ne voit pas qu'il n'est pas disponible quand on fait l'horaire, juste
quand on appuie sur la journée ». La case existait bien (`.empty-cell.pas-dispo`, une journée
vide un jour où la personne a déclaré `disponible: false`) mais elle était si pâle — un gris à
peine plus foncé que le fond — qu'on la confondait avec une case vide ordinaire. On ne
l'apprenait qu'à la tape, par la question d'accroc.

Elle est maintenant **gris hachuré** (un `repeating-linear-gradient` à 135°), bien visible,
dans `admin.html` et `horaire.html`. Deux choses tenues exprès : ça reste **gris**, pas rouge —
le rouge est réservé aux alertes (quart barré, férié, congé, plafond), sinon la grille devient
un arbre de Noël (voir « Ce qui n'est PAS marqué » juste en dessous, qui parle de la PÂLEUR
comme canal : le hachuré reste dans ce canal gris, il ne l'ouvre pas à une teinte neuve) ; et
la case reste **cliquable**, la question sort encore à l'enregistrement — une disponibilité
n'interdit rien. Couvert par `test/ui-smoke.test.mjs` (un jour pas-dispo sans quart porte la
classe et un fond hachuré).

Les demi-disponibilités (« à partir de 9h ») restent discrètes (`dispo-partielle`, opacité) :
la personne EST là, juste plus tard — ce n'est pas un jour bloqué.

### Ce qui n'est PAS marqué

La **pâleur** plutôt qu'une couleur : la grille porte déjà les congés, les fériés, les
rangées rouges du plafond d'heures et les conflits. Une cinquième couleur en ferait un arbre
de Noël. La pâleur est un canal encore libre.

Et **rien sur la feuille imprimée**. « Placé malgré sa disponibilité » est une affaire entre
le gérant et la personne, pas une affaire de babillard.

### Le gérant distribue les liens

Les disponibilités ne servent à rien si personne ne reçoit son lien. Le lien du **gérant de
cuisine** porte donc une section dépliante « Liens de l'équipe » : chaque cuisinier, son lien
personnel, un bouton Copier, et une pastille « pas rempli » pour ceux qu'il reste à relancer.

C'est la SEULE porte qui reçoit les `access_code`, et c'est délibéré :

- **pas le lien de lecture des cuisiniers** — n'importe quel cuisinier pourrait sinon ouvrir
  la page d'un collègue et changer ses disponibilités à sa place ;
- **pas le côté salle** — le gérant n'y a pas accès (décision du propriétaire), et la page
  d'une serveuse montre ses pourboires déclarés. Un code d'accès EST la clé de la page de
  quelqu'un : le donner, c'est donner ce qu'il y a derrière.

Le serveur n'envoie les codes qu'à cette porte (`avecCodes()` dans `server.js`) ; la page ne
décide de rien, elle affiche la section seulement si les codes sont arrivés. Couvert par
`test/portes-horaire.test.mjs`, qui vérifie aussi qu'aucun code ne traîne dans le texte brut
des autres portes.

### La page d'un employé, allégée

Elle portait un bandeau de quatre totaux de période — ventes, pourboires nets, % moyen,
moyenne par client. **Retiré à la demande du propriétaire** : l'équipe ne s'en servait pas et
ça alourdissait l'écran. Le détail n'est pas perdu pour autant, chaque carte de journée porte
déjà ses ventes, ses clients, son % et son net.

Le bouton **Message** est monté dans l'en-tête, à côté du bouton de langue : c'est ce que
l'équipe cherche en premier.

Le **sélecteur de période** (2 semaines / 30 jours / Tout) est parti avec les totaux : il ne
servait qu'à les cadrer. Ce qui limite la longueur de la page, maintenant, c'est l'**état**
de la journée :

- **« À envoyer (n) »** — les journées non envoyées, ouvertes. C'est le travail à faire.
- **« Déjà envoyées (n) »** — repliées dans une section qu'on déplie au besoin.

Replié veut dire **non construit** : les cartes de la section fermée ne sont pas créées du
tout. Après un an, ça fait trois cents cartes avec leurs champs — les bâtir pour rien à
chaque ouverture rendrait l'app lente sur un téléphone. Mesuré sur douze journées envoyées :
1 594 px de page repliée contre 7 146 px dépliée, et zéro carte construite tant que c'est
fermé.

Une journée envoyée ou modifiée pendant la visite **ne saute pas** d'une section à l'autre
sous le doigt : le déplacement se fait au prochain rendu. Une carte qui disparaît à l'instant
où on tape « Envoyer » est désorientante.

### Et chaque journée est repliée, elle aussi

Demandé ainsi : « un moyen de rapetisser ça en laissant juste une ligne, et quand on clique ça
ouvre, pour que le lien serveuse et hôtesse soit moins lourd ». Une carte dépliée fait **510 px**
— plus d'un demi-écran de téléphone à elle seule. Mesuré sur cinq midis déclarés dans la
semaine, ce qui est une semaine ordinaire : la page passait de **4,0 écrans à 1,5**.

Chaque journée ne montre donc qu'une ligne : la **date** à gauche, le **net** à droite. Les
chiffres ne rétrécissent jamais (`flex: 0 0 auto`), une date longue s'ellipse plutôt que de les
pousser hors de l'écran — même règle que les fiches du tableau de bord.

Trois marques s'ajoutent au net, et ce sont elles qui rendent le repli tenable :

- **l'argent pas réglé** (« 75 $ à remettre ») — sans elle, il faudrait ouvrir les trois cents
  journées de l'année pour retrouver celle où il reste quelque chose à régler ;
- **« à renvoyer »**, quand un montant a changé depuis l'envoi ;
- **« Hôtesse »**, parce que ce jour-là le net ne veut pas dire la même chose.

**Replié veut dire non construit** — le corps de la carte n'existe pas tant qu'on n'a pas
ouvert. C'est la même raison que la section « déjà envoyées », mais d'un cran plus fin : cette
section dépliée bâtissait d'un coup trois cents formulaires complets avec leurs champs et leurs
écouteurs. Elle bâtit maintenant trois cents lignes.

**Une fois ouvert, le corps est CACHÉ et non effacé** (`display: none`). Un montant tapé dont le
`change` n'est pas encore parti ne doit pas disparaître parce qu'on a refermé la carte.

**« + Ajouter » ouvre d'elle-même la journée qu'elle vient de créer** : un bouton qui poserait
une ligne repliée se lirait comme un bouton qui ne fait rien, et c'est précisément la journée
qu'elle doit remplir tout de suite.

**Et le % de pourboire part à 10, pas à 0** (`PCT_DEFAUT` dans `employee.html`). Avant, une
journée où l'employée oubliait le % restait à 0 %, et le gérant devait la rouvrir et corriger à
la main, une par une. 10 est le taux habituel de la maison — c'était déjà le placeholder gris du
champ, qui n'engageait rien tant qu'on ne tapait pas dedans ; c'est maintenant une vraie valeur
enregistrée. L'employée la change au besoin. La même constante sert à la sortie du mode hôtesse,
qui redevient une journée de service neuve. C'est un défaut d'écran côté saisie, pas une borne
serveur : `TipMath` plafonne toujours le % à 100 et refuse un négatif, des deux côtés d'écriture.

L'état vit dans `joursOuverts` au niveau du module, comme `envoyeesOuvert` : `render()`
reconstruit toute la page, et un attribut posé sur un nœud ne survivrait pas au premier
rafraîchissement — la journée qu'on venait d'ouvrir se refermerait toute seule.

**La date, dans la carte ouverte, se donne pour ce qu'elle est.** Elle ressemblait à du texte
posé là — rien ne disait qu'on peut appuyer dessus. Signalé en regardant une vraie carte :
« ajoute une indication à côté pour qu'il sache qu'il faut appuyer là pour modifier la date ».
Elle porte donc le fond d'un champ, comme VENTES et CLIENTS, et le mot **« Modifier date »**.

**Pas d'icône de calendrier**, et c'est la mesure qui l'a retirée. La question posée était
« ça rentre-tu, "modifier date" ? » — deux fois, donc c'était le libellé voulu. Avec l'icône,
la puce coûte **239 px** et déborde une rangée de 250 px sur un écran de **320 px**, le plus
petit encore en service. Sans elle, **218 px**, et ça tient partout avec 9 px de reste.
L'icône ne portait de toute façon rien que le mot ne dise déjà : il y a « date » écrit dedans.

Le test vérifie que la puce et la poubelle tiennent côte à côte sans déborder la carte — c'est
la borne qui a décidé du libellé, et rien n'empêchait de la reperdre au prochain mot.

C'est une **étiquette qui enveloppe le champ** : taper n'importe où dans la puce ouvre le
calendrier par le comportement natif du navigateur, sans une ligne de JavaScript. Chrome,
lui, dessine sa PROPRE icône dans le champ — la puce en portait donc deux sur un ordinateur
contre une seule sur l'iPhone de l'équipe. On cache la sienne
(`::-webkit-calendar-picker-indicator`), et comme c'était elle qui ouvrait le calendrier au
clic, un `showPicker()` prend le relais — jamais quand le doigt a touché le champ lui-même,
sinon on rouvre par-dessus un calendrier déjà ouvert.

Le test regarde la **règle CSS** et non le rendu : `getComputedStyle` sur un pseudo-élément de
la zone d'ombre de WebKit rend « block » même quand la règle s'applique bel et bien. Un test
qui croit cette mesure échoue sur du code juste.

Ce que ça coûte, et c'est assumé : **une tape de plus pour déclarer sa journée**, y compris
quand il n'y en a qu'une. Une règle « ouverte s'il n'y en a qu'une » donnerait deux écrans
différents pour la même page, et c'est exactement ce qu'on a refusé pour la largeur des colonnes
de la grille de salle.

### Un enregistrement qui rate doit se voir

Tout ce qui enregistre une journée passe par `enregistrer()` dans `employee.html`. Un seul
chemin, parce que c'est la multiplication des chemins qui a créé le bogue : les quatre
endroits faisaient chacun leur « sauve, montre le ✓ », et **trois des quatre avaient oublié
d'attraper l'erreur** — le choix du sens du virement, le MONTANT dû, et la case hôtesse.
Précisément les champs qui parlent d'argent.

Mesuré en faisant échouer l'enregistrement : l'écran affichait « 75 $ dus », la base avait
0 $, et rien à l'écran ne le disait. L'employée fermait sa page convaincue d'avoir déclaré ;
le gérant ne voyait jamais le montant. Dans la cuisine d'un restaurant, le wifi coupe.

Deux décisions dans la réparation :

- **On ne remet PAS la valeur d'avant.** Elle vient de taper son chiffre ; l'effacer serait
  pire que de le laisser. On garde ce qu'elle a écrit.
- **Le marquage reste jusqu'au prochain enregistrement réussi** (`pas-enregistree` +
  `.avis-non-enregistre`). Une alerte qu'on tape « OK » disparaît, et deux minutes plus tard
  on ne sait plus laquelle des journées n'est pas rendue.

### Les fiches d'employé sont repliées

Chaque fiche ne montre d'abord qu'une ligne : le **nom** à gauche, l'**argent** à droite — le
pourboire net, et le montant en attente quand il y en a un. Le reste (code, lien, secteur,
plafond, chiffres, tableau par jour) s'ouvre d'une tape.

Pourquoi : l'onglet Déclarations faisait **10,6 écrans de téléphone** avec dix-huit
personnes, et les onglets n'y changeaient rien — ils avaient réglé le TRAJET, pas la
longueur. Ce qu'on vient y chercher est presque toujours UNE personne.

Le résumé de la ligne repliée n'est pas décoratif : c'est ce qu'on parcourt du pouce. Les
montants ne rétrécissent jamais (`flex: 0 0 auto`), un nom long s'ellipse plutôt que de les
pousser hors de l'écran.

**Le piège qu'il fallait fermer d'abord**, et c'est le propriétaire qui l'a vu : « quand je
reçois une alerte d'argent, ça m'amène direct à la bonne place ? » Les pastilles des bandeaux
sautent à une personne ou à une journée. Sur une fiche repliée, le clic aurait amené sur une
ligne fermée — ce qui se lit comme un bouton qui ne fait rien. `ouvrirEtSauter()` déplie
d'abord, redessine, ET ENSUITE défile : après un `render()` tous les nœuds sont neufs, et
une référence prise avant ne pointerait plus sur rien.

L'état vit dans `fichesOuvertes` au niveau du module, comme `fichesEnEdition` — et une fiche
en cours de modification est forcément dépliée (`ficheOuverte()`). La replier referme aussi
son édition : faire disparaître une saisie sans rien dire serait pire.

**À côté de « Copier » il y a « Ouvrir »** (`.open-btn`), sur les fiches de salle ET de
cuisine : demandé ainsi — « un piton pour accéder au portail de chaque employé pour faire des
vérifications ou des modifications sans avoir à copier le lien et le coller ». Ça amène le
gérant sur `/e/<code>`, la page de la personne, où il peut tout voir et corriger avec son
code. C'est un vrai `<a target="_blank">` et pas un bouton à écouteur : il survit à `render()`
sans rebranchement, et sur un iPhone en mode « app » (ajouté à l'écran d'accueil) un
`target="_blank"` s'ouvre dans une fenêtre avec un bouton pour revenir — pas le piège de la
photo qui s'ouvrait sans sortie (voir « Le relevé photo s'ouvre DANS la page »). Ton neutre
pour ne pas voler la vedette au « Copier » vert.

### Qui apparaît dans la liste des déclarations

`equipeSalle` ramasse les gens de salle, les mixtes — **et quiconque a déjà déclaré une
journée**, quel que soit son secteur actuel. Ce dernier cas est de l'argent, pas une
coquetterie.

Déplacer une serveuse vers la cuisine la sortait de la liste, mais ses déclarations restent
en base — donc sa pastille aussi, dans le bandeau des virements dus. La pastille pointait
alors vers une fiche qui n'existait plus : le clic ne faisait rien, et le montant dû ne
pouvait **plus jamais** être marqué comme viré. Un bandeau qui réclame de l'argent doit
toujours mener quelque part.

Les bandeaux eux-mêmes se construisent à partir de `e.entries`. Un cuisinier ne déclare rien,
n'a donc aucune entrée, et ne peut donc produire aucune pastille — remplir la cuisine n'en
crée pas une seule.

### Effacer une journée déclarée

Chaque ligne du détail par jour porte une **poubelle**, dans le tableau de bord. Avant, seule
l'employée pouvait effacer une de ses journées, depuis son lien à elle : corriger une saisie
croche obligeait à la rejoindre et à lui expliquer où taper. Demandé à la veille d'une
reprise de commerce — « je suis pas encore propriétaire, dimanche je veux effacer ça pour
repartir à zéro ».

La poubelle reste **grise au repos** et ne rougit qu'au survol : dans un tableau où chaque
rangée en porte une, une colonne de rouge se lirait comme une alerte.

La confirmation **nomme la journée**, et une journée dont le virement est déjà marqué réglé
en pose une autre, qui nomme le montant. On ne pose jamais les deux questions d'affilée :
enchaîner deux « OK » apprend surtout à taper vite. Et on ne BLOQUE pas un virement réglé —
c'est son commerce — on dit seulement que la trace part aussi.

Côté serveur, `DELETE /api/admin/entries/:id` répond **404 si la journée n'existe plus** :
un double clic ne doit pas se lire comme deux journées effacées. La photo part avec la
journée, sinon un justificatif sans sa journée resterait sur le volume pour rien.
`test/effacer-journee.test.mjs` couvre les quatre bornes, dont celle qui compte le plus :
la journée du MÊME JOUR d'un collègue ne bouge pas.

### Le relevé photo s'ouvre DANS la page

La vignette d'un relevé était un lien `target="_blank"` vers l'image brute. Rapporté ainsi :
« quand j'ouvre une photo pour valider dans mon admin il n'y a pas de bouton fermer sur mon
cell ». Sur un téléphone, cet onglet affiche le fichier image tout seul — et quand l'app est
ajoutée à l'écran d'accueil, ce que ce dépôt prévoit avec `apple-mobile-web-app-title`, il
s'ouvre **sans barre de navigateur** : ni bouton fermer, ni flèche retour. On est coincé.

La photo s'affiche donc dans une fenêtre de la page, qui se ferme de trois façons : un bouton
**pleine largeur de 48 px** — le même raisonnement que le FERMER de l'alerte des fêtes, on le
cherche d'une main sans viser —, une tape **à côté** de l'image, et la touche Échap sur un
ordinateur.

Une tape **sur l'image** ne ferme pas : on la perdrait en voulant la regarder de plus près.

**La source se vide à la fermeture** (`removeAttribute("src")`). Sans ça, la prochaine
ouverture montre une fraction de seconde la photo PRÉCÉDENTE, le temps que la nouvelle se
charge — sur un relevé qu'on valide, voir brièvement celui de quelqu'un d'autre est franchement
trompeur.

Les **deux** pages sont corrigées, `admin.html` et `employee.html` : c'est le même défaut, et
l'équipe est encore plus sur téléphone que le gérant. Le test (`test/ui-smoke.test.mjs`)
vérifie d'abord qu'il ne reste **aucun** `a[href^="/api/photos"]`, puis que le bouton est
visible à l'écran et assez haut pour le pouce — « présent dans le document » ne suffit pas,
c'est exactement ce qui manquait.

### Corriger une journée déclarée

Chaque ligne du détail par jour porte aussi un **crayon**, à gauche de la poubelle. Demandé
ainsi : « j'aimerais savoir comment modifier la déclaration d'une fille ». Avant, pour une
coquille — 1 240 $ tapé 12 400 — il fallait rejoindre l'employée et lui expliquer où taper sur
sa page à elle, ou tout effacer et lui demander de recommencer.

Le crayon est **gris au repos** comme la poubelle, et ne se colore qu'au survol : dans un
tableau où chaque rangée porte deux boutons, une colonne de couleur se lirait comme une alerte.

Une **fenêtre**, pas une édition dans le tableau : le tableau des journées glisse déjà
latéralement sur un téléphone, taper dedans serait une misère. Elle reprend la boîte de la
fenêtre de quart, que l'équipe connaît.

Quatre champs seulement — ventes, clients, %, remis — parce que c'est tout ce que l'employée
déclare. Le reste se calcule. Trois choses rendent la fenêtre sûre :

- **le net se recalcule pendant la frappe, et le montant d'AVANT reste écrit en dessous.**
  C'est ce qui dit si on corrige une coquille ou si on change vraiment quelque chose ;
- un **net négatif rougit** — il est légitime (elle a remis plus que son brut) mais en vert il
  se lirait comme une somme gagnée ;
- un **avertissement rouge** quand le virement est déjà marqué réglé. On ne BLOQUE pas, c'est
  son commerce, mais ça se lit avant la tape et pas après.

Le calcul passe par `TipMath.computeEntry` — `admin.html` charge donc `tip-math.js`. Le
recopier ici était exactement l'erreur d'origine de ce fichier : la page montrait un montant,
la base en gardait un autre.

**Trois différences avec la saisie de l'employée**, et ce sont elles qui comptent :

| | sur sa page à elle | par le crayon du gérant |
| --- | --- | --- |
| `submitted_at` | remis à NULL — la journée repasse « à envoyer » | **ne bouge pas** |
| `data_updated_at` | bouge | bouge — la trace « modifiée le … » vaut aussi pour le gérant |
| `transferred` | ne bouge pas | ne bouge pas |

La première est le vrai choix : « envoyée » doit désigner le contenu réellement transmis,
donc quand ELLE corrige, la journée retourne dans sa pile. Quand c'est le GÉRANT qui corrige,
elle n'a rien à renvoyer — la remettre dans sa liste lui ferait refaire un geste pour une
faute qui n'est pas la sienne, et ferait monter la pastille rouge à chaque coquille réparée.

**Le bouton se réarme à l'OUVERTURE de la fenêtre**, et pas seulement quand un envoi échoue.
Rapporté ainsi : « ça marchait pour un mais l'autre que j'ai voulu modifier ça s'enregistre pas
quand j'appuie sur le piton ». L'enregistrement désactive le bouton le temps de l'aller-retour
et ne le réactivait que dans le `catch` — une correction RÉUSSIE le laissait donc désactivé
pour toujours. La fenêtre se rouvrait normalement, les champs se remplissaient, et taper
« Enregistrer » ne faisait plus rien, sans un mot d'explication.

Le test qui le garde corrige **deux** journées d'affilée (`test/ui-smoke.test.mjs`). Un test
qui n'en corrige qu'une passe au vert sur le bogue même — c'est exactement ce qui s'est passé :
la vérification au navigateur n'avait fait qu'une seule correction.

**Cocher « hôtesse » change la forme de la fenêtre, comme sur la page de l'employée.** Demandé
ainsi : « quand on modifie une déclaration dans admin et on coche hôtesse, le menu devrait aussi
changer comme dans la page des employés. » Une journée d'hôtesse n'a ni clients, ni %, ni remis :
`majHotesseCorrection()` masque ces trois champs, renomme « Ventes » en « Montant reçu des
serveuses », et force pct 100 / clients 0 / remis 0 pour que le net vaille ce montant — exactement
ce que fait `corpsJourHTML()` côté employée. Sans ça, le gérant corrigeait une hôtesse avec un
formulaire de serveuse, des champs qui ne veulent rien dire ce jour-là. Le `bascule` distingue un
(dé)cochage de l'utilisateur (on force les valeurs) de la simple OUVERTURE d'une journée déjà
hôtesse (on n'y touche pas). Couvert par `test/ui-smoke.test.mjs`, qui coche, enregistre, relit la
journée en hôtesse, puis décoche et voit les champs revenir.

**La date ne se modifie pas** depuis cette fenêtre : la déplacer changerait la semaine de la
journée et pourrait créer un doublon avec une autre déjà déclarée. Effacer et refaire reste le
chemin pour ça. La photo ne bouge pas non plus.

Côté serveur, `PATCH /api/admin/entries/:id` répond **404 si la journée n'existe plus** — comme
l'effacement, un double envoi ne doit pas se lire comme deux corrections. Les nombres passent
par `TipMath.toNumber` et non `|| 0` : une saisie de travers vaut zéro et jamais NaN, qui se
propagerait dans tous les totaux du restaurant sans rien afficher d'anormal. Les montants ne
descendent pas sous zéro et le pourcentage se plafonne à 100 ; c'est le NET qui peut être
négatif, et il se calcule. Les neuf bornes sont dans `test/effacer-journee.test.mjs`, dont
celle qui compte le plus : **la journée du MÊME JOUR d'une collègue ne bouge pas**.

**Effacer un restaurant laissait des orphelins** — les absences et les disponibilités de son
monde survivaient, rattachées à des employés disparus. La route qui efface UN employé les
effaçait depuis toujours ; celle du restaurant ne les avait jamais reprises. Le test de cette
borne doit regarder **dans la base**, pas par l'API : la liste des absences passe par une
jointure sur les employés, donc une ligne orpheline n'y paraît déjà plus et le test passerait
au vert avec ou sans le correctif. Vérifié dans les deux sens.

### L'export CSV

`exportCSV()` dans `admin.html`. Quatre défauts rapportés en lisant le vrai rapport dans
Numbers, sur un iPad, avec une vraie équipe — 26 lignes pour 2 personnes qui avaient déclaré.

1. **Il listait tout l'effectif.** Un cuisinier ne déclare jamais, une serveuse peut n'avoir
   rien déclaré dans la période : ils avaient quand même leur ligne de zéros. Seuls les
   employés qui ont au moins une journée sortent maintenant, et un restaurant dont personne
   n'a déclaré ne produit **rien** — pas même un « TOTAL RESTAURANT 0,00 », qui se lirait
   comme un commerce sans ventes.
2. **Les lignes SOUS-TOTAL perdaient le numéro d'employé et le nom du restaurant**, alors
   qu'ils sont bien enregistrés. Trié ou filtré dans Numbers, un sous-total n'avait plus
   d'identité.
3. **« Moy./client » voulait dire deux choses.** Sur une journée, `ventes ÷ clients` — la
   facture moyenne. Sur un sous-total, `net ÷ clients` — le pourboire moyen. Le rapport
   affichait 17,48 $ sur la ligne et 1,73 $ sur son propre sous-total. Tout passe maintenant
   par `moyenneParClient()`, qui reprend la définition de `tip-math.js` : avoir une deuxième
   définition ici était l'erreur. Un chiffre faux est pire qu'un chiffre absent.
4. **Une personne avec UNE seule journée** recevait un SOUS-TOTAL qui répétait exactement
   cette journée. Un sous-total d'une ligne ne totalise rien.

Couvert par `test/ui-smoke.test.mjs`, qui attrape le CSV au vol — `URL.createObjectURL` est
remplacé le temps de l'appel — plutôt que de le laisser se télécharger.

### Le résumé par employé, et ce qu'une hôtesse n'a pas

**Deux boutons de téléchargement, CÔTE À CÔTE** et de largeur égale : **Résumé pour paye**
(`exportResumeCSV()`) et **Rapport total** (`exportCSV()`). Ils se choisissent l'un OU
l'autre, et un bouton posé sous l'autre se lirait comme une suite d'étapes.

Ce sont les noms du propriétaire, et ils valent mieux que ceux qu'on avait essayés : ils
disent à quoi chacun SERT, pas comment il est fait. « Résumé pour paye » répond à la question
qu'on se pose en l'ouvrant. Ils se suffisent, donc la sous-ligne qui expliquait le contenu
est partie. Mesuré à 390 px : 151 px et 153 px, sur la même ligne, aucun mot coupé.

Le rapport total reste en sourdine par sa couleur, pas par sa taille — on le sort quand
quelqu'un conteste un chiffre, pas chaque semaine, mais il se tape aussi facilement. Sur une semaine normale — douze personnes, quatre à
six journées chacune — le détaillé fait **84 lignes** : « c'est trop lourd toutes les
journées ». Le résumé en fait 14.

Ce n'est pas qu'une question de longueur. Les lignes SOUS-TOTAL du détaillé laissent vides
les quatre colonnes d'argent, donc **« combien je dois à cette personne » et « combien il me
reste à virer » n'étaient totalisés nulle part** — il fallait additionner 84 lignes à la
main. Ce sont pourtant les deux chiffres pour lesquels on ouvre le rapport.

### Le solde d'argent : DEUX colonnes, pas six

Le résumé a porté **six** colonnes d'argent — total / réglé / reste, pour chacun des deux sens
(`Je lui dois / Déjà viré / RESTE À VIRER` et `Il me doit / Déjà reçu / RESTE À RECEVOIR`).
C'était la correction d'une asymétrie réelle : le sens « on me doit » n'avait eu qu'une colonne,
et l'argent reçu y disparaissait sans laisser de trace — « on voit l'argent que j'ai viré aux
employés mais pourquoi j'ai pas de trace de l'argent qu'ils me devaient ou qu'ils m'ont payé. »

Mais six colonnes, le rapport ouvert dans Numbers sur un iPad : **« as-tu vu comme c'est
compliqué… simplifie. »** On les a donc réduites à **deux** — en se disant, à tort, qu'**une
personne n'est jamais dans les deux sens à la fois**, et en affichant un seul **net signé**
(reste-à-virer moins reste-à-recevoir) avec un mot pour le sens.

**C'était faux, et il fallait le défaire.** Rapporté ainsi : « si je dois de l'argent à Anni et
qu'Anni m'en doit, tu retires le montant qu'elle me doit de ce que je lui dois, et ça ça mêle
tout ». Ce qu'on doit à quelqu'un et ce qu'il nous doit sont **deux dettes distinctes**, qui se
règlent séparément (deux virements, dans deux sens). Les nette en un seul chiffre, et on ne sait
plus combien chacun doit à l'autre.

Donc toujours **deux colonnes**, mais **séparées**, jamais l'une moins l'autre
(`soldeResume()`) :

| colonne | ce qu'elle dit |
| --- | --- |
| `À remettre $` | ce qu'il reste à LUI virer (somme de mes dus non réglés), vide s'il n'y a rien |
| `À recevoir $` | ce qu'il reste à recevoir d'elle (somme de ses dus non réglés), vide s'il n'y a rien |

Quelqu'un dans les deux sens a les **deux** colonnes remplies. La ligne `TOTAL RESTAURANT`
additionne **chaque colonne de son côté** (toutes les « à remettre » ensemble, toutes les
« à recevoir » ensemble) — jamais un net du restaurant.

**Même règle à l'écran** (`pendingByEmployee`) : le bandeau et la fiche d'une personne portent
**deux montants séparés** quand elle est dans les deux sens — une pastille « je lui dois »
(rouge) et une « il me doit » (or), jamais soustraites. Chaque sens s'additionne pour ses
propres montants non réglés.

**La trace de l'argent DÉJÀ réglé n'est pas perdue — elle a juste changé de place.** Elle vit
dans le **Rapport total** (colonnes `Viré ?` / `Date du virement`) et dans la fiche de la
personne à l'écran. Le résumé de paye, lui, ne répond qu'à une question : reste-t-il quelque
chose à régler, et dans quel sens. Un solde entièrement réglé y affiche donc deux colonnes vides.

`test/ui-smoke.test.mjs` couvre les cas sur une seule équipe : quelqu'un à qui on doit (à
remettre seulement), quelqu'un qui doit (à recevoir seulement), **quelqu'un dans les DEUX sens
dont les 40 $ et 75 $ s'affichent séparément et non en net de 35 $**, et quelqu'un de soldé
(deux colonnes vides). Plus les deux totaux de la ligne `TOTAL RESTAURANT`.

**Une journée d'HÔTESSE n'est pas une journée de vente.** Signalé ainsi : « les hôtes n'ont
pas de client ». Sur une journée cochée hôtesse, la colonne `ventes` contient le **montant
reçu des serveuses** — c'est le libellé du champ sur sa page — et ses clients valent 0.

L'export additionnait ça dans « Ventes $ » : sur une semaine d'essai, **773 $ de pourboires
remis comptés comme des ventes**, et un taux de pourboire du restaurant à 13,6 % au lieu de
12,3 %. Les colonnes qui parlent de ventes et de clients ne regardent donc que les journées
de SERVICE (`estJourneeHotesse`), et ce qu'une hôtesse a reçu a sa propre colonne.

Une hôtesse affiche **« — »** et non « 0,00 » dans Ventes, Clients et Moy./client : un zéro
dans une colonne de moyenne se lit comme un chiffre, pas comme une absence de chiffre.

Les comptes se tiennent : une serveuse retranche de son net ce qu'elle remet, l'hôtesse
l'ajoute au sien. Le total des pourboires du restaurant reste juste, et le même argent n'est
pas compté deux fois.

### La période de paye

La barre de période offrait « 2 dernières semaines », qui est une fenêtre **glissante** :
aujourd'hui moins treize jours. Ça ne correspond à aucune paye. Demandé ainsi : « peux-tu
décoller le 2 semaines à partir d'un lundi précis, pour suivre le détail de la paye qui est
aux 2 semaines et commence un lundi ». Une paye ne roule pas, elle **tombe** : du lundi 5 au
dimanche 18, puis du 19 au 1er, et ainsi de suite. Un total pris sur une fenêtre glissante ne
se compare à aucun talon.

Le bouton **« 2 semaines de paye » REMPLACE « 2 dernières semaines »**, il ne s'ajoute pas à
côté. La première version gardait les deux, en se disant que retirer un bouton dont quelqu'un
a l'habitude coûte plus cher que de le laisser. C'était mal lire la demande — « décoller le 2
semaines à partir d'un lundi précis » veut dire changer CE bouton-là, pas en poser un second.
Rapporté ainsi, capture à l'appui, le lendemain : « t'as pas fait la modif pour les 2 semaines
de paye ». Deux boutons de quatorze jours côte à côte, dont un seul correspond à la paye,
c'est un piège à chaque ouverture.

C'est maintenant le **défaut**, et un réglage déjà enregistré en mode glissant bascule tout
seul (`readPeriod`) : le gérant ne doit pas avoir à recliquer sur chacun de ses appareils.
Tant qu'aucun lundi n'est réglé, le libellé dit « Tout l'historique » — c'est ce que les
chiffres couvrent, et laisser la ligne vide laisserait croire qu'ils cadrent une paye.

### Et une journée à la fois

Demandé en pointant la barre, juste après : « retire ça et ajoute journée ». Une paye répond à
« combien je dois pour cette quinzaine » ; une **journée** répond à « comment ça a marché
hier », et c'est la question qu'on se pose le matin en prenant son café.

Le bouton **Journée** passe AVANT celui de la paye — on lit du plus court au plus long — et il
porte la **même rangée de navigation** que la paye : `◂`, la date, `▸`. Deux rangées qui font
la même chose doivent se manœuvrer pareil, donc elles partagent leurs styles.

« Jour suivant » est **éteint sur aujourd'hui**, exactement comme « Paye suivante » : demain
n'a aucune déclaration, et le bouton donnerait un écran vide qui se lirait comme une perte de
données. Et revenir sur le bouton repart d'AUJOURD'HUI — garder le décalage ferait rouvrir
l'app sur une journée de la semaine passée sans que rien ne dise pourquoi.

**Le pas d'un jour est de l'arithmétique PURE**, `PeriodePaye.decalerJour()`, sur une date
déjà fixée. L'horloge n'est lue qu'une fois, par `todayISO()`, pour savoir quel jour on est.

La première version repartait de l'horloge à CHAQUE pas (`new Date()` puis
`setDate(getDate() - n)`). Ça marchait — vérifié sur les deux changements d'heure du Québec,
le Nouvel An et un 29 février, à 00 h 30, 02 h 30 et 23 h 30 — mais ça dépendait du fuseau de
l'appareil et de l'heure qu'il était au moment du clic. Demandé ainsi : « valide qu'il n'y a
pas de décalage de date à venir ». La bonne réponse à cette question n'est pas « j'ai
vérifié », c'est **« il n'y a plus rien à vérifier »** : sans horloge dans le pas, aucun
fuseau ne peut s'en mêler. `test/periode-paye.test.js` le verrouille aux quatre dates
piégeuses.

**« 30 derniers jours » et « Tout l'historique » sont partis eux aussi.** Demandé ainsi, en
pointant la barre : « retire ce que j'ai biffé en rouge, je veux la période de paye et la
planche pour rentrer les dates ». Il ne reste donc que deux choses dans la barre — le bouton
de la paye, et la saisie de dates à la main pour tout le reste.

Le mode `all` **existe toujours en interne** : c'est ce que la paye rend tant qu'aucun lundi
n'est réglé. Il n'a simplement plus de bouton. Et les trois modes retirés (`2w`, `month`,
`all`) reviennent sur la paye quand ils sont relus du stockage — sans ça, la page resterait
sur une période qu'aucune pastille ne nomme, et on ne saurait plus ce que les chiffres
couvrent.

Ce que ça coûte, et c'est assumé : revoir tout l'historique demande maintenant d'entrer deux
dates. Le besoin a surtout disparu de lui-même — les montants à remettre non réglés sortent
désormais quelle que soit la période (voir « Un montant à remettre ne se périme pas »), et
c'était la raison principale de passer en « Tout ».

**Tout tient dans une ancre** — le lundi d'une paye, n'importe laquelle — et une division
(`public/shared/periode-paye.js`). Les périodes d'AVANT l'ancre se calculent aussi bien que
celles d'après : quelqu'un qui règle son ancre en octobre doit pouvoir revenir sur la paye de
septembre. C'est `Math.floor` et pas `Math.trunc`, et ce n'est pas un détail — avec `trunc`,
les treize jours précédant l'ancre se rangeaient dans la période courante et gonflaient la
paye en cours.

**L'ancre vit dans `reglages`, pas dans le navigateur**, exactement comme la date de
sauvegarde : le gérant règle ça sur son téléphone, ouvre `/admin` de l'ordinateur du bureau,
et deux ancres différentes donneraient deux totaux pour la MÊME paye. Un chiffre qu'on
compare à un talon ne peut pas dépendre de l'appareil qui le regarde. Le **décalage** (quelle
paye on regarde), lui, est de la navigation et reste par appareil.

**Une ancre qui n'est pas un lundi est ramenée à son lundi, et on le DIT.** Le réglage vient
d'un calendrier où le doigt glisse ; une paye qui commencerait un mardi fausserait tout sans
rien afficher d'anormal. Mais corriger en douce ferait voir un autre chiffre que celui qu'on
pensait régler, donc une alerte nomme le lundi retenu.

**Sans ancre, l'écran DEMANDE la date** — il ne retombe pas en silence sur les deux dernières
semaines, qui donneraient un chiffre d'allure juste et faux.

**« Paye suivante » est éteint sur la paye en cours** : une paye à venir n'a aucune
déclaration, et le bouton donnerait un écran vide qui se lirait comme une perte de données.
Revenir sur l'onglet repart toujours de la paye en cours — garder le décalage ferait rouvrir
sur une paye de septembre sans que rien ne dise pourquoi.

**Le piège de l'ordre, vu en vrai :** l'ancre arrive AVEC l'aperçu, donc au tout premier
chargement la requête part sans dates et le serveur répond « tout l'historique ». L'écran
affichait alors les bonnes dates de paye au-dessus de chiffres qui couvraient l'année. On
redemande une fois, avec la bonne fenêtre — et seulement dans ce cas-là.

Ce que ça débloque sans rien ajouter : **« Résumé pour paye » sort exactement la paye**,
puisque les deux exports suivent la période choisie. C'était le nom du bouton depuis le
début ; il dit enfin la vérité.

Le calcul est couvert par `test/periode-paye.test.js` — dont la garantie qui compte : sur
vingt-sept périodes d'affilée, chaque journée appartient à exactement UNE paye, sans trou ni
recouvrement. Un trou d'un jour ferait disparaître une journée déclarée de tous les talons.
Le trajet à l'écran est dans `test/ui-smoke.test.mjs`, bornes comprises : le dimanche 4
octobre appartient à la paye précédente, le 18 à celle en cours.

### Le bandeau des retards

**Les DEUX bandeaux réutilisent les mêmes classes de pastille** (`chip-owed-employee` /
`chip-owed-employer`) — celui des retards s'en sert pour dire « en retard » contre « modifiée
après coup », celui des virements pour dire qui doit à qui. C'est le BANDEAU qui les sépare
(`banner-delay`), pas la pastille. Un test qui vise `.pending-chip` tout court attrape la
mauvaise dès que la même personne figure dans les deux, et cherche un montant dans « Marie ·
1 ».


**Une pastille par PERSONNE, pas par journée** — `regrouperParPersonne()` dans `admin.html`.
Mesuré sur une équipe de douze : le bandeau faisait **3 486 px**, quatre écrans de téléphone,
57 % de l'onglet, avec 104 pastilles et 104 petites croix. Regroupé : **325 px**, 12
pastilles, et l'onglet passe de 6 106 à 3 083 px.

Ce n'était pas une invention : le bandeau des VIREMENTS, juste en dessous, regroupe par
personne depuis toujours (`pendingByEmployee`). Celui des retards était le seul à ne pas le
faire, et il se lit maintenant comme son voisin.

Les deux sortes restent **comptées à part** — « en retard » et « modifiée après coup » sont
deux faits différents, et les additionner ne voudrait rien dire. Une personne qui a les deux
porte les deux chiffres.

**Le seuil est passé de 1 jour à 3** (`JOURS_AVANT_RETARD`). À 1 jour, « déclaré le
lendemain » comptait comme un retard — or c'est ce que l'équipe fait normalement : une
serveuse ferme à 23 h et déclare le lendemain matin en prenant son café. Le bandeau se
remplissait du comportement NORMAL, et un bandeau qui crie tout le temps, on arrête de le
lire. C'est là que la vraie journée oubliée passe.

Conséquence assumée : la pastille rouge de l'onglet Déclarations baisse, puisqu'elle compte
les retards.

**Ranger se fait en lot.** La croix d'une personne range toutes ses journées, et un bouton
range tout le bandeau — `POST /api/admin/entries/dismiss-flags`, un seul aller-retour. Les
identifiants ne vivent pas dans le HTML : quelqu'un peut porter vingt journées, et les écrire
dans un attribut gonflerait la page pour rien ; `flagsDe()` les retrouve au clic.

Comme la route une-par-une, elle **ne touche jamais `updated_at`** : ça redéclencherait la
détection « modifiée après coup » et la pastille ne se fermerait jamais.

Ranger **n'efface rien** — la journée et ses montants restent intacts. Seule la pastille
disparaît.

### Un montant à remettre ne se périme pas

Demandé ainsi : « ils doivent rester tant que je les règle pas manuel, c'est important ».

Le défaut : ces montants vivaient dans `entries`, donc **filtrés par la période affichée**
comme les ventes et les pourboires. Une serveuse qui te doit 75 $ depuis cinq semaines
disparaissait du bandeau rouge dès qu'on regardait la paye en cours — mesuré : 0,00 $ en
« 2 dernières semaines », 75,00 $ en « Tout ». Et le bandeau devenait vert alors qu'il
restait de l'argent à recevoir.

Pire : **le bouton « marquer viré » vit dans la rangée du tableau**, et la rangée n'existait
que si la journée tombait dans la période. Le montant devenait donc impossible à régler sans
penser à repasser en « Tout » — un bandeau qui réclame de l'argent sans mener nulle part,
exactement le défaut qu'on avait déjà réparé pour la pastille pointant vers une fiche
disparue.

Le serveur renvoie donc `remisDus` — les montants à remettre **pas encore réglés, sur tout
l'historique** — à côté de `entries`. Deux listes et pas une :

- `entries` reste **filtrée par la période** : les totaux (ventes, net, % moyen) doivent
  rester ceux de la période, sinon une vieille journée fausserait la paye qu'on est en train
  de comparer à un talon ;
- `remisDus` ignore la période. Le bandeau, les pastilles et le « En attente » d'une fiche se
  calculent sur elle, donc ils disent toujours la vérité.

**Le tableau va du PLUS RÉCENT au plus vieux**, comme le serveur renvoie déjà les journées
(`ORDER BY date DESC`) et comme la page d'un employé les montre. Ce qu'on vient y chercher,
c'est hier ou aujourd'hui, pas le premier lundi de la période.

Cet ordre s'est inversé quelques heures en ajoutant les rangées hors période — il fallait
bien les ranger quelque part, et l'ordre croissant est tombé sous les doigts. Rien ne le
gardait, d'où le silence. Signalé tout de suite : « pourquoi la date la plus récente est en
bas, c'est pas super pratique ». Un test le verrouille maintenant, et vérifie du même coup
que la rangée hors période, la plus vieille, se range en dernier — **un seul ordre pour tout
le tableau**, marquée ou non.

Le graphique en barres n'est pas touché : il reçoit `e.entries` et les remet lui-même en
ordre chronologique.

Dans le détail d'une personne, `lignesDuTableau()` ajoute les journées dues venues d'avant,
**marquées « hors période — pas réglé »** et en retrait. Elles portent leur bouton, donc on
peut régler sans changer de période ; et comme elles sont marquées, on ne les croit pas dans
les totaux — elles n'y sont pas.

Ce qui n'a PAS changé, et c'est délibéré : les deux exports CSV restent sur la période
choisie, comme leur sous-ligne le dit. « Résumé pour paye » doit couvrir la paye, pas
l'historique.

Couvert par `test/ui-smoke.test.mjs` : en « 2 dernières semaines », un 75 $ vieux de 40 jours
reste dans le bandeau, sa pastille ouvre une fiche qui porte la rangée ET son bouton, les
totaux de la période ne bougent pas, et le montant ne disparaît qu'une fois réglé — y compris
après un rechargement.

### Corriger un nom ou un numéro

Chaque fiche porte un bouton **Modifier** qui ouvre deux champs : le nom et le numéro
d'employé. Ça n'existait nulle part — le numéro se saisissait à la création et plus jamais,
le nom pas du tout, et la cuisine n'avait même pas de champ numéro.

Ce que ça évite vaut plus que le champ lui-même : pour corriger une faute de frappe, il
fallait **retirer la personne et la recréer**, ce qui lui donnait un nouveau `access_code` et
cassait le lien qu'elle avait déjà reçu. `test/ui-smoke.test.mjs` vérifie donc surtout que le
code ne bouge pas.

Un nom vidé est refusé à l'écran : le serveur garderait l'ancien, mais laisser croire que
c'est passé est pire que de le dire. Le numéro est borné à 20 caractères (`numeroValide()`),
parce que c'est un matricule de paie et qu'un copier-coller malheureux ferait déborder la
fiche et la grille.

L'état des fiches ouvertes vit dans `fichesEnEdition` au niveau du module : `render()`
reconstruit toute la page, et un attribut posé sur un nœud ne survivrait pas au premier
rafraîchissement — la saisie en cours serait perdue. La fiche ne se referme qu'après un
enregistrement réussi, sinon une coupure réseau ferait croire que la correction est passée.

### La page d'un cuisinier

`employee.html` connaît maintenant le secteur : un cuisinier n'y voit ni ventes, ni
pourboires, ni bouton « Ajouter » — seulement son horaire, ses disponibilités et sa
messagerie. Les codes d'accès existaient déjà pour tout le monde ; c'est le tableau de bord
qui ne montrait pas le lien des cuisiniers, et la page qui leur présentait un formulaire de
pourboires n'ayant aucun sens pour eux.

## Jours fériés et grosses journées

`public/shared/feries.js` calcule les journées marquées d'une année — rien n'est en base, et
il n'y a pas de table à remplir chaque année. Pâques passe par l'algorithme de
Meeus/Jones/Butcher ; le reste s'en déduit ou se décrit en une phrase (« 2e dimanche de
mai »). Tout le calcul de dates passe par UTC à midi, sinon un fuseau horaire décale un férié
d'un jour.

**Toutes les journées marquées portent LA MÊME couleur, le rouge.** Il y a eu une version à
deux teintes — or pour les fériés, corail pour les grosses journées — et elle demandait au
gérant de décoder une couleur avant de comprendre sa semaine. Une grille se lit d'un coup
d'œil : une seule couleur dit « cette journée-là n'est pas ordinaire », et le **nom** écrit en
dessous dit laquelle. C'est le nom qui porte le détail, pas la teinte. Ne pas réintroduire de
deuxième couleur ici.

Chaque journée garde quand même deux champs, parce que ce sont deux faits différents qui ne
se déduisent pas l'un de l'autre :

| champ       | ce qu'il dit                                               |
| ----------- | ---------------------------------------------------------- |
| `type`      | `ferie` = la paie n'est pas la même ; `occasion` = la loi n'a rien à dire |
| `affluence` | la salle va se remplir, donc il faut plus de monde au plancher |

La fête des Mères et la Saint-Valentin remplissent la salle sans être des fériés. Dans
l'autre sens, par contre, ça se recouvre presque partout : **« les jours fériés augmentent
l'achalandage »** — le monde est en congé et sort manger. C'est le propriétaire qui le dit, et
c'est lui qui tient la salle.

Toutes les journées marquées sont donc des journées d'affluence, **sauf le 25 décembre**, où
le restaurant est fermé : une salle fermée ne se remplit pas. `affluence` n'a presque plus
qu'une valeur, et c'est tant mieux — le champ reste parce que le jour où une journée s'avère
tranquille, c'est un mot à changer, et parce que `ferme` et `affluence` ne se déduisent pas
l'un de l'autre.

Les huit fériés étaient marqués tranquilles au départ, et ça donnait le conseil **inverse** du
bon à qui montait son horaire. Verrouillé par `test/feries.test.js` dans les deux sens : les
huit remplissent la salle, et la seule qui ne la remplit pas est celle où elle est fermée.

Seul `type` se voit encore, et seulement en mots : l'infobulle d'un férié ajoute « · férié »
(`Feries.estFerie()`), là où ça ne coûte pas un pixel dans une colonne déjà étroite.

Vendredi saint ET lundi de Pâques sont affichés : la loi laisse l'employeur choisir, en
cacher un ferait manquer le bon. Le dimanche entre les deux n'est pas un férié du tout, mais
c'est lui qui remplit la salle.

À l'écran, le nom s'écrit dans l'en-tête du jour et la teinte descend sur toute la colonne —
un en-tête coloré seul se perd au bas d'une grille de quatorze personnes. Le nom peut passer
sur deux lignes mais jamais élargir la colonne (`overflow-wrap: anywhere`).

Sur la feuille imprimée, la teinte l'emporte sur celle de la fin de semaine : la fête des
Mères tombe toujours un dimanche, et elle disparaîtrait dans le gris du week-end. Le nom
complet s'écrit s'il rentre dans la colonne, mesuré par `surface.mesurer` ; sinon c'est le
nom court (`libelleCourt`). On ne tronque jamais : « Journée des patri… » ne dit plus rien à
personne. L'en-tête de la feuille fait 42 points au lieu de 34 pour porter cette ligne ; ces
8 points se prennent une fois sur la page, pas une fois par rangée.

Ajouter une journée, c'est une ligne dans `feriesDeLAnnee` plus son libellé (long et court)
dans les deux dictionnaires.

## L'alerte de commande avant un férié

Le problème, dans les mots du gérant : « pendant nos fériés, les horaires de livraison de nos
fournisseurs peuvent changer… si on manque de bananes, nous sommes dans la schnoutte! »

L'app **ne sait pas** si Dufour & Fils est fermé le lundi — personne ne le lui a dit. Elle ne
répond donc pas à la question. Ce qu'elle fait, c'est s'assurer que la question se POSE à
temps : l'oubli visé n'est pas « je ne savais pas », c'est « j'ai pas pensé à vérifier ».

### Le moment, et pourquoi il n'est pas négociable

`Feries.alertes(aujourdhui)` rend une alerte **par semaine** qui contient une ou plusieurs
journées marquées. Elle sort le **samedi, neuf jours avant le lundi de cette semaine-là**.

Ce n'est pas un délai choisi au hasard, c'est le cycle du restaurant : **la commande se passe
une fois par semaine, la semaine d'avant**. Le samedi, c'est la veille du dimanche où
l'horaire de la semaine de commande se monte — l'alerte est donc déjà à l'écran quand le
gérant s'assoit pour bâtir cette semaine, et il lui reste un lundi-au-samedi complet pour
commander. Une alerte qui sortirait « X jours avant le férié » tomberait tantôt avant, tantôt
après la commande, selon le jour où tombe la fête.

Elle s'arrête à la dernière journée marquée de la semaine, pas à la fin de la semaine : une
fois le férié passé, « commande d'avance » ne veut plus rien dire.

Une semaine = une commande = une alerte, même si elle porte trois journées. Le regroupement
tombe donc juste tout seul : le Vendredi saint et le dimanche de Pâques partagent une alerte,
le lundi de Pâques a la sienne une semaine plus tard, parce qu'il relève d'une autre commande.

### Ce qu'il ne faut pas défaire

- Elle **réapparaît à chaque ouverture de l'app** tant que le férié n'est pas passé. Pas de
  « ne plus afficher », pas de cases à cocher qui la font taire. Une alerte qu'on peut
  éteindre pour de bon, c'est une alerte qu'on éteint le samedi et qu'on oublie le jeudi.
- **Aucun son.** Jamais. C'est une demande explicite du propriétaire.
- Un seul gros bouton FERMER, pleine largeur — on le cherche sur un téléphone, d'une main, à
  cinq heures du matin.

### Ce qu'elle dit

Trois messages, composés à partir des faits de la journée (`type`, `affluence`, `ferme`) :
fournisseurs peut-être fermés → commande d'avance ; salle pleine → prévois le stock ;
restaurant fermé (le 25 décembre, seule journée de fermeture) → la commande doit couvrir
jusqu'à la réouverture. Un férié en donne **deux à la fois**, puisqu'il remplit aussi la
salle — et les deux phrases ne se répètent pas : l'une parle de la commande, l'autre du
monde.

### Deux modes : la commande, et le monde au plancher

Toutes les portes voient **toutes** les journées marquées — « je veux des notifications pour
toutes les fêtes dans les deux horaires ». Ce qui change d'une porte à l'autre, c'est ce qu'on
en DIT, et c'est `type` / `affluence` — gardés séparés depuis le début — qui composent la
phrase.

| mode | portes | ce qu'il dit |
| --- | --- | --- |
| `commande` | `/admin` et le gérant de cuisine | fournisseurs fermés, stock à prévoir, et la liste de rappels |
| `avis` | le lien de la SALLE et le lien de LECTURE de la cuisine | la paie d'un férié, le monde au plancher |

Demandé d'abord ainsi : « pour le lien gérant de la salle, on devrait mettre une annonce qui
annonce le férié pour prévoir du personnel ». La première version ne retenait côté horaire que
les journées d'`affluence` — **cinq par année**. C'était une erreur, corrigée tout de suite :
elle taisait exactement celles qui coûtent cher à ignorer, les fériés qui changent la paie et
le 25 décembre où le restaurant est fermé. (Les fériés sont depuis marqués comme des journées
d'affluence, mais ça ne rend pas le filtre moins faux : il reposait sur un champ qui pouvait
se tromper, et c'est la fête qu'on ne voit pas qui coûte cher.) `Feries.alertes()`
a donc reperdu son second argument, et `test/feries.test.js` vérifie qu'il ne revient pas —
un filtre silencieux rendrait des fêtes invisibles sans que rien ne le dise.

Le mode avis **n'a pas la liste de rappels** : elle parle de fournisseurs, et ces deux
portes-là ne commandent pas. Le lien de la salle est en plus partagé à toute l'équipe — son
texte est donc écrit pour qui le lit, « ça prend assez de monde au plancher », et ne donne
d'ordre à personne.

Côté `commande`, une journée d'affluence donne **une seule phrase** pour le stock et le
monde. Il y en a eu deux un moment, et elles commençaient toutes les deux par « La salle va
être pleine » : ça se lisait comme un bégaiement.

Le mode se choisit sur **`voitMontants`**, pas sur le secteur : c'est exactement la règle que
le serveur applique à la route des rappels (`porteGerant`). Avec le secteur, le lien de
lecture des cuisiniers demandait les rappels, recevait son 403, et n'affichait alors **rien du
tout** — ni rappels, ni avis de férié. C'est pourtant ce lien-là qu'on envoie dans le groupe.

`horaire.html` ouvre la fenêtre **après le rendu**, pas au chargement du script : la porte
n'est connue qu'une fois interrogée, et avant ça on aurait ouvert la mauvaise une fois sur
deux.

## Une nouvelle version doit se signaler

**Le problème, vécu :** le propriétaire a passé une heure à regarder une vieille page. Il
envoyait des captures d'un écran que j'avais déjà changé deux fois, et on a cherché le bogue
dans le code alors qu'il n'y en avait pas — son bouton s'appelait encore « Paye » alors qu'il
s'appelait « 2 semaines de paye » depuis deux déploiements.

Trois choses se combinent pour produire ça, et aucune n'est un bogue :

1. l'app est **ajoutée à l'écran d'accueil** (`apple-mobile-web-app-title`). iOS garde alors
   la page vivante dans sa vue web : rouvrir l'icône ne redemande rien au serveur ;
2. il n'y a donc **pas de barre de navigateur**, donc aucun bouton « recharger » ;
3. **« tirer pour actualiser » ne recharge que les DONNÉES**, pas la page — c'est une décision
   assumée (voir `tirer-pour-actualiser.js`), mais elle veut dire que le JavaScript, lui, ne
   change jamais.

Les en-têtes `no-cache` du serveur **n'y peuvent rien** : le navigateur ne redemande pas la
page, donc il ne lit pas ses en-têtes. C'est le piège à comprendre avant de toucher à ça.

Le serveur calcule donc au démarrage une empreinte de ses fichiers servis (`VERSION_APP`,
sha1 des quatre pages plus tout `public/shared/`) et l'expose sur `GET /api/version`, sans
jeton — ce n'est qu'une empreinte de fichiers publics, et l'écran de connexion doit pouvoir
se mettre à jour lui aussi. Au démarrage et pas à la demande : `public/` ne bouge pas pendant
qu'un serveur tourne.

Chaque page retient l'empreinte au premier chargement et la redemande à chaque actualisation.
Quand elle change, une bande apparaît en bas.

**Une bande, pas un rechargement automatique.** Le gérant peut être en train de taper un
montant ou de monter un horaire ; recharger sous ses doigts lui ferait perdre sa saisie, et
c'est exactement la perte qu'on passe le reste de ce dépôt à éviter. Il tape quand il est
prêt. Le bouton fait 44 px, comme tout ce qu'on cherche d'une main.

Pas de réponse du serveur — hors ligne, ou serveur qui redémarre — ne veut PAS dire nouvelle
version : on ne montre rien plutôt que d'inventer.

Le test fait mentir `/api/version` plutôt que de redémarrer le vrai serveur au milieu du
fichier, ce qui casserait tous les tests suivants. Ce qu'on vérifie est la réaction de la
page : rien tant que l'empreinte ne bouge pas, la bande dès qu'elle change, et surtout
qu'elle soit VUE et TAPABLE — une bande hors écran ne sortirait personne de sa vieille page.

## Le tableau de bord, en trois onglets

`/admin` était une seule page. Avec une équipe de 12 en salle et 6 en cuisine, elle faisait
**onze écrans de téléphone** : la grille d'horaire de la cuisine commençait à 8 241 px du
haut, soit près de dix écrans de défilement pour l'atteindre — à refaire chaque fois qu'on
monte une semaine.

Trois onglets, collés en haut : **Déclarations**, **Horaire salle**, **Horaire cuisine**.
Mesuré sur la même équipe : 1,6 écran pour l'horaire de salle, 1,4 pour celui de la cuisine.

**Des onglets et non des raccourcis vers des ancres.** Un raccourci laisserait la page
longue, et une fois au fond d'une grille il faudrait remonter tout en haut pour changer de
section. La barre est `position: sticky` pour la même raison : c'est elle qui règle le
problème, pas les icônes.

Deux choix qui ne sont pas cosmétiques :

- la **pastille rouge** sur Déclarations compte les journées en retard et les virements dus.
  Les bandeaux d'alerte vivent maintenant dans un onglet qu'on n'ouvre plus tous les jours ;
  sans la pastille, une semaine passée dans l'horaire de la cuisine les ferait manquer.
- l'**onglet actif** est gardé dans `localStorage` (`coco-onglet-admin`). Un gérant qui monte
  son horaire rafraîchit vingt fois ; le renvoyer aux déclarations à chaque fois lui coûterait
  le trajet à refaire. En revanche, CHANGER d'onglet remet le défilement à zéro — `render()`
  restaure la position, ce qui est juste pour un rafraîchissement et faux pour une section
  neuve.

**Le piège à ne pas rouvrir** : les écouteurs des déclarations (période, export, sauvegarde,
ajout de restaurant, messagerie) sont sous un `if (onglet === "declarations")`. Sans ce garde,
ouvrir un horaire lèverait sur le premier `getElementById` venu et laisserait la page à moitié
branchée — les grilles s'afficheraient sans répondre au doigt. Couvert par
`test/ui-smoke.test.mjs`, qui revient aux déclarations et vérifie qu'un bouton de période
répond encore.

**Le découpage suit le SENS, pas l'ancienne disposition.** Le premier essai avait déplacé
les deux grilles et laissé tout le reste où il était — l'équipe de cuisine, ses liens, ses
taux, ses plafonds et les charges de l'employeur restaient donc dans l'onglet des
déclarations. La cuisine ne déclare rien : tout ce qui la concerne vit avec son horaire. La
salle, elle, reste dans Déclarations, parce que ses cartes SONT les déclarations. Vérifié dans
`test/ui-smoke.test.mjs`, dans les deux sens : présent dans l'onglet cuisine, absent des
déclarations.

**« Employés cuisine » passe AVANT la grille**, et c'est le propriétaire qui l'a demandé :
« monte ça en haut, en bas c'est pas super ». La section vivait sous une grille de quatorze
rangées — mesuré sur son équipe, elle commençait au-delà de l'écran et il fallait traverser
tout l'horaire pour atteindre un lien, un taux, un plafond ou le mot de passe du lien gérant.
Repliée, elle ne coûte qu'une ligne : la grille commence à 835 px sur un téléphone, 684 px sur
un iPad, et l'équipe est visible sans défiler des deux côtés.

C'est le même raisonnement que le repli des fiches d'employé : ce qu'on vient chercher dans
cet onglet, ce n'est pas toujours un quart. Le prix assumé est que les charges de l'employeur
se règlent maintenant au-dessus de la masse salariale qu'elles nourrissent plutôt qu'en
dessous — les deux restent voisines, et la barre de coût est en tête de la grille.

Le repli des fiches d'employé, livré depuis, a ramené cet onglet de 10,6 à 5,2 écrans : voir
« Les fiches d'employé sont repliées » plus haut.

## Accès et authentification

Cinq portes d'entrée, sans compte utilisateur :

- **Employé** : `/e/<access_code>` — code de 6 caractères, aucun mot de passe. Le code sert
  de jeton pour tous les appels `/api/employee/<code>/…`.

  Le code se lit par `CodeAcces.depuisChemin()` et **jamais** par un `split("/").pop()`. Ça
  vient d'un vrai incident : des employées recevaient « Code invalide » avec un code
  parfaitement bon, parce que le lien arrivait avec une barre oblique au bout et que le
  dernier morceau du chemin était vide. Une espace, un `%20` ou un point collé à la fin
  faisaient pareil. On rogne donc les extrémités — mais **jamais le milieu** : réparer
  « AB-C234 » en « ABC234 » ouvrirait la page de quelqu'un d'autre.
- **Gérant** : `/admin`, protégé par `ADMIN_PASSWORD`. Le jeton est le mot de passe lui-même,
  gardé dans `sessionStorage` sous `adminToken` et envoyé en en-tête `X-Admin-Token`.
- **Horaire salle** : `/horaire/<schedule_code>` ou `/horaire` avec `SCHEDULE_PASSWORD` —
  donne l'horaire sans jamais exposer les montants.
- **Horaire cuisine, gérant** : `/horaire/<schedule_code_cuisine>` — modifie l'horaire de la
  cuisine, montre les salaires, et reçoit les **codes d'accès personnels de la cuisine** pour
  que le gérant distribue les liens à son équipe. Ce lien ne se partage pas à l'équipe.
  **C'est la seule porte qui peut porter un mot de passe** — voir plus bas.
- **Horaire cuisine, cuisiniers** : `/horaire/<schedule_code_cuisine_lecture>` — le même
  horaire en lecture seule, sans un montant. C'est ce lien qu'on envoie dans le groupe.

`rate-limit.js` ne compte que les échecs : rafraîchir une page avec un code valide n'est
jamais pénalisé, enchaîner des codes faux l'est. C'est ce qui rend un code de 6 caractères
acceptable ; ne pas affaiblir ce principe.

**Un message d'erreur ne doit jamais mentir sur sa cause.** Les pages à code affichaient
« Code invalide » pour TOUTE erreur — y compris un 429 du plafond de tentatives. Une employée
au code parfaitement valide lisait donc « Vérifie le lien reçu », recommençait, et faisait
chercher pendant une heure un problème de code qui n'existait pas. `api()` transporte
maintenant le statut HTTP sur l'erreur (`erreur.statut`), et `renderErreurAcces()` distingue
trois cas : **429** → « Trop de tentatives » avec le délai, **404** → « Code invalide » avec
le code lu, **le reste** → « Connexion impossible ». Verrouillé par le dernier test de
`test/ui-smoke.test.mjs` — qui doit rester le dernier du fichier, puisqu'il bloque
volontairement 127.0.0.1 pour quinze minutes.

**Le piège du WiFi partagé.** Le compte se fait par adresse Internet, et toute l'équipe d'un
restaurant partage la même. Dix codes faux en quinze minutes bloquaient donc tout le monde,
codes valides compris. Deux mécaniques corrigent ça sans rien céder :

- **Seuls les codes DISTINCTS comptent.** Une employée dont Messenger a coupé le lien en deux
  réessaie huit fois le même mauvais code : un échec, pas huit. Une force brute change de
  code à chaque coup, donc elle atteint le plafond aussi vite qu'avant.
- **Un code déjà utilisé avec succès depuis cette adresse passe toujours** (`noteSuccess` /
  `estConnu`), même pendant un blocage. Ça ne donne rien à un attaquant : pour qu'un code soit
  « connu » de son adresse, il faut qu'il l'ait déjà utilisé — donc qu'il l'ait déjà.

Les deux portes par code (`/api/employee/:code`, `/api/schedule/by-code/:code`) vérifient donc
le code AVANT de regarder le compteur, puis appellent `noteSuccess` ou `noteFailure`. Les deux
portes par mot de passe gardent le `guard()` en middleware : il n'y a rien à vérifier avant
d'essayer un mot de passe.

**Ce qu'il ne faut surtout pas faire** : laisser passer un code valide pendant un blocage sans
la mémoire des codes connus. Répondre 200 pour un bon code et 429 pour un mauvais, c'est offrir
un « oui / non » à volonté, et le plafond ne sert plus à rien. Pendant un blocage, un code
inconnu reçoit toujours la même réponse, quel qu'il soit — vérifié dans
`test/verrou-codes.test.mjs`.

La limite assumée : quelqu'un qui ouvre son lien pour la **première** fois pendant que son WiFi
est bloqué doit attendre la fin du blocage.

### Le plafond protège aussi les portes par mot de passe, pas seulement `/login`

Le piège, et il était réel : `/api/admin/login` et `/api/schedule/login` étaient plafonnés,
mais ils renvoient le mot de passe **lui-même** comme jeton (`token: ADMIN_PASSWORD`). Rien
n'oblige donc un attaquant à passer par `/login` — il envoie directement l'en-tête
`X-Admin-Token: <essai>` sur n'importe quelle route de données, et là `requireAdmin` /
`requireScheduleAccess` comparaient sans **aucun** plafond. Le plafond de `/login` gardait une
porte que personne n'a besoin d'ouvrir. Le mot de passe horaire fait quatre chiffres : sans
plafond sur l'en-tête, on les essaie tous en quelques minutes.

Les deux middleware passent maintenant par `portePlafonnee()`, qui réutilise **exactement** la
mécanique des portes par code — guichets distincts (`admin-token`, `schedule-token`), seuls les
essais DISTINCTS comptent, un jeton déjà accepté depuis cette adresse (`estConnu`) traverse un
blocage, et un en-tête vide n'est pas une tentative (401, jamais compté). La comparaison passe
par `memeSecret()` : SHA-256 des deux chaînes puis `timingSafeEqual`, pour ne révéler ni la
longueur ni le nombre de caractères justes — le même soin que `mdp.js` prend déjà pour le lien
cuisine, là où `!==` ne le prenait pas. Couvert par `test/verrou-codes.test.mjs` : premier
mauvais jeton en 401, dix jetons distincts bloquent, le gérant déjà connu entre encore.

**Ça ne remplace pas un vrai mot de passe long.** Le plafond rend la force brute lente ; un
mot de passe admin à sept chiffres ou un mot de passe horaire à quatre reste faible. Le jeton
vit en clair dans `sessionStorage` et `/login` le renvoie tel quel — c'est le design sans
comptes, assumé. Le plafond est le filet, pas la serrure.

### Le verrou du lien gérant de cuisine

Deux commandes sur la fiche du restaurant, dans l'onglet Horaire cuisine : **Changer le lien**
et un champ de **mot de passe**. Demandées ensemble — « j'ai besoin que tu changes le lien
gérant cuisine et ajoute un mot de passe ».

Pourquoi cette porte-là et elle seule : c'est celle qui montre les salaires, la masse
salariale ET les codes d'accès personnels de toute la cuisine — chacun étant la clé de la page
de quelqu'un. Les deux autres liens d'horaire se partagent à des équipes entières et ne
montrent pas un sou ; un mot de passe que quinze personnes connaissent n'en est pas un.

**Changer le lien** tire un code neuf et l'ancien meurt à l'instant. C'est le but : un gérant
qui s'en va, un téléphone perdu, un lien collé dans la mauvaise conversation. Le lien EST la
clé, il n'y a rien d'autre à révoquer. Les deux autres codes ne bougent pas — les refaire
obligerait à redistribuer un lien à quinze personnes pour régler un problème qu'elles n'ont
pas.

**Le mot de passe** vit dans `restaurants.mdp_cuisine`, et ce n'est pas le mot de passe : c'est
`sel:empreinte` calculé par scrypt (`mdp.js`, via `node:crypto` — aucune dépendance neuve).
Personne ne peut le relire, pas même en ouvrant la base, et c'est ce qui compte parce que la
sauvegarde téléchargeable emporte la base avec elle. Un champ vide RETIRE le verrou : ça doit
se défaire aussi facilement que ça se fait, sinon on hésite à s'en servir.

L'empreinte **ne sort pas du serveur**. Elle partait toute seule vers `/admin`, parce que
l'aperçu fait `SELECT *` — exactement le piège des taux horaires sur la page employé : toute
colonne ajoutée à la table se met à voyager sans que personne l'ait décidé. Seul
`mdp_cuisine_pose`, un oui/non, voyage.

**Les deux gardes sont déclarées ensemble, avant la première route `by-code`** — le plafond de
tentatives d'abord, le mot de passe ensuite. Les ranger plus bas les ferait sauter par les
routes déclarées au-dessus : c'est exactement ce qui arrivait au plafond, que `/rappels`
contournait sans que ça se voie. Un test parcourt les cinq chemins de la porte, `/rappels` et
le PDF compris.

Trois réponses à distinguer, et c'est ce qui permet à la page de dire la vérité plutôt que
« erreur » :

| situation | réponse | compte comme un échec ? |
| --- | --- | --- |
| rien envoyé (première visite) | 401 `mdpRequis` | **non** — sinon ouvrir sa page dix fois bloquerait le gérant sans qu'il ait tapé un seul mauvais mot de passe |
| mauvais mot de passe | 401 `mdpRequis` | oui — 1212 fait quatre chiffres, sans plafond on les essaie tous en quelques secondes |
| trop de tentatives | 429 avec le délai | — |

Un mot de passe **déjà accepté depuis cette adresse passe toujours**, même pendant un blocage
(`noteSuccess` / `estConnu`, la mécanique des codes employés). Même raison : toute l'équipe est
sur un seul WiFi, donc une seule adresse — sans ça, quelqu'un qui malmène ce lien enfermerait
dehors le gérant dont le mot de passe est bon.

Côté page, **tous** les appels de cette porte passent par `fetchPorte()` / `porteJSON()` dans
`horaire.html`. Il y avait sept endroits qui appelaient `/api/schedule/by-code/…` à la main ;
un seul oublié affichait « erreur » là où il fallait demander le mot de passe. Le mot de passe
vit dans `sessionStorage` sous une clé qui porte le CODE du lien — il s'efface en fermant
l'onglet, et deux liens ouverts sur le même appareil ne se le prêtent pas. Un mot de passe
refusé n'est **pas** gardé : il repartirait tout seul au chargement suivant et ferait bloquer
la personne sans qu'elle le retape jamais.

Le PDF de la semaine se récupère en blob justement pour pouvoir porter un en-tête — un simple
`<a href>` ne pourrait pas, et la feuille reviendrait en 401.

**Le coût mesuré, et pourquoi il y a un cache.** scrypt prend 81 ms par calcul, et c'est le
but. Mais la page d'horaire fait cinq appels rien qu'à l'ouverture, et le serveur n'a qu'un
fil : recalculer à chaque requête le gelait presque une demi-seconde. Le calcul est donc
asynchrone, et un mot de passe déjà vérifié est retenu dix minutes. La clé du cache est la
paire (empreinte, essai) : une mauvaise réponse n'y est jamais, donc celui qui cherche à
deviner repaie les 81 ms à chaque coup. Le cache aide les vraies personnes et personne d'autre.

**Une valeur abîmée en base FERME la porte.** `estPose()` tient toute valeur non vide pour un
mot de passe, même illisible. La première version demandait un « : » dans la chaîne — donc
n'importe quel caractère de travers rendait la porte libre d'accès. Une serrure se trompe vers
le fermé.

Couvert par `test/mdp.test.js` (le calcul) et par le dernier bloc de
`test/portes-horaire.test.mjs` (les portes sur le vrai serveur), dont le sous-test de force
brute doit rester **en dernier** : il bloque volontairement 127.0.0.1 pour quinze minutes.

Pour piloter `/admin` dans un test sans passer par l'écran de connexion :

```js
sessionStorage.setItem("adminToken", "changeme"); // puis recharger la page
```

## Conventions du code

**Les commentaires expliquent le pourquoi, pas le quoi.** C'est la convention la plus
visible du dépôt : presque chaque fichier s'ouvre sur le problème concret qui l'a fait
naître, et les passages délicats disent quelle erreur ils évitent. Un commentaire qui
paraphrase la ligne suivante n'a pas sa place ; un commentaire qui explique pourquoi le
calcul du retard passe par `created_at` plutôt que `updated_at`, oui.

**Tout est en français** : commentaires, messages de commit, noms des tests. Le code lui-même
mélange français et anglais selon l'usage établi dans chaque fichier — suivre ce qui est déjà
là plutôt qu'uniformiser.

**Toute chaîne visible passe par `t()`**, avec son entrée dans les deux dictionnaires. Une
chaîne écrite en dur dans le HTML est un bogue de traduction en attente.

**Les couleurs suivent la palette existante** : fond `#10151D`, cartes `#161C26`, texte
`#F1EFEA`, gris `#8993A4`, vert `#6FBF93`, or `#D4A857`, rouge `#E2685A`. Titres en Fraunces,
texte en IBM Plex Sans.

**Pas de dépendance nouvelle sans raison forte.** Le projet tient sur express, better-sqlite3,
nanoid, pdfkit et adm-zip. Les tests n'utilisent que `node:test`, intégré à Node.

## Tests

`npm test` lance `node --test`, qui ramasse tout ce qui est sous `test/`.

- `test/tip-math.test.js` — le calcul des pourboires, sans navigateur.
- `test/noms.test.js` — découpage prénom / nom de famille.
- `test/cout-main-oeuvre.test.js` — la masse salariale, dont l'exemple chiffré du gérant.
- `test/horaire-mise-en-page.test.js` — la mise en page, vérifiée par une fausse surface qui
  note les ordres de dessin au lieu de les exécuter : c'est ainsi qu'on sait que rien ne sort
  de la feuille et que personne ne disparaît de la liste.
- `test/pdf-horaire.test.js` — le PDF réellement produit, relu dans son flux.
- `test/schedule-ui.test.js` — ce que la grille calcule sans toucher au DOM (liste d'heures,
  postes, échappement) ; le fichier est chargé avec un faux `window`.
- `test/feries.test.js` — les dates des fériés (dont Pâques sur plusieurs années) et le
  moment où l'alerte de commande sort.
- `test/periode-paye.test.js` — les payes aux deux semaines : le lundi d'une semaine (dont le
  piège du dimanche), les deux bornes, les périodes d'avant l'ancre, une ancre ramenée à son
  lundi, le changement d'heure, et surtout qu'une année de périodes s'enchaîne sans trou.
- `test/disponibilites.test.js` — le défaut, la détection d'accroc, et la différence entre
  « a dit oui à tout » et « n'a jamais répondu ».
- `test/demandes-conge.test.mjs` — le trajet complet d'une demande de congé sur le vrai
  serveur : en attente elle ne marque rien dans la grille, un `cnesst` demandé depuis un
  téléphone retombe sur `conge`, une seconde réponse est refusée, une collègue ne retire pas
  la demande d'une autre, et le lien de lecture des cuisiniers n'en reçoit aucune.
- `test/portes-horaire.test.mjs` — les cinq portes sur le vrai serveur HTTP. C'est ici qu'on
  vérifie qu'aucun salaire ne sort vers une porte qui n'y a pas droit.
- `test/code-acces.test.js` — chaque façon dont un lien s'abîme en chemin, et la limite
  volontaire : un lien abîmé au milieu est refusé, pas deviné.
- `test/secteurs.test.js` — le secteur d'un quart se lit sur son poste, « les deux » est des
  deux équipes, et un poste inconnu penche toujours vers la salle.
- `test/rate-limit.test.js` — la mécanique du plafond, chaque test sur son propre guichet.
- `test/mdp.test.js` — le mot de passe du lien gérant : il ne se relit pas, une valeur
  abîmée ferme la porte, et le cache ne fait jamais passer un mauvais essai.
- `test/notifications.test.js` — les courriels, sans réseau : le jeton signé (propre à une
  demande, infalsifiable), le contenu des deux courriels (objet, liens signés, texte échappé),
  et surtout que RIEN ne part tant que ce n'est pas configuré et qu'un envoi raté ne lève jamais.
- `test/conge-courriel.test.mjs` — répondre à un congé par le lien du courriel, sur le vrai
  serveur : un jeton falsifié ou d'une autre demande est refusé, on ne répond qu'une fois,
  et accepter place bien le congé dans la grille.
- `test/verrou-codes.test.mjs` — la promesse vécue par une employée : mon lien marche-t-il ?
  C'est ici qu'on vérifie qu'un WiFi bloqué ne ferme pas la porte à quelqu'un dont le code
  est bon, et qu'il la ferme quand même à qui essaie de deviner. Et que les portes par mot de
  passe (l'en-tête `X-Admin-Token`, pas seulement `/login`) se plafonnent de la même façon.
- `test/effacer-semaine.test.mjs` — l'effacement en lot et ses bornes.
- `test/sauvegarde.test.mjs` — la date de la dernière sauvegarde : absente au départ, écrite
  seulement quand l'archive a vraiment été produite, et qui survit à un redémarrage.
- `test/effacer-journee.test.mjs` — ce que le gérant peut faire à une journée déclarée :
  l'effacer (la bonne et elle seule, un second effacement qui répond 404, la porte fermée
  sans mot de passe, le restaurant qui ne laisse plus d'orphelins), la CORRIGER (le net se
  refait, « envoyée » survit, le virement réglé reste réglé, et la journée du même jour d'une
  collègue ne bouge pas), et ranger ses pastilles en lot sans mélanger les deux sortes ni
  toucher à `updated_at`.
- `test/ui-smoke.test.mjs` — démarre le serveur sur une base jetable et pilote les pages dans
  un vrai navigateur (voir l'en-tête du fichier). Se saute tout seul, sans échouer, quand
  aucun Chrome/Chromium n'est installé.

  Son ménage de fin efface le profil Chrome avec `maxRetries`, et n'échoue pas s'il n'y
  arrive pas : Chrome écrit encore dans son dossier à l'instant où on le tue, et le `rmSync`
  levait alors `ENOTEMPTY`. Ça faisait rougir TOUT le fichier environ une fois sur six, sans
  aucun rapport avec ce qui est testé — le genre d'échec qui apprend à ne plus lire les
  rouges.

Une modification dans `admin.html` ou `employee.html` mérite d'être vérifiée dans un vrai
navigateur, pas seulement relue : c'est là que vit l'essentiel de la logique, et rien d'autre
ne la couvre.

## Notifications par courriel

Le problème, dans les mots du propriétaire : « c'est sûr que j'aimerais avoir un SMS mais ça
coûte cher, ou un e-mail ». Jusque-là, il fallait **ouvrir l'app** pour savoir qu'un employé
avait demandé un congé ou écrit un message. Le gérant pouvait passer une semaine dans l'onglet
cuisine et manquer les deux — d'autant que ni l'un ni l'autre ne porte de pastille sur les
onglets.

Deux événements seulement déclenchent un courriel, et c'est voulu : une **demande de congé**
et un **message d'employé**. Ce sont ceux qui attendent une action du gérant. On n'envoie pas
pour chaque petit fait (une déclaration, un changement de dispo) — un courriel qui part tout
le temps devient du bruit qu'on filtre, et c'est exactement ce qu'on reproche à un bandeau qui
crie sans cesse.

### « Off » par défaut, et pourquoi

Tout le reste du dépôt tient **sans aucun service externe ni clé API** — c'est une force, et
l'incident Railway d'octobre 2026 (variables d'environnement lues, clés fuitées) l'a rappelé.
`notifications.js` est donc la **seule** porte vers l'extérieur, isolée dans son fichier, et
elle ne s'allume que si **deux** variables sont posées : `RESEND_API_KEY` et `NOTIF_EMAIL`.
Sans elles, `Notifications.activee()` est faux, rien ne part, et l'app se comporte EXACTEMENT
comme avant — on ne casse pas une installation qui n'a pas configuré ça. C'est le même principe
que « toutes les variables ont une valeur de repli ».

**La clé ne vit que dans l'environnement (Railway), jamais en base ni dans la sauvegarde
téléchargeable.** Une clé de courriel qui fuite est peu grave (au pire du spam, on la change en
deux minutes), mais on ne la met pas là où la sauvegarde l'emporterait — comme on ne laisse
jamais sortir l'empreinte du mot de passe cuisine.

**Un envoi raté ne casse jamais rien.** La demande et le message sont déjà enregistrés quand on
appelle la notification ; l'envoi se fait **après la réponse** et **sans `await`**. Si le
courriel ne part pas (réseau, clé expirée, domaine pas vérifié), l'employé ne voit aucune
différence. Tout est en try/catch, et `envoyer()` ne lève jamais — il renvoie un objet qui dit
ce qui s'est passé.

On passe par **Resend** (API HTTPS simple, appelée avec le `fetch` intégré de Node : **aucune
dépendance neuve**). Pour écrire à une autre adresse que celle du compte, Resend demande un
domaine vérifié — d'où `NOTIF_FROM` sur `declara.tips`.

### Accepter / Refuser depuis le courriel

Demandé ainsi : « serais-tu possible d'avoir une option, quand on reçoit le courriel, accepter
ou refuser ? Quand on accepte, ça le place directement en congé dans l'horaire. » Oui — et
accepter place bien le congé dans la grille, parce qu'**accepter une demande ne fait que passer
son statut à `accepte`** : elle devient alors une absence ordinaire, marquée dans la grille.
Rien n'est recopié (voir « L'employé demande, le gérant répond »).

Le courriel de congé porte donc **deux boutons** qui mènent à `public/conge.html`, une page qui
agit **sans connexion**. Ce qui autorise l'action, c'est un **jeton signé** dans l'adresse :
une empreinte HMAC-SHA256 de l'identifiant de la demande, calculée avec un secret que seul le
serveur connaît (`notifSecret()` dans `server.js`). Un lien ne peut donc être ni fabriqué ni
deviné, et ne vaut que pour CETTE demande.

**Le secret vit dans `reglages`, pas dans une variable d'environnement** : ainsi il survit à un
redéploiement ET à un changement de clé Resend — sinon les liens déjà envoyés cesseraient de
marcher. Généré une fois, au premier besoin.

**La lecture n'agit pas.** La page ne fait qu'AFFICHER au chargement (un GET) ; la réponse part
d'un bouton (un POST). C'est délibéré : les clients courriel (Gmail, antivirus) **préchargent**
les liens pour les scanner — si le GET acceptait, chaque demande se ferait accepter toute seule
au moment où le courriel est ouvert. Le bouton « Refuser » du courriel ouvre directement la
zone de refus sur la page, mais ne refuse jamais sans un tap de confirmation.

**Une réponse ne se donne qu'une fois** (409 au second envoi), exactement comme la route admin :
un refus déjà envoyé ne devient pas une acceptation d'un lien rouvert. Le jeton couvre l'id
SEUL (pas l'action) : le même lien laisse voir, puis accepter OU refuser — c'est la page qui
demande laquelle.

`public/conge.html` est en **français seulement**, à dessein : elle n'est atteinte que depuis
le courriel de notification, lui aussi en français, et c'est le gérant qui la lit.

### Ce qui n'a PAS été fait, et pourquoi

- **Pas de SMS.** « Ça coûte cher » — et ça demande un numéro loué, une vérification auprès des
  opérateurs, et la gestion des échecs. Le courriel est quasi gratuit et arrive comme une
  notification sur le téléphone.
- **Pas de notification pour les conflits de disponibilité** (voir « Disponibilités » plus
  haut, qui garde sa note : avertir hors de l'app n'y a pas été ajouté). Le signal in-app
  (diagonale + alerte) reste le canal pour ça. On n'ouvre la porte externe que pour les deux
  événements qui attendent vraiment une action du gérant.

Couvert par `test/notifications.test.js` (le module, sans réseau) et
`test/conge-courriel.test.mjs` (répondre par le lien signé, sur le vrai serveur).

## Déploiement

Railway déploie automatiquement chaque commit poussé sur `main` — pas de fichier de
configuration dans le dépôt, tout est réglé côté Railway. La base vit sur un volume monté,
elle survit aux redéploiements.

`data.sqlite` et le dossier `photos/` sont ignorés par git ; ne jamais les committer.
