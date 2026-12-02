# Projet 2 — Tri et recherche dans un jeu de données clients

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A — **Auteure :** Sofia Negreche
**Durée :** 1 semaine (PPE)

## 1. Contexte

Une entreprise souhaite trier et retrouver rapidement des clients dans une liste de plusieurs centaines (voire milliers) d'entrées. Ce projet implémente à la main des algorithmes de tri et de recherche, puis compare leurs temps d'exécution avec les méthodes natives de C#.

Objectifs :

- implémenter au moins un algorithme de tri sans méthode native ;
- implémenter une recherche linéaire et une recherche dichotomique ;
- comparer les performances avec `Array.Sort`, `List.Find` et `Array.BinarySearch` ;
- documenter et analyser les résultats.

## 2. Structure du projet

| Fichier | Rôle |
|---|---|
| `Client.cs` | Classe `Client` (numéro, nom, prénom, ville, e-mail). Le numéro client est la clé de tri et de recherche. |
| `GenerateurClients.cs` | Génère des clients fictifs avec des numéros uniques tirés au hasard (donc non triés). Graine fixe pour des mesures reproductibles. |
| `FichierClients.cs` | Import et export CSV (`Numero;Nom;Prenom;Ville;Email`), avec contrôle des lignes invalides et des doublons. |
| `AlgorithmesTri.cs` | Tri par insertion et tri fusion, écrits à la main. |
| `AlgorithmesRecherche.cs` | Recherche linéaire et recherche dichotomique, écrites à la main. |
| `ComparaisonPerformances.cs` | Mesure des temps (manuel vs natif) et génération du tableau de résultats. |
| `Program.cs` | Menu console. |

## 3. Lancement

Prérequis : SDK .NET 8.

```bash
# Menu interactif
dotnet run

# Comparaison des performances uniquement (mode Release obligatoire pour des mesures fiables)
dotnet run -c Release -- --comparaison
```

Menu :

```
1. Générer des clients
2. Importer un fichier CSV
3. Exporter les clients en CSV
4. Afficher les premiers clients
5. Trier les clients (algorithme manuel)
6. Rechercher un client par numéro
7. Lancer la comparaison des performances
0. Quitter
```

## 4. Jeu de données

Les clients sont générés à partir de listes de noms, prénoms et villes de Suisse romande. Chaque client reçoit un numéro unique à 6 chiffres (100000 à 999999), tiré au hasard : la liste de départ n'est donc pas triée. Les données peuvent être exportées en CSV puis réimportées (étape « générer ou importer » de la consigne).

Exemple de ligne CSV :

```
Numero;Nom;Prenom;Ville;Email
482913;Rochat;Léa;Nyon;lea.rochat913@exemple.ch
```

## 5. Algorithmes implémentés

### Tri par insertion — O(n²)

On parcourt le tableau de gauche à droite. Chaque client est inséré à sa place dans la partie gauche, déjà triée, en décalant vers la droite les clients dont le numéro est plus grand. Simple à écrire et efficace sur de petites listes ou des listes presque triées, mais le nombre de décalages augmente avec le carré de la taille.

### Tri fusion — O(n log n)

Principe « diviser pour régner » : on coupe le tableau en deux, on trie chaque moitié récursivement, puis on fusionne les deux moitiés triées en prenant à chaque fois le plus petit élément en tête. Le temps reste en O(n log n) quel que soit l'ordre de départ ; il faut en contrepartie un tableau temporaire de la même taille.

### Recherche linéaire — O(n)

On compare les clients un par un depuis le début. Elle fonctionne sur une liste non triée. Si le numéro n'existe pas, il faut parcourir toute la liste.

### Recherche dichotomique — O(log n)

Sur une liste triée, on compare avec le client du milieu, puis on ne garde que la moitié où le numéro peut se trouver. La zone de recherche est divisée par deux à chaque tour. Le milieu est calculé avec `gauche + (droite - gauche) / 2` pour éviter un dépassement d'entier.

### Ordre de grandeur théorique (nombre de comparaisons)

| Clients (n) | Tri insertion (≈ n²/4) | Tri fusion (≈ n·log₂n) | Recherche linéaire (pire cas) | Recherche dichotomique (pire cas) |
|---:|---:|---:|---:|---:|
| 100 | 2 500 | 664 | 100 | 7 |
| 1 000 | 250 000 | 9 966 | 1 000 | 10 |
| 10 000 | 25 000 000 | 132 877 | 10 000 | 14 |
| 100 000 | 2 500 000 000 | 1 660 964 | 100 000 | 17 |

Quand le nombre de clients est multiplié par 10, le tri par insertion fait environ 100 fois plus de comparaisons, le tri fusion un peu plus de 10 fois plus, et la recherche dichotomique seulement 3 ou 4 comparaisons de plus.

## 6. Protocole de mesure

- Chronométrage avec `System.Diagnostics.Stopwatch`, programme compilé en mode **Release**.
- **Préchauffage** : chaque méthode est exécutée une fois avant les mesures, pour que la compilation JIT ne fausse pas la première mesure.
- Toutes les méthodes travaillent sur **les mêmes données** (même graine). Chaque tri s'exécute sur une copie neuve de la liste non triée ; la copie n'est pas chronométrée.
- Chaque mesure est répétée **5 fois** et on garde la **médiane**, moins sensible qu'une moyenne aux ralentissements ponctuels du système.
- Recherches : **1 000 recherches** par mesure, dont 90 % de numéros existants et 10 % absents.
- Recherches linéaires (manuelle et `List.Find`) sur la liste non triée ; recherches dichotomiques (manuelle et `Array.BinarySearch`) sur la liste triée.
- **Vérifications** : après chaque tri, le programme contrôle que le tableau est trié ; pour les recherches, il vérifie que les quatre méthodes trouvent le même nombre de clients.
- Le tri par insertion n'est pas mesuré au-delà de 20 000 clients (temps trop long).

Les résultats sont affichés sous forme de tableau Markdown et enregistrés dans `resultats.csv`.

## 7. Résultats

Machine de test : *(processeur, RAM, système — à compléter)*

> Tableau à coller depuis la sortie de `dotnet run -c Release -- --comparaison`.
> Temps en millisecondes, médiane de 5 mesures. Recherches : temps total pour 1 000 recherches.

| Clients | Tri insertion | Tri fusion | Array.Sort | Recherche linéaire | List.Find | Recherche dichotomique | Array.BinarySearch |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 100 | | | | | | | |
| 500 | | | | | | | |
| 1000 | | | | | | | |
| 5000 | | | | | | | |
| 10000 | | | | | | | |
| 50000 | — | | | | | | |
| 100000 | — | | | | | | |

## 8. Analyse

*(À ajuster selon les chiffres obtenus.)*

**Tri par insertion vs tri fusion.** Sur une centaine de clients, les deux tris sont très rapides et l'écart est faible. Dès quelques milliers de clients, le tri par insertion devient nettement plus lent : son temps est multiplié par environ 100 quand la taille est multipliée par 10, conformément à sa complexité O(n²). Le tri fusion suit une progression proche de la taille des données.

**Tri fusion vs `Array.Sort`.** Les deux sont en O(n log n). `Array.Sort` utilise un tri introspectif (mélange de quicksort, tri par tas et tri par insertion pour les petites portions), trie sur place sans tableau temporaire et est fortement optimisé par .NET. On s'attend à ce qu'il soit plus rapide que le tri fusion manuel, mais du même ordre de grandeur.

**Recherche linéaire vs `List.Find`.** Les deux parcourent la liste élément par élément (O(n)). `List.Find` appelle un délégué (la lambda `c => c.Numero == cible`) pour chaque client, ce qui ajoute un petit coût : la boucle manuelle peut donc être aussi rapide, voire plus rapide.

**Recherche dichotomique vs `Array.BinarySearch`.** Les deux font environ log₂(n) comparaisons. Les temps sont très faibles et proches ; `Array.BinarySearch` passe par un comparateur (`IComparer`), ce qui peut le rendre légèrement plus lent que la version manuelle qui compare directement les numéros.

**Linéaire vs dichotomique.** C'est l'écart le plus important : sur 100 000 clients, une recherche linéaire peut demander jusqu'à 100 000 comparaisons, contre 17 au maximum pour la dichotomie. La dichotomie impose cependant que la liste soit triée. Si l'on ne fait qu'une seule recherche, trier puis chercher coûte plus cher qu'une simple recherche linéaire ; dès que l'on fait de nombreuses recherches sur la même liste, le tri est vite rentabilisé.

## 9. Conclusion

- Pour une liste de clients qui change peu et dans laquelle on cherche souvent : trier une fois (tri fusion ou `Array.Sort`), puis utiliser la recherche dichotomique.
- Le tri par insertion n'est adapté qu'aux petites listes ou aux listes presque triées.
- En pratique, les méthodes natives sont à privilégier : elles sont testées, optimisées et moins sources d'erreurs. Les écrire à la main permet de comprendre leur fonctionnement et leur coût, et donc de choisir la bonne méthode selon la situation.
