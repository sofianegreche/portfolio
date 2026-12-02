# Projet 3 — Petite application de gestion de stock avec fichiers

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A — Geneva Institute of Technology
**Auteure :** Sofia Negreche
**Date :** mercredi 2 décembre 2026
**Durée du projet :** 1 semaine (PPE)

---

## 1. Contexte

Un petit commerce veut suivre son stock avec une application C# en console. Les données doivent être **sauvegardées dans un fichier**, pour qu'elles soient toujours là quand on relance le programme (persistance simple).

## 2. Objectifs pédagogiques

- Concevoir une application de gestion de stock : ajout, retrait, consultation.
- Implémenter la persistance des données dans un fichier (format choisi : **JSON**).
- Charger les données au démarrage du programme.

## 3. Choix techniques

| Élément | Choix | Pourquoi |
|---|---|---|
| Langage / plateforme | C# — .NET 10, application console | Imposé par le cours |
| Éditeur | Visual Studio Code | Déjà utilisé pour les projets précédents |
| Format de fichier | **JSON** (`stock.json`) | Lisible par un humain, intégré à .NET via `System.Text.Json` (rien à installer) |
| Type du prix | `decimal` | Évite les erreurs d'arrondi de `double` pour l'argent |
| Moment de la sauvegarde | Après **chaque** modification | Aucune donnée perdue si le programme est fermé brutalement |

### Le format JSON

Le JSON est un format **texte** qui décrit des données avec une structure simple :

- `{ }` → un objet (ici, un produit)
- `"Nom": "café"` → une paire clé : valeur (une propriété)
- `[ ]` → une liste (ici, la `List<Produit>`)

**Sérialiser** = transformer la liste C# en texte JSON (pour l'écrire dans le fichier).
**Désérialiser** = relire le texte JSON et reconstruire la liste C#.

---

## 4. Architecture du projet

```
GestionStock/
├── GestionStock.csproj
├── Produit.cs     → le modèle (ce qu'est un produit)
├── Stock.cs       → la liste + CRUD + sauvegarde + chargement
├── Program.cs     → le menu console (interface utilisateur)
└── stock.json     → le fichier de données (créé automatiquement)
```

Le menu (`Program.cs`) ne touche jamais directement au fichier : il passe toujours par la classe `Stock`. Chaque fichier a ainsi **un seul rôle**.

---

## 5. Déroulement de la journée

### 5.1 Création du projet

Commandes utilisées :

```powershell
cd C:\Users\Sofiaa\Desktop
dotnet new console -n GestionStock
code -r GestionStock
```

**Problème rencontré n°1 : accès refusé.**
J'avais ouvert une fenêtre PowerShell séparée, qui démarre dans `C:\Windows\System32`. Après `cd ..`, je me trouvais dans `C:\Windows`, un dossier système où Windows interdit de créer des fichiers.

![Erreur Access denied dans C:\Windows](https://hackmd.io/_uploads/ByhuNnpkQx.png)

**Solution :** me placer d'abord sur le Bureau (`cd C:\Users\Sofiaa\Desktop`), puis relancer la création du projet.

![Projet créé avec succès](https://hackmd.io/_uploads/SJTFEnpJXl.png)

> À retenir : j'ai aussi évité de créer le projet *dans* le dossier de mon projet bibliothèque. Sinon, `Bibliotheque.csproj` aurait compilé les fichiers des deux projets ensemble.

Le projet s'ouvre dans VS Code (.NET 10). J'ai fait confiance au dossier (« Trust ») pour sortir du *Restricted Mode*.

![Projet GestionStock ouvert dans VS Code](https://hackmd.io/_uploads/H1WjN3T1Qx.png)


Avant d'écrire le code, j'ai vérifié que le projet fonctionnait avec `dotnet run`, qui affiche bien `Hello, World!`.

### 5.2 Étape 1 — Modéliser la classe `Produit`

```csharp
namespace GestionStock;

public class Produit
{
    public int Id { get; set; }
    public string Nom { get; set; } = "";
    public int Quantite { get; set; }
    public decimal Prix { get; set; }

    public override string ToString() =>
        $"[{Id}] {Nom,-20} Qté : {Quantite,4}   Prix : {Prix,8:F2} CHF";
}
```

- Les propriétés sont publiques avec `{ get; set; }`, sinon le JSON ne peut ni les lire ni les remplir.
- `ToString()` sert à afficher un produit sur une ligne bien alignée.

### 5.3 Étapes 2, 3 et 4 — La classe `Stock` (CRUD, sauvegarde, chargement)

```csharp
using System.Text.Json;

namespace GestionStock;

public class Stock
{
    private List<Produit> produits = new();
    private readonly string cheminFichier;

    public Stock(string cheminFichier)
    {
        this.cheminFichier = cheminFichier;
    }

    public IReadOnlyList<Produit> Produits => produits;

    // CREATE
    public Produit Ajouter(string nom, int quantite, decimal prix)
    {
        int nouvelId = produits.Count == 0 ? 1 : produits.Max(p => p.Id) + 1;
        var produit = new Produit { Id = nouvelId, Nom = nom, Quantite = quantite, Prix = prix };
        produits.Add(produit);
        return produit;
    }

    // READ
    public Produit? Trouver(int id) => produits.FirstOrDefault(p => p.Id == id);

    // UPDATE
    public bool Entrer(int id, int quantite)
    {
        var p = Trouver(id);
        if (p == null || quantite <= 0) return false;
        p.Quantite += quantite;
        return true;
    }

    public bool Retirer(int id, int quantite)
    {
        var p = Trouver(id);
        if (p == null || quantite <= 0 || quantite > p.Quantite) return false;
        p.Quantite -= quantite;
        return true;
    }

    // DELETE
    public bool Supprimer(int id)
    {
        var p = Trouver(id);
        return p != null && produits.Remove(p);
    }

    // SAUVEGARDE
    public void Sauvegarder()
    {
        var options = new JsonSerializerOptions { WriteIndented = true };
        string json = JsonSerializer.Serialize(produits, options);
        File.WriteAllText(cheminFichier, json);
    }

    // CHARGEMENT
    public void Charger()
    {
        if (!File.Exists(cheminFichier))
        {
            produits = new();
            return;
        }

        try
        {
            string json = File.ReadAllText(cheminFichier);
            produits = JsonSerializer.Deserialize<List<Produit>>(json) ?? new();
        }
        catch (JsonException)
        {
            Console.WriteLine("⚠ Fichier de stock illisible, démarrage avec un stock vide.");
            produits = new();
        }
    }
}
```

**Points importants :**

- **Id unique** : il est calculé avec `Max + 1` et non `Count + 1`. Sinon, après une suppression, deux produits pourraient avoir le même Id.
- **Règle métier** : `Retirer` refuse un retrait supérieur au stock, donc le stock ne peut jamais devenir négatif.
- **Le chargement gère 3 cas** :
  1. le fichier n'existe pas (premier lancement) → stock vide ;
  2. le fichier est valide → la liste est reconstruite ;
  3. le fichier est corrompu → un message s'affiche et le programme ne plante pas (`try/catch`).

### 5.4 Le menu — `Program.cs`

Le programme charge le stock au démarrage, puis affiche un menu en boucle (`while` + `switch`). Après chaque ajout, entrée, retrait ou suppression, il appelle `stock.Sauvegarder()`.

Deux fonctions vérifient les saisies de l'utilisateur :
- `LireEntier` redemande tant que la saisie n'est pas un entier positif ;
- `LireDecimal` accepte `4.50` **et** `4,50` (la virgule est remplacée par un point avant la conversion).

**Problème rencontré n°2 : erreur de compilation CS1529.**

![Erreur CS1529](https://hackmd.io/_uploads/rya643617e.png)

En collant le code, l'ancienne ligne `Console.WriteLine("Hello, World!");` était restée en **ligne 1**, au-dessus des `using`.

![Cause : la ligne Hello World au-dessus des using](https://hackmd.io/_uploads/BJflHn6kQe.png)

**Règle C# :** les directives `using` doivent toujours être **en haut du fichier**, avant toute autre instruction.

**Solution :** supprimer la ligne 1 (Ctrl+Shift+K), puis enregistrer.

![Program.cs corrigé](https://hackmd.io/_uploads/SJYWHnT1Ql.png)


Après la correction, le programme compile et le menu s'affiche. Au premier lancement, il indique `0 produit(s) chargé(s)`, ce qui est normal puisque `stock.json` n'existe pas encore.

![Menu de l'application](https://hackmd.io/_uploads/H1cfr26yQx.png)


---

## 6. Tests

### 6.1 Ajout de produits

Ajout de « café » avec un prix tapé avec un point (`4.50`) :

![Ajout du café](https://hackmd.io/_uploads/HycES3TJQg.png)

Ajout de « thé » avec un prix tapé avec une virgule (`3,20`) :

![Ajout du thé](https://hackmd.io/_uploads/Byf8B2Tyml.png)

> Le prix s'affiche `4,50` car Windows est réglé en français. Dans le fichier JSON, il est enregistré avec un point, qui est le format standard du JSON.

### 6.2 Consultation du stock

![Affichage du stock](https://hackmd.io/_uploads/r1SYB3Ty7g.png)


### 6.3 Retrait de stock

Retrait de 3 cafés (10 → 7) :

![Retrait effectué](https://hackmd.io/_uploads/B162SnTJQg.png)


Retrait de 50 thés alors qu'il n'y en a que 5, ce qui doit être **refusé** :

![Retrait refusé](https://hackmd.io/_uploads/Hkn0rn6JXe.png)


### 6.4 Test de persistance (étape 5 de la consigne)

J'ai quitté le programme (`0`), puis je l'ai relancé avec `dotnet run`. Les 2 produits sont rechargés depuis le fichier :

![Redémarrage : 2 produits chargés](https://hackmd.io/_uploads/HyegI3aJ7e.png)


En affichant le stock, on voit que le café est bien à **7**. Le fichier a donc conservé les modifications, et pas seulement la liste des produits.

![Stock après redémarrage](https://hackmd.io/_uploads/H1BWL3akXe.png)


### 6.5 Tableau récapitulatif

| # | Action | Résultat attendu | Résultat obtenu |
|---|---|---|---|
| 1 | Premier lancement (pas de fichier) | « 0 produit(s) chargé(s) » | Conforme |
| 2 | Ajouter café (10, `4.50`) | Ajouté avec l'Id 1, `stock.json` créé | Conforme |
| 3 | Ajouter thé (5, `3,20`) | Ajouté avec l'Id 2, la virgule est acceptée | Conforme |
| 4 | Afficher le stock | Les 2 produits s'affichent | Conforme |
| 5 | Retirer 3 cafés | Café passe de 10 à 7 | Conforme |
| 6 | Retirer 50 thés (stock = 5) | Retrait refusé | Conforme |
| 7 | Quitter puis relancer | « 2 produit(s) chargé(s) » | Conforme |
| 8 | Afficher après redémarrage | Café = 7, thé = 5 | Conforme |

---

## 7. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `Access to the path 'C:\Windows\GestionStock' is denied` | PowerShell ouvert dans un dossier système | Aller sur le Bureau avant `dotnet new` |
| Onglet vide « GestionStock » dans VS Code | `code -r` lancé alors que le dossier n'existait pas encore | Fermer l'onglet sans enregistrer, puis ouvrir le bon dossier |
| `error CS1529` à la compilation | La ligne `Hello, World!` du modèle était restée au-dessus des `using` | Supprimer la ligne : les `using` doivent être en premier |

---

## 8. Ce que j'ai appris

- Séparer une application en **modèle** (`Produit`), **logique** (`Stock`) et **interface** (`Program`).
- Implémenter les opérations **CRUD** sur une `List<T>` avec LINQ (`FirstOrDefault`, `Max`).
- La **persistance** : sérialiser et désérialiser en JSON avec `System.Text.Json`, puis lire et écrire un fichier avec `File.ReadAllText` et `File.WriteAllText`.
- Gérer les cas d'erreur : fichier absent, fichier corrompu (`try/catch`), saisies invalides (`TryParse`).
- Lire un message d'erreur du compilateur (fichier, ligne, code d'erreur) pour trouver la cause rapidement.

## 9. Améliorations possibles

- Tester la suppression puis l'ajout (le nouvel Id doit être 3), et le comportement avec un `stock.json` corrompu.
- Afficher les produits en rupture (quantité sous un seuil).
- Calculer la valeur totale du stock : `Sum(p => p.Quantite * p.Prix)`.
- Permettre de modifier le nom ou le prix d'un produit.
- Comparer avec une sauvegarde en **CSV** : plus simple à ouvrir dans Excel, mais il faut écrire soi-même la conversion, et un `;` dans un nom casse le format.
