# Génération du livre de règles de Chroniques Oubliées version Naruto

Pour générer le livre de règles, il faut être en possession des sources du script de génération, des données de voies et d'objets au format JSON. Il faut ensuite lancer la génération du document et enfin effectuer les opérations de post-traitement.

## Installer l'environnement pour la génération du livre de règles

Le script pour générer le livre de règles se trouve ici : [python-conaruto](https://github.com/conaruto/python-conaruto)

Mise en place et activation de l'environnement :
```
python3 -m venv python-conaruto-venv
cd python-conaruto-venv
source bin/activate
```

Installation des modules nécessaires :
```
python -m pip install odfpy
```

Clonage du dépot :
```
git clone https://github.com/conaruto/python-conaruto.git
```

## Mises à jour des fichiers de données au format JSON (optionnel)

La dernière version des fichiers de données se trouvent sur cette page : [https://conaruto.github.io/data](https://conaruto.github.io/data). Il faut récupérer les fichiers suivants et les mettre à la place de ceux existant dans le répertoire src du dépôt script de génération :
  
  * naruto-ways.json (Le fichier contenant les voies)
  * naruto-objects.json (le fichier contenant les objets)

## Génération du document

Vous devez être dans l'environnement python que vous avez créé et celui-ci doit être activé :
```
cd python-conaruto
python3 gen-conaruto-rules.py
```

## Postraitement

Pour pouvoir effectuer le post traitement, il faut avoir une version de LibreOffice supérieure ou égale à la version 6.4.6.2 (Bug avec les versions inférieure à 6).

### Corrections des accents

La fonte utilisée par Chroniques Oubliées génère des accents majuscules pour les minuscules. Il faut donc faire les remplacements suivants :

  * "Voie du ninja medecin" par "Voie du ninja médecin" (caractère spécial U+8E de la fonte Ferox)
  * "Voies et capacites" par "Voies et capacités" (caractère spécial U+8E de la fonte Ferox)
  * "Competences" par "Compétences" (caractère spécial U+8E de la fonte Ferox)
  * "Des de vie" par "Dés de vie" (caractère spécial U+8E de la fonte Ferox)
  * "Acheter de l equipement" par "Acheter de l equipement" (caractère spécial U+8E de la fonte Ferox)
  * "Materiels" par "Materiels" (caractère spécial U+8E de la fonte Ferox)
  * "Comment se proteger" par "Comment se proteger" (caractère spécial U+8E de la fonte Ferox)
  * "Systeme monetaire" par "Système monétaire" (caractères spéciaux U+8E et 8+8F de la fonte Ferox)
  * "Voie des huit portes celestes" par "Voie des huit portes celestes" (caractère spécial U+8F de la fonte Ferox)
  * "Voie du clan Hyuga" par "Voie du clan Hyûga" (caractère spécial U+9E de la fonte Ferox)
  * "Voie du jinchuriki" par "Voie du Jinchûriki"(caractère spécial U+9E de la fonte Ferox)
 
> Une macro permet de faire cela automatiquement et est disponible ici : https://github.com/conaruto/python-conaruto/tree/main/contrib.

### Mettre à jour l'index

Se position sur le sommaire puis avec un clic droit faire "Mettre à jour l'index"

### Positionner les images 

  * Techniques principales, voie du taijutsu : 
    * Image : "illustration-voie-du-taijutsu.png"
    * Taille : 4.10 cm x 10.44 cm
    * Position approwimative : à 16.27 cm du bord gauche et à 8.74 cm du haut de la page
    * Wrap options : Parallel, Contour, Allow overlap et Spacing 0.20 cm (toutes les directions)
    * Insérer un saut de colonne avant le premier rang de la voie du ninja médecin si nécessaire
 * Techniques des 5 éléments, voie de la foudre : 
    * Image : "illustration-voie-de-la-foudre.png"
    * Taille : 3.71 cm x 7.92 cm
    * Position approwimative : à 11.25 cm du bord gauche et à 4.37 cm du haut de la page
    * Wrap options : Parallel, Contour, Allow overlap et Spacing 0.20 cm (toutes les directions)
* Techniques héréditaires, voie du clan hyûga : 
    * Image : "illustration-voie-de-la-foudre.png"
    * Taille : 10.21 cm x 13.95 cm
    * Position approwimative : à 1.01 cm du bord gauche et à 14.38 cm du haut de la page
    * Wrap options : After, Contour, Allow overlap et Spacing 0.20 cm (toutes les directions)

## Génération en PDF

Ne pas génerer d'index (A cause des accents de la fonte Ferox)
