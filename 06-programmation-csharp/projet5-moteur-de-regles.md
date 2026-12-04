# Projet 5 — Moteur de règles métier en C#

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A — Geneva Institute of Technology
**Auteure :** Sofia Negreche
**Date :** vendredi 4 décembre 2026
**Durée du projet :** 1 semaine (PPE)
**Technologies :** C# · .NET 10 · xUnit · VS Code

---

## 1. Contexte et objectif

Une entreprise veut automatiser des décisions simples à partir de règles métier. Le but du projet est de :

- concevoir une structure qui exprime les règles de façon **flexible** ;
- écrire un **moteur** qui évalue ces règles sur des données d'entrée ;
- montrer qu'on peut **ajouter une règle sans casser l'existant**.

## 2. Cas métier choisi : éligibilité à une remise

Une boutique veut calculer automatiquement la remise accordée sur une commande.

| Type | Règle | Effet |
|---|---|---|
| Bloquante | Le client a des factures impayées | Aucune remise |
| Bloquante | Montant < 50 CHF | Aucune remise |
| Remise | Client inscrit depuis ≥ 2 ans | −5 % |
| Remise | Montant ≥ 500 CHF | −10 % |
| Remise | ≥ 10 articles | −5 % |
| Remise | Client professionnel | −8 % |
| Remise | Code promo valide (`NOEL2026` = 15 %, `BIENVENUE` = 10 %) | −X % |

**Comment les résultats sont combinés :**
1. Toutes les règles sont évaluées et notées dans un journal, pour garder une trace de chaque décision.
2. Si **une seule** règle bloquante se déclenche, la commande est refusée.
3. Sinon, les remises **s'additionnent** avec un **plafond de 30 %**.
4. Si une règle plante (exception), le moteur ne s'arrête pas : la règle compte comme un blocage, car dans le doute on n'accorde pas de remise.
5. Le montant de la remise est arrondi au centime.

## 3. Conception

### Organisation du projet

```
MoteurRegles/
├── src/MoteurRegles/          → la bibliothèque (le moteur)
│   ├── Modeles/               → Client, Commande
│   ├── Regles/                → IRegle, classes de base, règles concrètes
│   └── Moteur/                → MoteurDeRegles, Decision, ConfigurationRegles
├── src/MoteurRegles.Demo/     → application console de démonstration
├── tests/MoteurRegles.Tests/  → 51 tests unitaires xUnit
└── docs/                      → extensibilité + plan de tests
```

### Principe

```
Commande ──► MoteurDeRegles ──Evaluer()──► IRegle (x N)
                   ▲                          ├─ RegleDeRemise   (−X % si …)
                   └──── ResultatRegle ◄──────├─ RegleBloquante  (refus si …)
                   ▼                          └─ RegleCodePromo  (IRegle direct)
   combine : blocage ? → cumul des remises → plafond 30 %
                   ▼
Decision (éligible, %, montant final, journal)
```

### Classes principales

| Élément | Rôle |
|---|---|
| `IRegle` | Interface commune : `Nom`, `Description`, `Evaluer(commande)` |
| `ResultatRegle` | Résultat d'une règle : `NonDeclenchee`, `Remise` ou `Blocage` |
| `RegleDeRemise` | Classe abstraite « SI condition ALORS −X % » |
| `RegleBloquante` | Classe abstraite « SI condition ALORS refus » |
| `RegleSimpleDeRemise` | Règle créée avec une lambda, sans nouvelle classe |
| `MoteurDeRegles` | Évalue toutes les règles et combine les résultats |
| `Decision` | Résultat final : éligible ou non, %, montant final, journal |
| `ConfigurationRegles` | Le **seul** endroit où on choisit les règles actives |

**Principes de conception utilisés :**
- **Interface** : le moteur ne connaît que `IRegle`, aucune règle concrète.
- **Open/Closed** : ajouter une règle = créer une classe, sans modifier le moteur.
- **Template Method** : les classes de base fixent le déroulé, la règle n'écrit que sa condition.

## 4. Implémentation

### Le contrat d'une règle

```csharp
public interface IRegle
{
    string Nom { get; }
    string Description { get; }
    ResultatRegle Evaluer(Commande commande);
}
```

### Exemple de règle concrète

```csharp
public sealed class RegleMontantEleve : RegleDeRemise
{
    public override string Nom => "Montant élevé";
    public override string Description => $"Commande d'au moins {_seuil:0.00} CHF";
    public override decimal Pourcentage => _pourcentage;

    protected override bool EstSatisfaite(Commande commande) => commande.Montant >= _seuil;
}
```

### Le cœur du moteur

```csharp
foreach (IRegle regle in _regles)
    resultats.Add(EvaluerSansPlanter(regle, commande));

if (resultats.Any(r => r.Type == TypeResultat.Blocage))
    return new Decision(commande, true, 0m, 0m, resultats);

decimal cumul = resultats.Where(r => r.Type == TypeResultat.Remise)
                         .Sum(r => r.PourcentageRemise);
decimal appliquee = Math.Min(cumul, PlafondRemise);
```

## 5. Démonstration (jeux de données)

Lancement : `dotnet run --project src/MoteurRegles.Demo`

| Cas | Situation | Résultat |
|---|---|---|
| 1 | Nouveau client, 120 CHF | Non éligible |
| 2 | Nouveau client + code `bienvenue` | −10 % → 108.00 CHF |
| 3 | Client fidèle, 650 CHF | −15 % → 552.50 CHF |
| 4 | Pro, 1800 CHF, 25 articles, `NOEL2026` | 43 % plafonné à **−30 %** → 1260.00 CHF |
| 5 | Client avec impayés | **Refusée** |
| 6 | 35 CHF + code promo | **Refusée** (montant < 50) |
| 7 | Code `PROMO2020` inconnu | Non éligible |

![Démo — cas 1 à 4](https://hackmd.io/_uploads/rJc-t3xxmx.png)

![Démo — cas 4 à 7 : plafond et blocages](https://hackmd.io/_uploads/HJWmFnlgQl.png)

On voit dans le cas 4 que le cumul de 43 % est bien limité à 30 %. Dans les cas 5 et 6, une règle bloquante suffit à refuser la remise, même si d'autres remises étaient remplies.

## 6. Tests

Lancement : `dotnet test`

| Fichier de tests | Ce qui est vérifié |
|---|---|
| `ModelesTests` | Validation des données (nom vide, montant négatif, 0 article), calcul de l'ancienneté |
| `ReglesTests` | Chaque règle seule, surtout aux **valeurs limites** (499.99 / 500, 9 / 10 articles, 49.99 / 50…) |
| `MoteurDeReglesTests` | Cumul, plafond, blocage prioritaire, arrondi au centime, ordre des règles, règle qui plante, doublons |
| `ExtensibiliteTests` | Ajout de nouvelles règles sans modifier le moteur |

![51 tests réussis](https://hackmd.io/_uploads/SJTrt3elmg.png)

**Résultat : 51 tests, 51 réussis, 0 échec.**

## 7. Extensibilité : ajouter une règle

Il y a trois façons, de la plus simple à la plus complète :

| Besoin | Méthode |
|---|---|
| Promo temporaire | Lambda avec `RegleSimpleDeRemise` (1 instruction) |
| Règle permanente | Classe qui hérite de `RegleDeRemise` ou `RegleBloquante` |
| Cas particulier | Classe qui implémente `IRegle` directement |

**Exemple : promo « décembre » ajoutée pendant l'exécution, sans toucher au moteur**

```csharp
moteur.AjouterRegle(new RegleSimpleDeRemise(
    nom: "Promo décembre",
    description: "Commande passée en décembre",
    pourcentage: 3m,
    condition: c => c.Date.Month == 12));
```

![Démo — extension avec une nouvelle règle](https://hackmd.io/_uploads/ByFwKhlgme.png)

Pour une règle permanente, il suffit de :
1. créer la classe et d'écrire sa condition ;
2. ajouter **une ligne** dans `ConfigurationRegles.cs` ;
3. écrire ses tests.

La documentation complète est dans `docs/EXTENSIBILITE.md` du projet.

## 8. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| « Le chemin d'accès n'existe pas » | Le zip décompressé crée un dossier `MoteurRegles` dans un autre dossier `MoteurRegles` | `cd MoteurRegles` pour aller dans le bon dossier |
| Framework 8.0 introuvable | Le projet visait .NET 8 alors que .NET 10 et 11 sont installés | `net8.0` remplacé par `net10.0` dans les `.csproj` |
| 0 test trouvé, fichier bloqué | Windows bloquait la DLL de tests (fichiers venant d'un téléchargement) | `Unblock-File` sur les fichiers, suppression de `bin/` et `obj/`, puis nouvelle compilation |

![Erreur : DLL de tests bloquée par Windows](https://hackmd.io/_uploads/BJmYK3xgXg.png)

## 9. Bilan

Ce projet m'a permis de :
- utiliser une **interface** et des **classes abstraites** pour séparer le moteur des règles ;
- appliquer le principe **Open/Closed** : de nouvelles règles s'ajoutent sans modifier le code existant ;
- utiliser les **lambdas** et **LINQ** (`Where`, `Sum`, `Any`) ;
- écrire des **tests unitaires xUnit** avec `[Fact]` et `[Theory]`, et tester les valeurs limites ;
- rendre le moteur **robuste** : une règle qui plante ne fait pas planter toute l'application.

**Améliorations possibles :** charger les règles depuis un fichier JSON, permettre de choisir la stratégie de combinaison (meilleure remise au lieu du cumul), gérer des règles non cumulables.

## 10. Livrables

| Livrable | Emplacement |
|---|---|
| Code source du moteur | `src/MoteurRegles/` |
| Jeu de tests | `tests/MoteurRegles.Tests/` + `docs/PLAN_DE_TESTS.md` |
| Documentation d'extensibilité | `docs/EXTENSIBILITE.md` |

---

[Retour à Programmation C#](README.md)
