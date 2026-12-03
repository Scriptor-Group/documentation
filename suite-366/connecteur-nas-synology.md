# Connecteur NAS Synology

Les documents de travail d'une organisation vivent souvent sur un NAS Synology : factures, contrats, courriers scannés, archives. Ce connecteur donne à un agent Suite 366 un accès en lecture à ces fichiers, sans que personne ait à les copier à la main.

Une fois le NAS branché, l'agent sait :

- **parcourir** les dossiers partagés et leurs sous-dossiers ;
- **chercher** un fichier par son nom, son type ou sa date de modification ;
- **lire** un fichier texte sur place ;
- **importer** un document dans le Drive de Suite 366, où son texte est extrait comme pour tout fichier, pour le lire, le résumer ou le recouper avec d'autres.

L'agent ne fait que lire : il ne modifie, ne renomme et ne supprime rien sur le NAS.

## Avant de commencer

**Côté NAS**

- Un NAS Synology sous DSM, avec File Station activé. Le connecteur a été validé sur DSM 7. DSM 6 n'a pas encore été validé sur un appareil.
- Une adresse directe du NAS, joignable depuis votre Suite 366, par exemple `https://nas.exemple.fr:5001`. L'accès par QuickConnect n'est pas pris en charge.
- Un compte DSM dédié à l'agent. Limitez-le aux dossiers utiles, en lecture seule, et ne lui activez pas la vérification en deux étapes : un compte qui la demande est refusé.

**Côté Suite 366**

- Être administrateur de l'organisation. Brancher un NAS désigne un serveur de votre réseau : ce réglage n'est pas ouvert à tous les membres.
- Un agent en mode agentique. Le connecteur se règle agent par agent, et un agent se branche sur un seul NAS.
- Pour importer des fichiers, l'agent doit avoir la permission de créer des fichiers dans le Drive.

Toutes les personnes qui peuvent parler à l'agent lisent le NAS à travers ce compte. Ce sont donc le compte DSM et le dossier de départ, décrit plus bas, qui fixent ce que l'agent peut montrer.

## Brancher le NAS sur un agent

1. Ouvrez l'agent, puis l'étape **Autonomie et intégrations**.
2. Dans la zone **Connecteurs**, cliquez **Ajouter**.

![La zone Connecteurs du formulaire d'agent, encore vide](./assets/nas/connecteurs-zone.jpg)

3. Dans le catalogue, choisissez **Synology**, dans la catégorie Stockage.

![Le catalogue des connecteurs, filtré sur la catégorie Stockage](./assets/nas/catalogue.jpg)

4. Renseignez la carte du connecteur :

| Champ | Ce qu'il faut y mettre |
|---|---|
| Adresse du NAS | L'adresse de DSM avec son port, par exemple `https://nas.exemple.fr:5001`. |
| Compte DSM | Le compte dédié à l'agent. |
| Dossier de départ | Facultatif. Si vous le remplissez, l'agent ne voit que ce dossier et ses sous-dossiers. |
| Mot de passe du compte | Celui du compte DSM. Il est chiffré dès l'enregistrement et n'est plus jamais affiché. |
| Droits accordés à l'agent | « Parcourir les dossiers et chercher des fichiers », « Lire le contenu et importer dans le Drive », ou les deux. |

![La carte du connecteur remplie : adresse, compte, dossier de départ et droits](./assets/nas/carte-remplie.jpg)

5. Cliquez **Tester**. Le test se connecte au NAS et affiche son nom et le nombre de dossiers partagés accessibles. Si le certificat du NAS n'est pas reconnu, la carte vous le présente : voir la section suivante.
6. Cliquez **Enregistrer**.

Sans aucun droit coché, le connecteur est enregistré mais l'agent ne reçoit aucun outil.

## Approuver le certificat du NAS

Un NAS présente presque toujours un certificat que les navigateurs et les serveurs ne reconnaissent pas : le certificat d'origine de Synology, ou un certificat émis pour un autre nom que l'adresse saisie. Plutôt que de vous proposer de ne plus vérifier le certificat, Suite 366 vous le montre et vous laisse décider.

Au premier test, la carte affiche le certificat que le NAS présente : son nom, son émetteur, sa date de fin de validité et son empreinte.

![Le certificat présenté par le NAS, avec son empreinte, en attente de votre décision](./assets/nas/certificat.jpg)

Avant de cliquer **Faire confiance à ce certificat**, comparez l'empreinte à celle du certificat de votre NAS, telle que votre navigateur l'affiche quand vous ouvrez l'adresse de DSM (détails du certificat, empreinte SHA-256). C'est cette comparaison qui prouve que vous parlez bien à votre NAS.

Une fois le certificat approuvé :

- seul ce certificat est accepté pour ce NAS ;
- s'il change, la connexion est refusée avant qu'aucune donnée ne parte, et la carte vous demande une nouvelle approbation. Cela arrive normalement quand le certificat est renouvelé ;
- s'il expire, il faut le renouveler sur le NAS : l'approuver de nouveau ne suffirait pas.

![Le test réussi après approbation : le certificat approuvé et le nombre de dossiers accessibles](./assets/nas/test-reussi.jpg)

Un NAS doté d'un certificat reconnu, par exemple un certificat Let's Encrypt associé à son nom de domaine, n'a rien à approuver.

## Interroger les fichiers

Une fois le connecteur enregistré, on parle à l'agent comme d'habitude. Il choisit lui-même de parcourir, de chercher, de lire ou d'importer.

### Avoir une vue d'ensemble

Demande : « Quels dossiers vois-tu sur le NAS ? Donne-moi une vue d'ensemble de ce qu'ils contiennent. »

L'agent parcourt les dossiers partagés et rend leur arborescence, avec la taille des fichiers. Sur le NAS de démonstration, il a aussi signalé deux doublons probables.

![La vue d'ensemble rendue par l'agent : fichiers et remarques](./assets/nas/vue-ensemble.jpg)

### Chercher et recouper

Demande : « Cherche toutes les factures en PDF sur le NAS. Lesquelles concernent Dupont, et pour quel montant TTC ? »

L'agent cherche les PDF, importe ceux qu'il doit lire, puis répond avec un tableau : numéro de facture, client, montant. Il a reconnu que deux des quatre fichiers étaient des copies exactes des deux autres.

![La réponse à la recherche de factures : quatre fichiers trouvés, deux factures distinctes](./assets/nas/factures.jpg)

### Lire un document

Demande : « Que prévoit le contrat de prestation Dupont pour les honoraires et la résiliation ? »

L'agent importe le contrat Word dans le Drive, en lit le texte et répond article par article. Le fichier importé apparaît dans la conversation, sous forme de carte à ouvrir ou à télécharger.

![Le contrat importé du NAS, en carte dans la conversation, et la réponse de l'agent](./assets/nas/contrat.jpg)

### Ce que devient un fichier importé

- Il est rangé dans le Drive, dans le dossier de la conversation avec l'agent.
- Son texte est extrait comme pour tout fichier du Drive : l'agent peut le relire plus tard, et vous pouvez l'ouvrir vous-même.
- Suite 366 garde la trace de sa provenance : le NAS et le chemin d'où il vient.
- Le fichier d'origine, sur le NAS, n'est pas touché.

Les fichiers texte (`txt`, `csv`, `md`, `json`, journaux) se lisent directement, sans import, y compris ceux enregistrés dans un ancien encodage Windows.

## Limiter l'agent à un dossier

Le champ **Dossier de départ** restreint un agent à une partie du NAS. Un agent de comptabilité peut ainsi ne voir que `/Comptabilite`, même si le compte DSM qu'il utilise a accès à d'autres dossiers.

La règle est appliquée par Suite 366 avant toute demande au NAS : un chemin situé hors du dossier de départ est refusé, quelle que soit la façon dont il est écrit. L'agent le dit clairement à la personne qui lui parle.

![Limité au dossier Comptabilite, l'agent refuse d'ouvrir un contrat rangé dans Clients](./assets/nas/refus-hors-dossier.jpg)

Les droits du compte DSM restent la première limite. Le dossier de départ en ajoute une, propre à chaque agent : les deux se cumulent.

## Sécurité

| Point | Ce que fait Suite 366 |
|---|---|
| Lecture seule | Aucun outil de l'agent n'écrit sur le NAS. Importer un fichier, c'est en faire une copie dans le Drive. |
| Mot de passe | Il est chiffré dès l'enregistrement et ne redescend jamais vers le navigateur. Si l'adresse du NAS ou le compte change, il doit être ressaisi : un mot de passe enregistré n'est jamais envoyé à un autre serveur que celui pour lequel il a été saisi. |
| Certificat | Une fois approuvé, lui seul est accepté. Un autre certificat, même valide, fait échouer la connexion avant tout envoi. |
| Connexion chiffrée | Hors du réseau local, seul le https est accepté. En clair (http, port 5000), le connecteur ne parle qu'à une adresse du réseau local, et le test le signale. |
| Réseau | Sur une box Suite 366 installée dans vos locaux, le NAS du réseau local est joignable. Dans les autres déploiements, les adresses privées sont refusées, sauf si l'exploitant de l'instance les autorise. |
| Qui règle quoi | Seul un administrateur de l'organisation peut ajouter, modifier ou retirer le connecteur. |
| Blocage par le NAS | Après un refus de connexion, le connecteur attend avant de réessayer, pour que DSM ne bloque pas l'adresse de Suite 366 après plusieurs échecs. |

Flux de données : Suite 366 ouvre une connexion vers le NAS, à l'adresse que vous avez saisie, et vers lui seul. Rien n'est écrit sur le NAS. Un fichier importé est copié dans le Drive de votre organisation, où s'appliquent les droits et les traitements habituels de vos fichiers.

## Limites

Le connecteur ne sait pas, aujourd'hui :

- écrire, renommer ou supprimer sur le NAS ;
- chercher dans le contenu des fichiers du NAS : la recherche porte sur les noms. Pour interroger le contenu, l'agent importe le fichier ;
- importer un dossier entier d'un coup : les fichiers s'importent un par un, 100 Mo au plus par fichier ;
- brancher plusieurs NAS sur un même agent ;
- utiliser un compte protégé par la vérification en deux étapes, ou une adresse QuickConnect.

## Messages courants

| Message | Ce qu'il faut faire |
|---|---|
| Le certificat du NAS n'est pas reconnu | Comparer l'empreinte, puis approuver le certificat. |
| Le NAS présente un autre certificat que celui approuvé | Le certificat a changé. Vérifier qu'il a bien été renouvelé, puis approuver le nouveau. |
| Le certificat du NAS a expiré ou n'est pas encore valide | Renouveler le certificat sur le NAS, puis approuver le nouveau. |
| Compte inconnu ou mot de passe incorrect | Vérifier le compte DSM et son mot de passe. |
| Ce compte demande une vérification en deux étapes | Utiliser un compte dédié qui n'en a pas. |
| Adresse ou compte modifié : ressaisissez le mot de passe | Retaper le mot de passe du compte DSM, puis tester de nouveau. |
| Une adresse https est exigée pour un NAS hors du réseau local | Utiliser l'adresse https du NAS (port 5001 par défaut). |
| Le NAS renvoie vers une autre adresse | Utiliser l'adresse https du NAS, avec son port. |
| NAS injoignable | Vérifier l'adresse, le port, et que le NAS est allumé et joignable depuis Suite 366. |
| Chemin hors du dossier autorisé pour cet agent | Le fichier est hors du dossier de départ : c'est le comportement voulu. |
