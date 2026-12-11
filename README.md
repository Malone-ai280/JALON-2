README - Groupe02_Jalon2 - Projet ANSYS S4 

Sujet 2 : paroi isolee (Steady-State Thermal)

Membres : BORO Aliou Adama, HIEN Désiré, ATCHOLADI Christian

Version : ANSYS Workbench 2026 R1 Student (module Steady-State Thermal)

Fichiers :
- Groupe02_Jalon2.pdf  : rapport de jalon (2 pages)
- Groupe02_Jalon2.wbpz : archive Workbench du projet (projet complet avec resultats)
- README_Groupe02_Jalon2.txt : ce fichier

Ouverture :
1. Copier Groupe02_Jalon2.wbpz dans un dossier vide.
2. Lancer Workbench (meme version), menu Fichier > Ouvrir et choisir Groupe02_Jalon2.wbpz (le dossier Groupe02_Jalon2_files
   doit rester a cote).
   Resultat attendu : systeme A "Thermique stationnaire" avec les cellules 2 a 7 cochees en vert.
4. Double-cliquer sur la cellule Configuration (Setup, ouvre Mechanical) : corps Support et Isolant, maillage 10 mm,
   temperatures 35 C (face Support) et 25 C (face Isolant).
5. Pour recalculer, cliquer sur Resoudre (Solve) : le flux directionnel (axe X) doit valoir 16,666 W/m2 (analytique 16,667).

Donnees : Support k = 1 W/(m.K), 100 mm ; Isolant k = 0,04 W/(m.K), 20 mm ; section 100 x 100 mm.

Test d'ouverture par un autre membre depuis un dossier propre :
Fait par : HIEN Désiré et ATCHOLADI Christian le 11/12/2026   Resultat : archive restaurée, schema A complet (coches vertes), 
resultats conserves.
Messages Workbench : perte temporaire du serveur de licences (09/12 06:19) et fermeture anormale de l'editeur Geometrie 
(08/12 20:25) ; sans effet sur les resultats.

Le projet contient aussi la geometrie (Discovery) ; il n'est pas necessaire de la rouvrir.
