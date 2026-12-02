# Compte rendu – Projet 1 : Application de gestion d'une bibliothèque

**Cours :** Algorithmique orientée C# – Concevoir et implémenter des applications
**Classe :** E1A – Bachelor IT, Geneva Institute of Technology
**Auteure :** Sofia Negreche
**Durée :** 1 semaine (PPE)
**Date :** 30.11.2026

---

## 1. Contexte

Une petite bibliothèque associative souhaite disposer d'une application console simple pour gérer ses livres et les emprunts de ses membres.

L'application doit permettre d'ajouter des livres, de les lister, de les emprunter et de les retourner, tout en gérant les cas d'erreur courants (livre déjà emprunté, livre inexistant, saisie invalide).

## 2. Objectifs pédagogiques

- Concevoir les classes principales : `Livre`, `Membre`, `Emprunt`.
- Implémenter les opérations de base : ajouter, lister, emprunter, retourner.
- Gérer les cas d'erreur simples.
- Tester le programme avec plusieurs scénarios.

## 3. Environnement de travail

| Élément | Choix |
|---|---|
| Langage | C# |
| Framework | .NET 10 (SDK 10.0.404) |
| Éditeur | Visual Studio Code + extension C# Dev Kit |
| Type d'application | Application console |
| Système | Windows (terminal PowerShell) |

Vérification de l'installation de .NET dans le dossier du projet :

![02-nouveau-dossier-dotnet-version](https://hackmd.io/_uploads/rkeb0bjJ7x.png)

Création du projet :

```powershell
dotnet new console -n Bibliotheque -o .
dotnet run
```

![03-erreur-aucun-projet-puis-creation](https://hackmd.io/_uploads/B1NQR-o1Xe.png)


![04-hello-world](https://hackmd.io/_uploads/H1DEA-j1me.png)


Fichiers du projet après la création des classes :

![05-fichiers-du-projet](https://hackmd.io/_uploads/SyjHCZiyQe.png)

## 4. Conception

### 4.1 Diagramme de classes

```mermaid
classDiagram
    class Livre {
        +int Id
        +string Titre
        +string Auteur
        +bool EstDisponible
        +ToString() string
    }
    class Membre {
        +int Id
        +string Nom
        +ToString() string
    }
    class Emprunt {
        +Livre Livre
        +Membre Membre
        +DateTime DateEmprunt
        +DateTime? DateRetour
        +bool EstEnCours
        +ToString() string
    }
    class Bibliotheque {
        -List~Livre~ livres
        -List~Membre~ membres
        -List~Emprunt~ emprunts
        -int prochainIdLivre
        +AjouterLivre(titre, auteur)
        +ListerLivres()
        +ListerMembres()
        +ListerEmprunts()
        +EmprunterLivre(idLivre, idMembre)
        +RetournerLivre(idLivre)
        -TrouverLivre(id) Livre?
        -TrouverMembre(id) Membre?
    }
    Bibliotheque "1" --> "*" Livre
    Bibliotheque "1" --> "*" Membre
    Bibliotheque "1" --> "*" Emprunt
    Emprunt --> "1" Livre
    Emprunt --> "1" Membre
```

### 4.2 Rôle de chaque classe

| Fichier | Rôle |
|---|---|
| `Livre.cs` | Représente un livre : identifiant, titre, auteur et état (disponible ou emprunté). |
| `Membre.cs` | Représente une personne inscrite à la bibliothèque. |
| `Emprunt.cs` | Relie un livre à un membre, avec la date d'emprunt et la date de retour. |
| `Bibliotheque.cs` | Contient les listes de livres, de membres et d'emprunts, ainsi que toute la logique métier. |
| `Program.cs` | Affiche le menu, lit les saisies de l'utilisateur et appelle les méthodes de la bibliothèque. |

### 4.3 Choix de conception

- **Une classe `Emprunt` séparée** : un emprunt n'est pas simplement un état du livre. Le garder comme objet à part permet de conserver un historique complet (qui a emprunté quel livre, quand, et quand il a été rendu).
- **`DateRetour` de type `DateTime?`** : la date de retour est vide (`null`) tant que le livre n'a pas été rendu. La propriété calculée `EstEnCours` s'appuie sur cette valeur.
- **Encapsulation** : les listes de la classe `Bibliotheque` sont `private`. Le programme principal ne peut pas les modifier directement et doit passer par les méthodes, qui vérifient les règles avant d'agir.
- **Identifiants automatiques** : un compteur `prochainIdLivre` attribue un Id unique à chaque nouveau livre.
- **Données de départ** : trois livres et trois membres sont créés au lancement pour faciliter les tests.

## 5. Fonctionnalités

Le programme affiche un menu en boucle jusqu'à ce que l'utilisateur choisisse de quitter :

```
========== BIBLIOTHÈQUE ==========
1. Ajouter un livre
2. Lister les livres
3. Lister les membres
4. Emprunter un livre
5. Retourner un livre
6. Voir l'historique des emprunts
0. Quitter
```

| Fonction | Fonctionnement |
|---|---|
| Ajouter un livre | Saisie du titre et de l'auteur, création du livre avec un nouvel Id, ajout à la liste. |
| Lister les livres | Affichage de chaque livre avec son état (Disponible / Emprunté). |
| Lister les membres | Affichage des membres inscrits avec leur Id. |
| Emprunter un livre | Saisie de l'Id du livre et du membre ; le livre passe à « Emprunté » et un emprunt est enregistré. |
| Retourner un livre | Saisie de l'Id du livre ; la date de retour est enregistrée et le livre redevient disponible. |
| Historique | Affichage de tous les emprunts, en cours ou terminés. |

### Liste des livres

Les trois premiers livres sont créés au démarrage ; les livres 4, 5 et 6 ont été ajoutés depuis le menu.

![06-liste-des-livres](https://hackmd.io/_uploads/Hk7wRbsyml.png)


### Liste des membres

![07-liste-des-membres](https://hackmd.io/_uploads/HkUOCZjkQg.png)


### Emprunt d'un livre

![08-emprunt-reussi](https://hackmd.io/_uploads/Hk8t0ZsJQx.png)


### Historique des emprunts

Après un premier emprunt et son retour :

![09-historique-premier-emprunt](https://hackmd.io/_uploads/Bk1jAZsyme.png)

Après un deuxième emprunt et son retour :

![10-historique-deux-emprunts](https://hackmd.io/_uploads/r18n0boJXl.png)


## 6. Algorithmes principaux

### Emprunter un livre

```
DÉBUT EmprunterLivre(idLivre, idMembre)
    livre ← TrouverLivre(idLivre)
    SI livre est vide ALORS
        Afficher "aucun livre avec cet Id" ; FIN
    SI livre n'est pas disponible ALORS
        Afficher "livre déjà emprunté" ; FIN
    membre ← TrouverMembre(idMembre)
    SI membre est vide ALORS
        Afficher "aucun membre avec cet Id" ; FIN
    livre.EstDisponible ← faux
    Ajouter un nouvel Emprunt(livre, membre) à la liste
    Afficher "Emprunt réussi"
FIN
```

### Retourner un livre

```
DÉBUT RetournerLivre(idLivre)
    livre ← TrouverLivre(idLivre)
    SI livre est vide ALORS
        Afficher "aucun livre avec cet Id" ; FIN
    empruntEnCours ← emprunt de ce livre dont la date de retour est vide
    SI empruntEnCours est vide ALORS
        Afficher "livre pas emprunté" ; FIN
    empruntEnCours.DateRetour ← maintenant
    livre.EstDisponible ← vrai
    Afficher "Retour réussi"
FIN
```

### Recherche d'un livre par Id

Recherche séquentielle : on parcourt la liste élément par élément. On renvoie le livre dès que son Id correspond, ou `null` si on arrive à la fin de la liste sans l'avoir trouvé.

## 7. Gestion des erreurs

Les méthodes suivent le principe « vérifier d'abord, agir ensuite » : chaque cas d'erreur est testé en début de méthode et l'arrête immédiatement (`return`) avant toute modification des données.

| Cas d'erreur | Traitement |
|---|---|
| Titre ou auteur vide | Message d'erreur, le livre n'est pas ajouté (`string.IsNullOrWhiteSpace`). |
| Id de livre inexistant | Message « aucun livre avec l'Id … ». |
| Livre déjà emprunté | Message « … est déjà emprunté ». |
| Id de membre inexistant | Message « aucun membre avec l'Id … ». |
| Retour d'un livre non emprunté | Message « … n'est pas emprunté ». |
| Saisie de lettres au lieu d'un nombre | `int.TryParse` détecte l'erreur, message affiché, retour au menu sans plantage. |
| Choix de menu invalide | Message « Choix invalide, recommencez ». |

L'utilisation de `int.TryParse` à la place de `int.Parse` est importante : `int.Parse("abc")` provoque une exception qui ferait planter le programme, alors que `TryParse` renvoie simplement `false`.

## 8. Tests

| # | Scénario | Résultat attendu | Résultat obtenu | Validé |
|---|---|---|---|---|
| 1 | Lister les livres | Les 3 livres de départ + les livres ajoutés | Les 6 livres s'affichent avec leur état (capture 6) | ☑ |
| 2 | Ajouter des livres (titre + auteur) | Livres ajoutés avec les Id 4, 5, 6 | Les livres apparaissent avec les Id 4, 5 et 6 (capture 6) | ☑ |
| 3 | Ajouter un livre avec un titre vide | Refus | « Erreur : le titre et l'auteur sont obligatoires. » | ☐ |
| 4 | Emprunter le livre 6 avec le membre 2 | Emprunt réussi | « Emprunt réussi : « terre » emprunté par Lucas. » (capture 8) | ☑ |
| 5 | Emprunter à nouveau le livre 1 | Refus : déjà emprunté | « Erreur : « Le Petit Prince » est déjà emprunté. » | ☐ |
| 6 | Emprunter le livre 99 | Refus : livre inexistant | « Erreur : aucun livre avec l'Id 99. » | ☐ |
| 7 | Emprunter avec le membre 99 | Refus : membre inexistant | « Erreur : aucun membre avec l'Id 99. » | ☐ |
| 8 | Taper « abc » comme Id | Refus sans plantage | « Erreur : veuillez entrer un nombre. » | ☐ |
| 9 | Retourner les livres 5 et 6 | Retour réussi, date de retour enregistrée | Les deux emprunts affichent « rendu le … » dans l'historique (capture 10) | ☑ |
| 10 | Retourner à nouveau le livre 6 | Refus : pas emprunté | « Erreur : « terre » n'est pas emprunté. » | ☐ |
| 11 | Afficher l'historique | Emprunts avec dates d'emprunt et de retour | 2 emprunts (Emma, Lucas) avec leurs dates (captures 9 et 10) | ☑ |
| 12 | Choix de menu « 9 » | Message d'erreur | « Choix invalide, recommencez. » | ☐ |

Les tests 1, 2, 4, 9 et 11 sont illustrés par les captures de la section 5.

*Captures des tests d'erreur (3, 5, 6, 7, 8, 10, 12) :*

<!-- Ajouter ici les captures des tests d'erreur -->

## 9. Difficultés rencontrées

- **Organisation du projet** : au départ, VS Code était ouvert sur un autre projet (`cartes-competences`). J'ai créé un dossier séparé pour ne pas mélanger les deux projets.

![01-ancien-projet-ouvert](https://hackmd.io/_uploads/BydRC-okXx.png)

- **Commande `dotnet run` sans projet** : la commande a renvoyé l'erreur « Il n'existe aucun projet à exécuter » parce que le projet n'avait pas encore été créé dans le dossier. Résolu avec `dotnet new console -n Bibliotheque -o .`.
- **Nom du projet** : le dossier s'appelle « projet bibliothèque » (espace et accent). J'ai utilisé l'option `-n Bibliotheque` pour donner au projet un nom sans espace ni accent, ce qui évite des problèmes en C#.
- **Variables dans le `switch`** : deux `case` déclarent une variable `idLivre`. Il a fallu entourer chaque `case` d'accolades pour séparer leur portée.

## 10. Améliorations possibles

- Ajouter et supprimer des membres depuis le menu.
- Rechercher un livre par titre ou par auteur.
- Limiter le nombre d'emprunts simultanés par membre.
- Calculer les retards à partir d'une durée d'emprunt maximale.
- Sauvegarder les données dans un fichier (JSON) pour les conserver entre deux lancements.

## 11. Conclusion

Ce projet m'a permis de passer de l'analyse d'un besoin à une application fonctionnelle : identifier les objets du problème, les traduire en classes, puis écrire les algorithmes qui les manipulent.

J'ai notamment travaillé les notions de classe, d'objet, de constructeur, de liste (`List<T>`), d'encapsulation (`private`), de valeurs pouvant être vides (`null`, `DateTime?`) et de gestion des erreurs de saisie avec `int.TryParse`.
