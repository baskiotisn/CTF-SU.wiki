
Tout comme vous je participe aux CTFs. Et pendant la dernière semaine j'ai passé un temps peu raisonnable en vu du nombres de partiels, sur GHIDRA, dans ce guide je vais essayer de vous partager ce que j'ai appris.

## A propos

GHIDRA est un ensemble d'outils développés par la NSA dédiés à la rétro-ingénierie.

## Installation 

Il suffit de se rendre [[ici|https://ghidra-sre.org/]], télécharger l'archive et la décompresser la ou vous souhaitez l'installer.
A l’intérieur de l'archive se trouvent 2 scripts un `ghidraRun` pour lancer GHIDRA sur un système UNIX et `ghidraRun.bat` pour Windows.
GHIDRA nécessite l'installation préalable de JAVA.

## Premiers Pas 

Une fois installé servez vous du script destiné à votre OS pour lancer le programme.
Le chargement terminé il vous faudra créer un nouveau projet et importer les fichiers que vous souhaitez analyser.

Vous devez à ce stade voir apparaître une arborescence de fichiers sur la fenêtre, pour commencer l'analyse il vous suffit de double-cliquer sur le fichier de votre choix, une nouvelle fenêtre va alors se lancer et GHIDRA va vous demander si vous souhaitez procéder à l'analyse. Sélectionnez les options qui vous intéréssent, et si comme moi vous n'avez aucune idée de ce que vous êtes en train de faire laissez coché les cases par défaut.
Vous pouvez à tout moment réanalyser le fichier en vous rendant dans le menu "Analysis" et en lançant l'option "Auto Analyze".

## L'interface

GHIDRA se présente sous un ensemble de plusieurs fenêtres chacune représentant un outil, vous pouvez les arranger à votre convenance. Après l'analyse d'un fichier GHIDRA va en ouvrir un certain nombre par défaut.

Les deux fenêtres principales sont très importantes : 
 . "Listing" vous permet de voir le code assembleur ainsi que les données collectées lors de l'analyse
 . "Decompile" affiche les code décompilé dans un langage cousin du C et rends l'interprétation du code bien plus aisée

Il vous suffit de double cliquer sur n'importe quel code assembleur d'une fonction dans la fenêtre "Listing" pour que sa version décompilée soit affichée dans la fenêtre "Decompile".

## Les fonctionnalités de base

GHIDRA propose une grande diversité d'outils, ainsi que la possibilité d'installer des plugins, nous allons nous concentrer ici sur les fonctionnalités les plus basiques.

La fenêtre "Programm Tree" elle vous permet de naviguer aisément entre les différentes sections du binaire, ils vous suffit de cliquer sur les sections auxquelles vous voulez accéder pour vous rendre à la ligne associée.

Un des outil les plus utiles est la représentation du "symbole tree", qui comme son nom l'indique vous permet de naviguer dans l’arborescence des symboles que GHIDRA à réussi à identifier, lors de l'analyse du fichier. Parmi ces symboles vous pouvez accéder au fonctions identifiées, par exemple lors de l’analyse d'un binaire simple vous trouverez très probablement une fonction `entry` ou `start` dans l'arborescence qui représentent les points d'entrés dans le programme, c'est toujours une bonne idée de commencer par là.
Cliquez sur un symbole que vous souhaitez étudier et le programme va vous positionner à son emplacement dans le code.

Une fonctionnalité bien pratique de GHIDRA est l'option "Rename" que vous pouvez faire apparaître en cliquand sur une fonction ou une variable dans la fenêtre "Decommpile", celà vous permettra de renommer le symbole à votre convenance, car il faut dire que les noms choisis par GHIDRA sont pour le moins... illisibles. Et j’espère que vous avez une touche "L" solide car c'est le raccourci associé à cet outil, et vous serez amenés à l'utiliser... souvent...

Parmi les outils notables il y a aussi l'outil de recherche de châines de caractères, accessible depuis le menu "Search", vous pouvez aussi lister toutes les chaînes en accédant à la fenêtre "Defined Strings" depuis le menu "Window".
On peut aussi mentionner l'outil "Bytes" accessible, toujours depuis "Window" qui vous permettra d'afficher le binaire sous forme de chiffres héxadécimaux, très pratique pour copier du code pour l'analyser hors de GHIDRA.

Enfin un outil un peu plus avancé mais que vous serez forcément amené à utiliser, la décompilation manuelle. Lors de son analyse il se peut que GHIDRA manque certaines fonctions ne les interprétants que comme des bytes lambdas du binaire, par exemple si une fonction est stockée dans la section .data et chargée dynamiquement. Vous pouvez forcer le programme à décompiler une portion du code assembleur que vous sélectionnez en cliquant-droit dessus et en choisissant l'option "Disassemble". Le raccourci de cette fonction est "D".

## Mot de la Fin 

Le guide va probablement beaucoup évoluer à mesure de mon apprentissage, si je me suis planté ou si vous avez des conseils/questions/commentaires vous pouvez me pinger @ElCrabo sur le serveur discord.