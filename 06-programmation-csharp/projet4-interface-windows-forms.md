# Projet 4 — Application avec interface graphique simple (Windows Forms)

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A — Geneva Institute of Technology
**Auteure :** Sofia Negreche
**Date :** vendredi 4 décembre 2026
**Durée du projet :** 1 semaine (PPE)

---

## 1. Contexte et objectif

L'application de gestion de stock réalisée au Projet 3 fonctionnait uniquement en **console**. Un utilisateur non technique doit pouvoir l'utiliser **sans passer par la console**.

L'objectif de ce projet est donc de :
- concevoir une **interface graphique simple** ;
- **relier** cette interface à la logique métier existante ;
- **gérer les erreurs de saisie** de l'utilisateur directement dans l'interface.

---

## 2. Choix de la technologie : Windows Forms

| Critère | Windows Forms | WPF |
|---|---|---|
| Création des écrans | Glisser-déposer dans le designer | Écriture en XAML |
| Prise en main | Rapide, adaptée à un premier projet | Plus longue (XAML, binding) |
| Lien bouton → code | Un événement `Click` | Événements ou commandes |
| Besoin du projet | Suffisant pour une appli de gestion simple | Plus adapté aux interfaces riches |

**Choix : Windows Forms**, parce qu'il permet de construire rapidement une interface claire. Ça laisse plus de temps pour l'essentiel du projet : le lien avec la logique métier et la validation des saisies.

**Environnement :**
- Visual Studio Community 2026, charge de travail « Développement .NET Desktop »
- .NET 10.0 (version LTS, prise en charge à long terme)
- Projet : `GestionStockGUI` (modèle « Application Windows Forms », C#)

---

## 3. Architecture : séparer l'interface et la logique

Le principe le plus important du projet : **la logique métier ne connaît pas l'interface**.

```
GestionStockGUI
├── Produit.cs               → modèle (Nom, Quantite, Prix)
├── Stock.cs                 → logique métier + sauvegarde JSON
├── Form1.cs                 → écran principal (liste + actions)
├── Form1.Designer.cs        → disposition des contrôles
├── ProduitForm.cs           → écran Ajout / Détail + validation
├── ProduitForm.Designer.cs  → disposition des contrôles
└── Program.cs               → point d'entrée (lance Form1)
```

- **`Stock.cs`** ne contient **aucun** `Console.WriteLine` ni `MessageBox`. Quand une règle n'est pas respectée, il **lance une exception** (`InvalidOperationException`, `ArgumentException`…).
- **Les formulaires** appellent les méthodes de `Stock`, **attrapent** les exceptions avec `try/catch` et les affichent à l'utilisateur.

Avantage : la même classe `Stock` pourrait être réutilisée dans une autre interface (console, WPF, web) sans être modifiée.

**Méthodes de la classe `Stock` :**

| Méthode | Rôle |
|---|---|
| `Ajouter(Produit p)` | Ajoute un nouveau produit (refuse les doublons) |
| `Entrer(nom, quantite)` | Réapprovisionne un produit |
| `Retirer(nom, quantite)` | Sort des produits (refuse si stock insuffisant) |
| `Supprimer(nom)` | Supprime un produit |
| `Sauvegarder(chemin)` / `Charger(chemin)` | Persistance dans `stock.json` |

---

## 4. Conception des écrans

### 4.1 Écran principal – `Form1` (liste)

![Écran principal](https://hackmd.io/_uploads/rJ82_-xgQx.png)

| Contrôle | Nom | Rôle |
|---|---|---|
| DataGridView | `dgvProduits` | Liste des produits (Nom, Quantité, Prix CHF) – lecture seule, sélection par ligne |
| Button | `btnAjouter` | « Nouveau produit » → ouvre l'écran d'ajout |
| Button | `btnDetail` | « Détail » → ouvre la fiche du produit sélectionné |
| Button | `btnSupprimer` | « Supprimer » → avec demande de confirmation |
| NumericUpDown | `nudQuantite` | Quantité à entrer / sortir (min 1, max 10 000) |
| Button | `btnEntrer` | « Ajouter au stock » |
| Button | `btnRetirer` | « Retirer du stock » |

### 4.2 Écran Ajout / Détail – `ProduitForm`

![Écran nouveau produit](https://hackmd.io/_uploads/Hk3AuZelme.png)

Un **seul formulaire** sert pour deux usages :
- **Ajout** : champs modifiables + boutons Valider / Annuler ;
- **Détail** : champs en **lecture seule**, bouton Valider caché, Annuler devient « Fermer ».

Ergonomie : la touche **Entrée** valide (`AcceptButton`) et **Échap** annule (`CancelButton`).

---

## 5. Lien entre les boutons et la logique métier

Chaque bouton est relié à un événement `Click`. Pour éviter de répéter le même code, une méthode `Executer` regroupe : action métier → sauvegarde → rafraîchissement de la liste → affichage de l'erreur éventuelle.

```csharp
private void Executer(Action action)
{
    try
    {
        action();                    // appel à la logique métier
        stock.Sauvegarder(Fichier);  // persistance
        RafraichirListe();           // mise à jour de la grille
    }
    catch (Exception ex)
    {
        AfficherErreur(ex.Message);  // message clair pour l'utilisateur
    }
}

private void btnRetirer_Click(object? sender, EventArgs e)
{
    var p = ExigerSelection();
    if (p == null) return;
    Executer(() => stock.Retirer(p.Nom, (int)nudQuantite.Value));
}
```

Les données sont **chargées au démarrage** et **sauvegardées après chaque modification** dans `stock.json`.

---

## 6. Validation des saisies utilisateur

La validation se fait à **deux niveaux**.

### 6.1 Dans l'interface (formats et champs vides)

Dans `ProduitForm`, un composant **`ErrorProvider`** affiche une icône rouge à côté du champ incorrect, avec le message au survol. Le formulaire reste ouvert tant que tout n'est pas correct.

| Champ | Vérification | Message |
|---|---|---|
| Nom | Non vide (`string.IsNullOrWhiteSpace`) | « Le nom est obligatoire. » |
| Quantité | Entier ≥ 0 (`int.TryParse`) | « Nombre entier positif attendu (ex : 12). » |
| Prix | Décimal ≥ 0 (`decimal.TryParse`), virgule **ou** point acceptés | « Prix invalide (ex : 4.50). » |

On utilise `TryParse` et **jamais** `Parse` : une saisie comme « abc » ne fait pas planter l'application.

Le champ quantité de l'écran principal est un **NumericUpDown** : il est impossible d'y taper autre chose qu'un nombre entre 1 et 10 000.

### 6.2 Dans la logique métier (règles du stock)

| Règle | Où | Message affiché |
|---|---|---|
| Produit déjà existant | `Stock.Ajouter` | « Le produit « café » existe déjà. » |
| Stock insuffisant | `Stock.Retirer` | « Stock insuffisant : il reste 0 « café ». » |
| Aucune ligne sélectionnée | `Form1` | « Sélectionnez d'abord un produit dans la liste. » |
| Suppression | `Form1` | Demande de confirmation Oui / Non |

---

## 7. Tests

### 7.1 Tests fonctionnels

| # | Action | Résultat attendu | Résultat obtenu |
|---|---|---|---|
| 1 | Nouveau produit « café », 10, 4.50 | Apparaît dans la liste | OK |
| 2 | Nouveau produit avec nom vide | Icône d'erreur sur Nom | OK |
| 3 | Quantité « abc » | Icône d'erreur sur Quantité | OK |
| 4 | Prix saisi « 4.50 » | Accepté, affiché 4,50 | OK |
| 5 | Ajouter à nouveau « café » | Message « existe déjà » | OK |
| 6 | Retirer plus que le stock | Message « Stock insuffisant » | OK |
| 7 | Ajouter / retirer une quantité | Quantité mise à jour | OK |
| 8 | Détail sans sélection | Message « Sélectionnez d'abord… » | OK |
| 9 | Supprimer → Non / Oui | Produit conservé / supprimé | OK |
| 10 | Fermer puis relancer l'application | Produits toujours présents | OK |

**Preuves :**

**Test 1 – Produit ajouté**
![Produit ajouté](https://hackmd.io/_uploads/HJxZKWexmx.png)

**Test 2 – Nom vide**
![Nom vide](https://hackmd.io/_uploads/Hy4MFbxg7x.png)

**Test 5 – Produit en double**
![Produit en double](https://hackmd.io/_uploads/B11Htbxg7x.png)

**Test 6 – Stock insuffisant**
![Stock insuffisant](https://hackmd.io/_uploads/BkIvYbxlme.png)

**Test 10 – Données conservées après relance**
![Données conservées après relance](https://hackmd.io/_uploads/HkK5tWllQe.png)

### 7.2 Test avec un utilisateur non technique

**Testeuse :** une amie qui n'a jamais programmé.
**Méthode :** je lui ai donné les tâches ci-dessous **sans l'aider** et j'ai observé comment elle utilisait l'application.

| Tâche demandée | Réussie sans aide ? | Observation |
|---|---|---|
| Ajouter le produit « Stylo », 50, 1.20 | Oui | Réussie seule |
| Retirer 5 stylos | Oui | Réussie seule |
| Voir le détail d'un produit | Oui | Réussie seule |
| Supprimer un produit | Oui | Réussie seule |
| Comprendre un message d'erreur | Oui | Réussie seule |

**Conclusion :** la testeuse a réalisé toutes les tâches **seule, sans aide**. L'interface est donc compréhensible pour un utilisateur non technique : boutons au nom explicite, messages d'erreur en français et icône rouge à côté du champ à corriger.

**Améliorations suite au test :** aucune correction n'a été nécessaire.

---

## 8. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Aucun modèle « Windows Forms » proposé | La charge « Développement .NET Desktop » n'était pas installée | Visual Studio Installer → Modifier → cocher la charge |
| La classe `Form1` renommée en `dgvProduits` | Nom tapé dans (Name) alors que le **formulaire** était sélectionné, pas la grille | Remplacement des fichiers + correction de `Program.cs` (`new Form1()`) |
| Erreur CS0104 « Application est une référence ambiguë » | Ligne `using static System.Net.Mime.MediaTypeNames;` ajoutée automatiquement | Suppression de cette ligne |
| Prix affiché « 4,50 » alors que saisi « 4.50 » | La grille utilise le format régional suisse | Comportement normal ; la saisie accepte les deux séparateurs |

---

## 9. Bilan

**Ce que j'ai appris :**
- utiliser le **designer Windows Forms** et la fenêtre Propriétés (`Name`, `Text`, `Anchor`…) ;
- relier des **événements** (`Click`) à des méthodes ;
- **séparer** la logique métier de l'interface, avec des exceptions pour communiquer les erreurs ;
- **valider** les saisies avec `TryParse` et `ErrorProvider` ;
- l'importance de **tester avec un vrai utilisateur** : ce qui est évident pour le développeur ne l'est pas forcément pour lui.

**Améliorations possibles :**
- recherche / filtre par nom dans la liste ;
- modification d'un produit existant (nom, prix) ;
- alerte visuelle quand un produit passe sous un seuil minimum (ligne en rouge) ;
- tri des colonnes par clic sur l'en-tête.

---

[Retour à Programmation C#](README.md)
