# Site de mariage — Agathe & Lucas · 22 & 23 mai 2027

> **En ligne :** https://golapomme.github.io/mariage-agathe-lucas/
>
> | | Lien |
> |---|---|
> | Formulaire (lien invités) | https://docs.google.com/forms/d/e/1FAIpQLSeMwUPZs_3w3ASEm2F7NYRsGuaWLL5ZWKnDQ_XUmB3mNw3AMw/viewform |
> | Modifier le formulaire | https://docs.google.com/forms/d/13U4rc7AHxGZVkDGcZtFbBOJtygYr15AT-bNmmqlztX8/edit |
> | Tableur des réponses + tableau de bord | https://docs.google.com/spreadsheets/d/1LHAwqEcM5tatPhNg6HB6D-p5kPgezwk7Y3RxAQOBlC0/edit |
> | Script Apps Script | https://script.google.com/home/projects/1JTYF8qgoGvolHRe2HHEOCZJjYSZ8p2FrMvDgc7spN1nYjtBEyoSSIU6w/edit |
>
> Tout appartient au compte Google axeldavidlebastard@gmail.com. Pour donner accès aux mariés : bouton **Partager** du tableur et du formulaire → rôle *Éditeur*.
>
> **Mettre à jour le site :** modifier `index.html` directement sur GitHub (icône crayon → *Commit changes*) ; la nouvelle version est en ligne en 1 à 2 minutes.

Guide complet : mise en place du formulaire, du tableur, personnalisation et mise en ligne.

**Contenu du dossier**

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet (HTML + CSS + JavaScript, aucune dépendance hormis Google Fonts) |
| `google-apps-script.gs` | Script qui crée automatiquement le Google Forms, le Google Sheets lié et le tableau de bord |
| `README.md` | Ce guide |
| `photos/` *(à créer)* | Vos photos |

---

## 1. Direction artistique

**« Le faire-part éditorial »** : un site qui se lit comme un faire-part de papeterie fine mis en page par un magazine.

- **Palette vert sauge** : ivoire `#F8F7F2` en fond, sauge foncé `#56694C` pour les accents et les boutons, sauge `#A7B496` et sauge clair `#DDE4D3` en touches, vert forêt `#2F3B2B` pour les sections sombres, champagne `#CDBF9E` pour les filets dorés.
- **Toile de Jouy verte** (motif repris du site d'origine), utilisée avec parcimonie : fond de l'enveloppe d'ouverture, panneau derrière la photo d'accueil, bandeau avant le pied de page. Aucun texte n'est posé dessus.
- **Chiffres romains I et II** : repères décoratifs des deux jours (samedi 22 = I, dimanche 23 = II) dans l'accueil, les onglets du programme, les lieux et le formulaire. Les dates restent toujours écrites en toutes lettres.
- **Typographies** : *Cormorant Garamond* (titres, très fins, grands corps), *DM Sans* (textes et petites capitales espacées), *Pinyon Script* (manuscrite, uniquement pour le « & », « Nous nous marions » et la signature).
- **Composition** : grands blancs, filets fins à la place des icônes, photo du couple dans une arche cernée d'un filet champagne, un seul brin végétal en pied de page.
- **Mouvement** : apparition des prénoms lettre par lettre, révélation de la photo en rideau, apparitions douces au défilement, disque vinyle qui tourne dans la section playlist. Tout est désactivé si le téléphone de l'invité demande moins d'animations.
- **Ouverture en enveloppe** (facultative) : un cachet de cire « A&L » à toucher. Elle ne s'affiche qu'une fois par visite, se passe en un clic, et ne s'affiche pas quand on arrive par un lien direct (ex. `…/#rsvp`). Pour la retirer : `envelopeIntro: false`.

---

## 2. Créer le formulaire et le tableur (méthode automatique, recommandée)

Le script crée en une fois le formulaire **avec ses conditions d'affichage**, le tableur lié et cinq onglets d'exploitation.

1. Connectez-vous au compte Google qui doit **posséder** les réponses (celui d'Agathe ou de Lucas).
2. Ouvrez <https://script.google.com> → **Nouveau projet**.
3. Effacez le contenu, collez tout `google-apps-script.gs`, enregistrez (Ctrl + S).
4. Vérifiez `DATE_LIMITE` (date limite de réponse) en haut du script.
5. Dans la liste des fonctions, choisissez **`creerMariage`** → **Exécuter**.
6. Autorisez l'accès. Si Google affiche « application non validée », cliquez sur *Paramètres avancés* puis *Accéder au projet* : c'est votre propre script.
7. Ouvrez le **Journal d'exécution** : vous y trouvez
   - le **lien du formulaire** (finit par `/viewform`) → à coller dans le site ;
   - le lien pour **modifier** le formulaire ;
   - le lien du **tableur**.

> Ne lancez `creerMariage` qu'une seule fois : chaque exécution crée un nouveau formulaire.

### Réglages à vérifier ensuite dans Google Forms (⚙ Paramètres)

- **Réponses → Collecter les adresses e-mail** : *Ne pas collecter* (l'e-mail est une question facultative du formulaire).
- **Limiter à une réponse** : **désactivé**. Sinon un compte Google devient obligatoire.
- **Autoriser la modification après envoi** : **désactivé** (les invités ne peuvent pas modifier leur réponse ; en cas de changement, ils écrivent aux mariés, qui corrigent avec le menu 💍 Mariage).
- Si vous utilisez un compte Google Workspace (professionnel ou scolaire), décochez **« Limiter aux utilisateurs de [organisation] »**. Utilisez de préférence un compte Gmail personnel.

---

## 3. Structure exacte du questionnaire (version 2)

Une réponse peut concerner **une personne, un couple ou plusieurs membres d'une même famille** : on indique le nombre de personnes concernées et, si on le souhaite, leurs prénoms. Le tableau de bord compte les présences et les couchages **en nombre de personnes**.

| Section | Question | Type | Obligatoire | Choix / remarque |
|---|---|---|---|---|
| **A. Vous** | Prénom | Réponse courte | ✔ | La personne qui répond |
| | Nom | Réponse courte | ✔ | |
| | Nombre de personnes concernées par cette réponse | Nombre (1 à 30) | ✔ | « Vous compris. Ex. : 2 pour un couple » |
| | Personnes concernées | Réponse courte | | Ex. : Famille Martin — 2 personnes (Claire et Paul) |
| | Adresse e-mail | Réponse courte (validation e-mail) | | |
| | Numéro de téléphone | Réponse courte | | |
| **B. Votre présence** | Samedi 22 mai — serez-vous des nôtres ? | Choix multiples | ✔ | Oui / Non / Je ne sais pas encore |
| | Dimanche 23 mai — serez-vous au brunch ? | Choix multiples | ✔ | idem |
| **C. Hébergement** | Souhaitez-vous dormir au domaine ? | Choix multiples **avec aiguillage** | ✔ | **Oui → « Votre couchage »** · **Je ne sais pas encore → « Votre couchage »** · **Non → section D** |
| **Votre couchage** *(affichée seulement si Oui ou Je ne sais pas encore)* | Combien de personnes de votre famille dormiront sur place ? | Nombre (1 à 55) | ✔ | « Une estimation suffit » · rappel draps et serviettes |
| **D. Régimes** | Régime alimentaire | Cases à cocher + « Autre » | ✔ | Aucun régime particulier, Végétarien, Végétalien, Sans porc, Sans gluten, Autre (texte libre) |
| | Allergies ou intolérances alimentaires | Paragraphe | | Préciser la personne concernée |
| **E. Musique** | Quelle chanson aimeriez-vous entendre pendant la soirée ? | Réponse courte | | |
| | Nom de l'artiste | Réponse courte | | |
| | Un petit message pour les mariés | Paragraphe | | |
| **Confirmation** | Message de remerciement + « Un changement ? Écrivez-nous » avec les deux adresses e-mail | | | |

La description du formulaire rappelle la date limite : réponses ouvertes **jusqu'au 15 janvier 2027 inclus**. Le formulaire se ferme automatiquement le 15 janvier 2027 à 23 h 59 (Google Forms → *Publié* → *Définir une date de fermeture ou une limite de réponses*) et affiche alors un message invitant à écrire aux mariés. Pour changer de date : `rsvpDeadline` dans `index.html`, `DATE_LIMITE` dans le script puis exécuter `mettreAJourDateLimite`, et la date de fermeture dans Google Forms.

> **Migration (novembre 2026).** Le formulaire existant a été mis à jour en place par la fonction `migrerVersV2()` : son lien n'a pas changé et les réponses déjà reçues sont conservées. Dans l'onglet `Réponses`, les colonnes des anciennes questions sont simplement **masquées** (ne les supprimez pas).

**Création manuelle (sans script)** : reproduisez ce tableau dans Google Forms. Pour l'aiguillage, placez la question « Souhaitez-vous dormir au domaine ? » seule dans sa section, ouvrez le menu ⋮ de la question → *Aller à la section en fonction de la réponse*, et choisissez la section cible pour chaque réponse. Gardez **exactement** les mêmes intitulés si vous voulez utiliser le tableau de bord du script (relancez alors seulement `reconstruireTableauDeBord` après avoir relié le tableur).

---

## 4. Le tableur Google Sheets

Toutes les réponses arrivent automatiquement dans l'onglet **`Réponses`**. N'y touchez pas : ni tri, ni colonne ajoutée, ni ligne supprimée à la main. Les autres onglets se mettent à jour tout seuls.

| Onglet | Contenu |
|---|---|
| **Tableau de bord** | Nombre de réponses et nombre total de personnes · familles à relancer (au moins un « Je ne sais pas encore ») · présences du samedi (I) et du dimanche (II) **en nombre de personnes** (Oui / Incertain / Non, taux, barre) · personnes à loger sur 55 couchages, places restantes (en rouge si négatif) et taux de remplissage · régimes et allergies · liens utiles et date limite |
| **Invités** | Liste triée par nom : nombre de personnes, personnes concernées, présences samedi et dimanche (en couleur), couchage et nombre à loger, régime, allergies, coordonnées, message, n° de ligne |
| **Couchages** | Toutes les demandes (Oui / Incertain) avec le nombre de personnes à loger, plus une colonne **« Espace attribué »** (menu : L'Atelier / L'Escale / L'Étage / Pas de place) |
| **Régimes & allergies** | Les réponses concernées seulement, avec leur présence samedi et dimanche : prêt à transmettre au traiteur |
| **Musique & messages** | Chansons et artistes proposés, et les mots laissés aux mariés : prêt à transmettre au DJ |

**Bon à savoir**

- Les formules retrouvent chaque question **par son intitulé** : vous pouvez réordonner le formulaire sans rien casser. Si vous **renommez** une question, mettez à jour l'objet `Q` du script puis lancez `reconstruireTableauDeBord`.
- La colonne « Espace attribué » de l'onglet Couchages est saisie à la main à côté d'une liste qui se trie automatiquement : si une réponse arrive ou change, l'ordre des lignes peut bouger. Pour les attributions définitives, copiez la liste (*Coller spécial → valeurs uniquement*) dans un nouvel onglet.
- Si un invité répond deux fois par erreur, supprimez le doublon dans **Google Forms → Réponses → Individuelle** (corbeille). Le tableur s'aligne.
- **Réponses incomplètes ignorées** : le tableau de bord et les onglets ne comptent qu'une réponse dont la question du **samedi** est renseignée. Cela écarte les envois automatiques incomplets (comme les deux « Trial User » du 17/12/2026, supprimés le 18/12). Une réponse ajoutée avec le menu 💍 Mariage doit donc avoir le samedi rempli pour apparaître.
- Notifications : dans Forms → *Réponses* → ⋮ → **Recevoir des notifications par e-mail pour les nouvelles réponses**.
- Partagez le tableur avec l'autre marié via **Partager** → rôle *Éditeur*. Ne le rendez jamais public.

---

## Menu « 💍 Mariage » du tableur : modifier, supprimer, ajouter

Le tableur possède un menu **💍 Mariage** (à droite de « Aide »). Il vient d'un script attaché au tableur (*Extensions → Apps Script*, projet « Menu Mariage (tableur) ») ; une copie se trouve dans le dossier `menu-tableur/` de ce dépôt.

| Action | Comment faire |
|---|---|
| **✏️ Modifier un invité** | Cliquez sur sa ligne dans l'onglet **Invités** (ou **Réponses**), puis *💍 Mariage → Modifier l'invité sélectionné*. Un panneau s'ouvre à droite avec toutes ses réponses : boutons Oui / Non / Peut-être, cases pour les régimes, champs texte. **Enregistrer** met à jour le tableur et le tableau de bord. |
| **🗑️ Supprimer un invité** | Cliquez sur sa ligne, puis *💍 Mariage → Supprimer l'invité sélectionné* et confirmez. La réponse est retirée **du tableur et du formulaire**. Action définitive. |
| **➕ Ajouter une réponse** | Pour un invité qui répond par téléphone ou SMS : *💍 Mariage → Ajouter une réponse reçue hors formulaire*. La ligne est marquée d'une note « Ajouté manuellement ». |

Bon à savoir :
- La colonne **N° ligne** de l'onglet Invités sert au menu pour retrouver la bonne réponse : ne la supprimez pas.
- Les invités ne peuvent pas modifier leur réponse eux-mêmes : quand l'un d'eux signale un changement, corrigez sa ligne avec *💍 Mariage → Modifier l'invité sélectionné*.
- La première utilisation demande une autorisation Google (*Continuer → votre compte → Paramètres avancés → Accéder… → Tout sélectionner → Continuer*). Chaque personne qui utilise le menu (par exemple Agathe ou Lucas, une fois le tableur partagé) devra l'autoriser une fois de son côté.

---

## 5. Brancher le formulaire sur le site

Dans `index.html`, cherchez le bloc `CONFIG` (vers la fin du fichier) :

```js
googleFormUrl: "https://docs.google.com/forms/d/e/1FAIpQL.../viewform",
```

- Collez le lien `/viewform` donné par le script, ou celui de *Envoyer → onglet 🔗*. Le site ajoute lui-même `?embedded=true`.
- Évitez le lien court `forms.gle/...` : il ne s'intègre pas dans la page (le site affichera seulement un bouton qui ouvre le formulaire dans un nouvel onglet).
- **Tant que ce champ est vide**, la section affiche un bandeau **« Mode démonstration »** : aucune réponse ne peut être envoyée, et seul un bouton « Répondre par e-mail » est proposé. Rien n'est jamais simulé.
- Une fois branché : le formulaire s'affiche dans une carte ivoire, avec en dessous un lien « Ouvrir le questionnaire dans un nouvel onglet ». À chaque changement de page du formulaire, la page remonte automatiquement en haut de la carte.
- Si le formulaire paraît coupé ou laisse trop de blanc : ajustez `formHeight: { mobile: 1650, desktop: 1450 }`.

**Les boutons « Demander un couchage » et « Proposer une chanson »** mènent au formulaire, car Google Forms ne permet pas d'ouvrir directement une section précise. La partie musique est la dernière étape.

---

## 6. Personnaliser le site

Tout se fait dans le bloc `CONFIG`, en haut du `<script>` de `index.html`. Ouvrez le fichier avec un éditeur de texte (Bloc-notes, ou mieux, [VS Code](https://code.visualstudio.com/)).

### Textes
`nameA`, `nameB`, `tagline`, `dateLabel`, `place`, `story` (un paragraphe par ligne du tableau), `signature`, `faq` (questions / réponses, HTML autorisé), `privacy`, `contacts`.

### Programme et lieux
Tableaux `days` et `venues`. Chaque étape accepte `time`, `title`, `text`, `address`, `map` (adresse utilisée pour l'itinéraire) et `tag` (ex. `"À confirmer"`). `soft: true` affiche l'horaire en italique pour les moments sans heure précise (« Ensuite », « À l'arrivée »).

### Photos
1. Créez un dossier `photos/` à côté de `index.html`.
2. Récupérez vos photos d'origine (idéalement les fichiers originaux plutôt que les versions compressées par Wix).
3. Redimensionnez et compressez-les (<https://squoosh.app>, format WebP ou JPG, moins de 400 Ko) :

| Emplacement | Clé | Format conseillé |
|---|---|---|
| Accueil (arche) | `hero` | Portrait 1200 × 1600 |
| Notre histoire (grande) | `story` | Portrait 1200 × 1500 |
| Notre histoire (petite) | `story2` | Carré 800 × 800 |
| Église / Domaine | `eglise`, `domaine` | Paysage 1400 × 1050 (fichiers `photos/eglise.jpg` et `photos/domaine.jpg`) |
| Motif toile de Jouy | `toile` | Motif carré qui se répète |

4. Renseignez par exemple `hero: "photos/hero.webp"`. Un emplacement vide affiche un monogramme « A&L — Photo à venir » : aucune image fictive n'est imposée.

> Photos actuellement en ligne sur le site Wix (à télécharger, puis à placer dans `photos/` ; éviter de les lier directement, elles disparaîtraient avec le site Wix) :
> `a3c367_32081b857fe54604814f08ab2c3a5609~mv2.jpeg`, `a3c367_505e57987d3b48ab94fbd4174b5a49df~mv2.jpg`, `a3c367_6c8fd9efcd7047d9a006973239cf6ee2~mv2.jpg`, `a3c367_1f78eb3caec048218572b0a72c859455~mv2.jpg`, `a3c367_09e201344abf4156b0d9cb0b8eba5a52~mv2.webp` (préfixe `https://static.wixstatic.com/media/`).

### Couleurs et polices
En haut du `<style>`, bloc `:root` : changez `--sauge-fonce`, `--sauge`, `--sauge-clair`, `--foret`, etc. Toute la charte suit. Pour changer de police, remplacez le lien Google Fonts dans le `<head>` et les variables `--serif`, `--sans`, `--script`.

### Aperçu dans WhatsApp
Une fois le site en ligne, déposez une photo `photos/partage.jpg` (1200 × 630), puis décommentez la balise `og:image` dans le `<head>` en y mettant l'**URL complète** (ex. `https://agathe-et-lucas.netlify.app/photos/partage.jpg`).

---

## 7. Mettre le site en ligne

### Option A — Netlify Drop (la plus simple, 2 minutes, gratuit)
1. Rassemblez `index.html` et le dossier `photos/` dans un dossier, par exemple `mariage/`.
2. Allez sur <https://app.netlify.com/drop> et glissez-y le dossier.
3. Créez un compte gratuit pour conserver le site, puis *Site configuration → Change site name* → `agathe-et-lucas` → adresse `https://agathe-et-lucas.netlify.app`.
4. Pour mettre à jour : *Deploys* → glissez à nouveau le dossier.

### Option B — GitHub Pages
1. Créez un dépôt (ex. `mariage`) sur <https://github.com>, ajoutez `index.html` et `photos/` (*Add file → Upload files*).
2. *Settings → Pages → Branch : main / root → Save*.
3. Le site est publié sur `https://VOTRE-PSEUDO.github.io/mariage/` en une à deux minutes.

### Nom de domaine personnalisé (facultatif)
Achetez par exemple `agathe-et-lucas.fr` (environ 10 € par an chez OVH, Gandi…) puis reliez-le dans Netlify : *Domain management → Add a domain*. Le HTTPS est automatique.

---

## 8. Tester avant d'envoyer

- [ ] Ouvrir le site **sur un téléphone** (iPhone et Android si possible), depuis le lien envoyé dans WhatsApp.
- [ ] Envoyer une **réponse test** complète, vérifier qu'elle apparaît dans *Réponses*, *Invités* et le *Tableau de bord*.
- [ ] Tester les deux branches de l'hébergement (Oui → questions de couchage ; Non → passage direct aux régimes).
- [ ] Tester sur un navigateur **non connecté** à Google (navigation privée) : aucun compte ne doit être demandé.
- [ ] Cliquer sur tous les liens d'itinéraire et les adresses e-mail.
- [ ] **Supprimer la réponse test** (Forms → Réponses → Individuelle → corbeille).

## 9. Partager aux invités

Message type pour WhatsApp, SMS ou e-mail :

> Bonjour ! 💌 Nous nous marions le samedi 22 mai 2027 en Normandie, avec un brunch le dimanche 23. Programme, lieux, hébergement… tout est ici : https://golapomme.github.io/mariage-agathe-lucas/
> Merci de nous répondre **au plus tard le 15 janvier 2027** — une seule réponse suffit pour votre couple ou votre famille. Agathe & Lucas

- Pour envoyer directement vers la réponse : ajoutez `#rsvp` à la fin du lien (l'enveloppe ne s'affiche pas dans ce cas).
- Pour les invités moins à l'aise avec le numérique, un QR code sur le faire-part papier fonctionne très bien : générez-le sur <https://www.qr-code-generator.com> ou dans Chrome (*Partager → Créer un code QR*).
- Relance : l'indicateur « invités à relancer » du tableau de bord liste les « Je ne sais pas encore » ; le filtre de l'onglet *Invités* vous donne leurs noms.

---

## 10. Points à confirmer avant publication

1. **Adresse du domaine** : le site affiche « 13 route de Soignolles, 14190 Le Bû-sur-Rouvres » (adresse publiée par les annuaires de lieux de mariage). À vérifier avec le domaine.
2. **Mention de confidentialité** : elle promet une suppression des données après l'événement. Pensez à la faire, ou modifiez le texte (`CONFIG.privacy`).
3. **Base des réponses** : réinitialisée le 15/12/2026 (formulaire et tableur vides).
