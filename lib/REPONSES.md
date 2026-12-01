

1.Un StatelessWidget affiche toujours la même chose, il ne change pas.
Un StatefulWidget peut changer pendant que l'app tourne, par exemple quand on appuie sur un bouton.
Exemple dans mon projet :
- StatelessWidget : LoginPage, HomePage, MyDrawer.
- StatefulWidget : AnimePage, parce que le compteur change.

2.Le nombre augmente en arrière-plan, mais l'écran ne change pas.
Sans setState, Flutter ne sait pas qu'il doit redessiner la page.

3.
Commit : je sauvegarde mon travail sur mon PC, avec un message.
Sync Changes : j'envoie cette sauvegarde sur GitHub.
Sans Sync, GitHub ne voit rien.
Réponses – TP 04

1. Pourquoi les clés de animesTest sont 'canonicalTitle' et 'episodeCount' ?

Parce que ce sont les mêmes noms que dans l'API Kitsu.
Comme ça, quand on a remplacé les données de test par les vraies données d'Internet,
on n'a pas eu besoin de changer le code de la liste.

2. Quels sont les trois cas du FutureBuilder ?

- En cours : les données ne sont pas encore arrivées, on voit un petit cercle qui tourne.
- Erreur : le téléchargement a échoué, on voit le message « Erreur de chargement ».
- Terminé : les données sont arrivées, on voit la liste des animés.

3. Que contient la mémoire ?

- Quand je suis connectée : la mémoire garde 'connecte' = true.
  Donc au prochain lancement, l'application s'ouvre directement sur l'accueil.
- Après « Déconnexion » : 'connecte' est supprimé.
  Donc l'application s'ouvre sur la page de connexion.

  test