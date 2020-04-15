# vue générique

> **S1: Ajouter un candidat** 

 * **S1.1 Ajouter les informations générales et complémentaires:**

En tant que **responsable RH** je voudrais avoir la possibilité d' **Ajouter** les détails  d'un candidats et de **remplir** les champs suivants :

**Informations générales:**(Nom*, Prénom*, Titre*,Mail*(avec bouton "+" pour ajouter une autre adresse mail), Tel (avec bouton "+" pour ajouter un numéro tel),Date de naissance, Nationalité, Adresse (lieu -code postal-ville-pays)). 

**Informations RH:** (Etat (par défauts en cours), Département, Responsable RH, Responsable manager, Mobilité, Disponibilité).

***

 * **S1.2 Ajouter les informations contractuelles et Contrat RH proposé:**

En tant que **Responsable RH** je souhaite avoir la possibilité d’accéder à l'interface Information contractuelle et de remplir ses champs et d'avoir la possibilité de proposé un type du contrat RH.

**les informations contractuelles:** Salaire actuel,salaire souhaité,devise,type contrat souhaité..

**le contrat proposé:** type*,Date début*, Date fin*,Salaire proposé*,..


***

 * **S1.3 Ajouter les compétences techniques:** 

En tant qu'un **Responsable RH** je souhaite avoir la possibilité d'accéder à l'interface Compétence Technique et de remplir ses champs. 
le responsable RH peut ajouter une évaluation technique ou RH, l’évaluation est caractérisé par une date,un type, une note et un commentaire si il existe.

***

> **S2: Scan CV**

En tant que Responsable RH, je souhaite pourvoir Ajouter un candidat et remplir ses informations en scannant son CV.
Si on clique sur le bouton  "Scanner un CV" une interface "choisir un CV" s'affichera et l'utilisateur peut choisir un fichier depuis son ordinateur,et cliquer sur "Ajouter", l’utilisateur peut "Annuler" cette opération et retourner a la page principale.   

***

> **S3: Modifier Candidat:**

En tant que Responsable RH, je souhaite pourvoir modifier les données d’un candidat. Je peux modifier tous les onglets (Informations générales, coordonnées, compétences, contrat, évaluation) et enregistrer les modifications apportées en cliquant sur le bouton « Enregistrer ». Je peux aussi annuler une modification en cours à l’aide du bouton « Annuler »

 * **S3.1 Modifier les informations générales,complémentaires, compétences et changer le statut :**

**Fonctionnalité : Modifier Candidat**

Scénario 1 : Modifier les informations générales d’un candidat 

Étant donné que je dispose d’un compte utilisateur « Admin »

Quand j’accède au menu « Candidat » 

Et que je choisi un candidat à modifier

Et que je clique sur le bouton de modification 

Et que j’accède à l’onglet **« Informations Générales »**

Et que je modifie les champs à modifier dans le volet « Informations » ou « Informations complémentaires »

Et que je clique sur le bouton « Enregistrer » du formulaire

Alors les modifications apportées sont enregistrées et mises à jour

Et la page est rafraîchit avec les données mis à jour

 * **S3.2 Modifier les informations contractuelles et Contrat RH proposé:**

**Fonctionnalité : Modifier Candidat**

Scénario 1 : Modifier les informations contractuelles

Étant donné que je dispose d’un compte utilisateur « Admin »

Quand j’accède au menu « Candidat » 

Et que je choisi un candidat à modifier

Et que je clique sur le bouton de modification 

Et que j’accède à l’onglet **« Contrat »**

Et que je modifie les champs à modifier dans le volet «  Informations Contractuelles »

Et que je clique sur le bouton « Enregistrer » du formulaire

Alors les informations contractuelles sont enregistrées et mises à jour

Et la page est rafraîchit avec les données mis à jour



**Fonctionnalité : Modifier Candidat** 

Scénario 2 : Modifier le contrat RH proposé 

Étant donné que je dispose d’un compte utilisateur « Admin »

Quand j’accède au menu « Candidat » 

Et que je choisi un candidat à modifier

Et que je clique sur le bouton de modification 

Et que j’accède à l’onglet « Contrat »

Et que je clique sur le bouton de modification

Et que je modifie les champs à modifier dans le volet **« Contrat RH proposé »**

Et que je clique sur le bouton « Enregistrer » du volet

Alors le contrat RH proposé est mis à jour

Et la page est rafraîchit avec les données mis à jour

 * **S3.3 Modifier les pièces jointes (CV,Lettre,Diplôme,...)**

**Fonctionnalité : Modifier Candidat**
 
Scénario 3 : Modifier la pièce jointe

Étant donné que je dispose d’un compte utilisateur « Admin »

Quand j’accède au menu « Candidat » 

Et que je choisi un candidat à modifier

Et que je clique sur le bouton de modification 

Et que j’accède à l’onglet **« Compétences »**

Et que je clique sur « Choisir un fichier » 

Et que je choisi un nouveau fichier 

Et que je clique sur le bouton « Enregistrer » du volet « Profile Technique »

Alors la pièce jointe du candidat est mis à jour

***
> **S4: Consulter Candidat:**

En tant que **responsable RH** je voudrais avoir la possibilité de **visualiser** les détails d'un candidats et faire les actions suivantes:
1. Convertir
2. Supprimer
3. Changer Statut
4. Commenter 
5. mettre a jour un CV
6. Modifier profil

En tant que recruteur je voudrais avoir la possibilité je visualiser les détails d'un candidats et de commenter cette candidature. 

***

> **S5: Gérer les Actions d'un candidat:**

En tant que **Responsable RH** souhaitons rajouter sur cette interface un bouton « Action » qui servira à : 
1. Notifier*
2. Proposer un Test
3. Imprimer / Télécharger
4. Envoyer un e-mail
5. Transférer par un e-mail

(*)Notifier: Mentionner un rappel pour recontacter le consultant à une date précise. Ce rappel doit générer un rappel à une ou deux personnes avant 24h ou 48h via un mail qui s’envoi automatiquement de l’ERP vers l’adresse du ou de la commerciale/ Manager …

***

> **S6: Gérer les commentaires d'un candidat:**

> **S7: Supprimer un candidat:**

En tant que **responsable RH** je voudrais avoir la possibilité de **Supprimer** un candidats ajouter par erreur.

