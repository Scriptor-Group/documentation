# Modèles de documents

Un modèle de document est un fichier du Drive dans lequel vous écrivez des variables entre doubles accolades, par exemple `{{Nom du client}}`. Une fois le fichier défini comme modèle, Suite 366 en tire un formulaire : vous remplissez un champ par variable et un nouveau document est créé, sans toucher au modèle.

Les modèles se rangent dans des projets, que vous partagez avec vos collègues, vos équipes ou vos agents IA. Un agent peut ainsi préparer un courrier ou un contrat à partir du modèle de votre organisation, au lieu de le rédiger de zéro.

## En bref

| Notion | Ce que c'est |
|---|---|
| Variable | Un nom entre doubles accolades dans le contenu du fichier : `{{nom}}`. Elle est détectée automatiquement. |
| Modèle | Un fichier du Drive marqué comme modèle, avec un nom, une description et les réglages de ses variables. |
| Projet de modèles | Un ensemble de modèles que l'on partage en une fois. |
| Bibliothèque | La vue « Modèles » du Drive : vos projets et ceux partagés avec vous. |

Le fichier reste la source du modèle. Il n'est pas copié : si vous le modifiez dans l'éditeur, le modèle suit, et ses variables sont relues.

## Écrire des variables dans un fichier

Ouvrez ou créez un fichier dans le Drive et écrivez une variable partout où une valeur doit changer d'un document à l'autre.

![Un fichier dont le texte contient des variables entre doubles accolades](./assets/modeles/fichier-variables.png)

Règles d'écriture :

- une variable commence par une lettre, un chiffre ou un tiret bas, et peut contenir des lettres (accents compris), des chiffres, des espaces, `_`, `-`, `.` et l'apostrophe, sur 64 caractères au plus : `{{nom}}`, `{{Nom du client}}`, `{{date_signature}}` ;
- la même variable peut apparaître plusieurs fois : elle ne donne qu'un seul champ dans le formulaire ;
- la casse, les accents et les séparateurs ne comptent pas : `{{Nom du client}}`, `{{nom_du_client}}` et `{{NomDuClient}}` désignent la même variable.

### Formats acceptés

| Format | Où les variables sont lues | À savoir |
|---|---|---|
| Word (`.docx`) | Corps du texte, en-têtes, pieds de page, notes | La valeur prend la mise en forme de l'endroit où la variable est écrite. |
| Excel (`.xlsx`) | Cellules et zones de texte | Une cellule remplie reste une cellule de texte, même si la valeur est un nombre. |
| PowerPoint (`.pptx`) | Diapositives, notes, masques et dispositions | |
| Fichiers texte | `txt`, `md`, `html`, `csv`, `tsv`, `json`, `xml` | Dans un CSV, une valeur qui contient le séparateur est mise entre guillemets. |

Les PDF, les images et les anciens formats `.doc`, `.xls` et `.ppt` ne peuvent pas devenir des modèles : l'entrée de menu n'apparaît pas sur ces fichiers.

## Définir un fichier comme modèle

1. Dans le Drive, faites un clic droit sur le fichier (ou ouvrez son menu « ... »).
2. Choisissez **Définir comme modèle**.

![Le menu d'un fichier du Drive, avec l'entrée Définir comme modèle](./assets/modeles/clic-droit.png)

3. Renseignez le dialogue :

| Champ | Rôle |
|---|---|
| Nom du modèle | Le nom affiché dans la bibliothèque. |
| Projet de modèles | Le projet où ranger le modèle. Vous pouvez en créer un sur place avec « Nouveau projet… ». |
| Description | Dites quand utiliser ce modèle. Les agents s'en servent pour choisir le bon. |
| Langue du document | Fixe le format des dates et des nombres, quelle que soit la langue de la personne ou de l'agent qui remplit. |

![Le dialogue Définir comme modèle : nom, projet, description et langue du document](./assets/modeles/definir.png)

4. Sous ces champs, le dialogue liste les variables trouvées dans le fichier. Pour chacune, indiquez :
   - une **consigne** (« Que faut-il y mettre ? ») : elle s'affiche sous le champ du formulaire et guide l'agent qui remplit le modèle ;
   - un **type**, proposé d'après le nom de la variable et modifiable ;
   - en dépliant « Options » : le libellé du champ et une valeur par défaut.

![La liste des variables détectées, avec une consigne et un type pour chacune](./assets/modeles/variables.png)

5. Cliquez **Définir comme modèle**.

Le fichier porte désormais la pastille « Modèle » dans le Drive. Son menu propose **Créer à partir du modèle** et **Régler le modèle**.

Pour définir un fichier comme modèle, vous devez avoir le droit de le partager : le projet donnera son contenu à lire aux personnes avec qui il est partagé.

### Types de champ

Le type contrôle la valeur saisie et fixe la façon dont elle est écrite dans le document. Un champ vide est toujours accepté.

| Type | Valeur acceptée | Écrite dans le document |
|---|---|---|
| Texte | Tout texte | Telle quelle |
| Texte long | Texte sur plusieurs lignes | Telle quelle |
| Nombre | `12500`, `12 500,5` | `12 500,5` |
| Montant | Un nombre, sans devise | `12 500,00` (deux décimales) |
| Date | `01/03/2027`, `2027-03-01` | `01/03/2027` |
| Date en toutes lettres | Les mêmes écritures | `1 mars 2027` |
| E-mail | Une adresse valide | Telle quelle |
| Liste de choix | Une des options définies | L'option choisie |

Les exemples ci-dessus valent pour un modèle en français. Dans un modèle dont la langue du document est l'anglais, les mêmes valeurs s'écrivent `12,500.50` et `1 March 2027`.

## Créer un document à partir d'un modèle

Trois chemins mènent au même formulaire :

- **Créer à partir du modèle**, dans le menu du fichier modèle ;
- **Utiliser**, sur la carte d'un modèle dans la bibliothèque ;
- **Nouveau**, puis **À partir d'un modèle…**, dans l'en-tête du Drive ou au clic droit sur le fond d'un dossier.

![Le menu Nouveau du Drive, avec l'entrée À partir d'un modèle](./assets/modeles/nouveau.png)

Ce dernier chemin ouvre un sélecteur : les modèles y sont regroupés par projet, avec une recherche.

![Le sélecteur de modèles, regroupés par projet](./assets/modeles/selecteur.png)

Le formulaire propose un champ par variable, adapté à son type : calendrier pour une date, liste déroulante pour un choix, zone de texte pour un texte long. Chaque champ rappelle la consigne saisie à la création du modèle.

![Le formulaire de remplissage, avec une valeur refusée car elle n'est pas un nombre](./assets/modeles/formulaire.png)

À savoir :

- une valeur qui ne respecte pas le type de son champ est signalée sous le champ et empêche la création ;
- un champ laissé vide est remplacé par du vide dans le document ; le bas du formulaire indique combien de champs sont vides ;
- le nom du document accepte les variables, par exemple `Contrat {{client}}` ;
- le document est enregistré dans le dossier d'où vous venez, ou dans « Mes fichiers » ;
- pour un modèle Word, Excel ou PowerPoint, vous pouvez choisir le format PDF, si la conversion est disponible sur votre instance.

Le document créé s'ouvre aussitôt. Le modèle, lui, n'a pas changé.

![Le document produit : les variables sont remplacées par les valeurs saisies](./assets/modeles/document-produit.jpg)

## La bibliothèque de modèles

Dans le Drive, le sélecteur de vues donne accès à la vue **Modèles**. Elle affiche à gauche vos projets et ceux partagés avec vous, à droite les modèles du projet choisi, avec leur description et leurs variables.

![La bibliothèque : projets à gauche, modèles en cartes à droite](./assets/modeles/bibliotheque.png)

La recherche porte sur le nom, la description, le projet et les variables. Sur un projet dont vous êtes administrateur, vous pouvez le partager, le renommer ou le supprimer. Supprimer un projet ne supprime aucun fichier du Drive.

## Partager un projet de modèles

Un projet se partage avec des personnes, des équipes ou des PersonIA de l'organisation, depuis la bibliothèque (bouton **Partager**). Il ne se partage pas par lien public.

| Niveau | Ce qu'il permet |
|---|---|
| Lecteur | Voir les modèles du projet et les remplir |
| Éditeur | En plus : ajouter, régler, déplacer et retirer des modèles |
| Administrateur | En plus : partager, renommer et supprimer le projet |

Deux règles à connaître :

- **Remplir un modèle ne demande pas d'accès au fichier d'origine.** C'est le partage du projet qui donne à lire son contenu. Vos collègues utilisent le modèle sans voir ni pouvoir modifier le fichier dans votre Drive.
- **Un administrateur d'organisation n'a pas d'accès automatique** aux projets de modèles des autres, comme pour les fichiers du Drive.

## Faire remplir un modèle par un agent

Un agent IA peut chercher un modèle, demander les valeurs qui lui manquent et produire le document.

Pour l'y autoriser, ouvrez l'agent et, dans ses permissions, cochez :

- **Utiliser les modèles de documents** : l'agent liste les modèles et les remplit ;
- **Gérer les modèles** (facultatif) : l'agent peut aussi créer, régler et retirer des modèles.

Un agent n'utilise que les modèles des projets auxquels a accès la personne pour qui il travaille. Une PersonIA, qui a son propre compte, ne voit que les projets partagés avec elle : partagez-lui un projet comme vous le feriez avec un collègue.

Demandez ensuite le document en langage courant. Exemple : « Prépare une lettre de relance pour Dupont SARL : facture 2026-0317 du 17 mars 2026, 2 880 euros TTC, signée par Claire Delmas. »

![Un agent produit une lettre de relance à partir du modèle et en rend le récapitulatif](./assets/modeles/agent.jpg)

Ce que fait l'agent :

- il choisit le modèle d'après sa description, puis lit la consigne et le type de chaque variable ;
- s'il lui manque une valeur, le document n'est pas créé : l'agent vous demande la valeur au lieu de l'inventer ;
- une valeur au mauvais format (une date illisible, un montant en lettres) est refusée avant toute création : aucun document à moitié rempli n'est produit ;
- le document créé est rangé dans le dossier de la conversation et apparaît dans le chat, prêt à être ouvert.

Plus la description du modèle et les consignes des variables sont précises, mieux l'agent choisit et remplit.

## Modifier ou retirer un modèle

- **Modifier le contenu** : ouvrez le fichier dans le Drive et modifiez-le. Les variables ajoutées ou supprimées sont prises en compte à la prochaine utilisation. Les réglages d'une variable retirée par erreur lui reviennent si vous la réécrivez.
- **Changer le nom, la description, le projet ou les réglages des variables** : menu du fichier, **Régler le modèle**.
- **Retirer un fichier des modèles** : dans le même dialogue, **Retirer des modèles**. Le fichier reste dans le Drive ; seuls les réglages du modèle sont perdus.

Un fichier mis à la corbeille garde son modèle, mais celui-ci disparaît de la bibliothèque et ne peut plus être rempli tant que le fichier n'est pas restauré.

## Limites

- Les modèles remplacent des valeurs. Ils ne gèrent ni les passages conditionnels, ni les tableaux dont le nombre de lignes varie.
- Une variable doit tenir dans un seul paragraphe.
- Dans Excel, une cellule remplie contient du texte : elle n'entre pas dans une formule de calcul.
- Un fichier modèle ne dépasse pas 50 Mo (5 Mo pour un fichier texte).

## Questions fréquentes

**Une variable n'apparaît pas dans le formulaire.** Vérifiez qu'elle est écrite avec deux accolades de chaque côté, sans retour à la ligne à l'intérieur, et qu'elle ne contient que des caractères admis.

**Les dates sortent dans le mauvais format.** Le format suit la langue du document, réglée dans **Régler le modèle**, et non la langue de votre interface.

**Un collègue voit la pastille « Modèle » mais pas « Créer à partir du modèle ».** Il voit le fichier, mais le projet du modèle n'est pas partagé avec lui. Partagez-lui le projet depuis la bibliothèque.

**L'agent rédige le document lui-même au lieu d'utiliser le modèle.** Vérifiez que la permission « Utiliser les modèles de documents » est cochée sur l'agent, que le projet est accessible, et que la description du modèle dit clairement à quoi il sert.

**L'export PDF est refusé.** Il n'existe que pour les modèles Word, Excel et PowerPoint, et dépend de la conversion installée sur votre instance. Le format d'origine reste toujours disponible.
