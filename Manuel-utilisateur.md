## Présentation du plugin pdf 

Cette extension fonctionne à partir de la **version 0.70** de GLPI

Elle permet de créer le PDF de nombreux éléments de GLPI (ordinateur, information financières, utilisateur...).
Tous les éléments ne sont pas actuellement gérés.


## Installation 

Après la décompression de l'archive dans la dossier plugin de glpi connectez vous sur GLPI en tant qu'administrateur :

Menu : Configuration / Plugins / Impressions PDF / Installation

Cette opération permet de créer les tables utilisées par l'extension.

## Gestion des droits

Menu : Configuration / Plugins / Impressions PDF / Gestion des droits par profil

Cette étape vous permet de définir les profils utilisateurs qui pourront utiliser l'extension

**Vous devez configurer ces droits.**

## Réglage des préférences utilisateur

  *  GLPI 0.70 : Menu : Plugins / Impression PDF
  *  GLPI >= 0.71 : Préférences / onglet Plugins.

Cette option permet de définir quelles parties de la fiche seront éditées par défaut.
Elle sert principalement pour les impressions PDF depuis les actions de masse.


### Impression d'une fiche 

Depuis la fiche d'un **objet**

Onglet : Plugins / Impression PDF

Choisissez les parties à éditer, l'orientation, puis bouton Imprimer. Le PDF s'ouvre dans une nouvelle fenêtre de votre navigateur.

### Impression massive 

N'oubliez pas de définir vos préférences avant d'utiliser cette fonction.

Depuis l'écran de recherche de l'objet, sélectionnez les éléments à éditer et dans le menu de mise à jour massive, utilisez **Imprimer en PDF**.

Un PDF complet s'ouvre dans la fenêtre de votre navigateur.

## Astuce 

Adoptez l'éco attitude. 
N'imprimez pas les PDF mais enregistrez les sur le disque de votre ordinateur.

## Impression des coûts (depuis la version 1.3.1)

Pour que le symbole de la devise soit ajoutée au coût, il faut définir la devise internationale à utiliser.
L'affichage tient compte de la langue de l'utilisateur connecté ainsi que de la devise choisie dans Configuration / Impression PDF
ex : en Français => 10,00 $
     en Anglais  => $10.00

## Ajout de texte personnalisé (depuis la version 3.0.0)

Vous pouvez ajouter un texte qui apparaitra à la fin de l'impression du PDF dans Configuration / Impression PDF