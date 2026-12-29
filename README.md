# README – Les opérateurs et les conditions en Python

## 1. Les opérateurs arithmétiques

Ce programme permet d'effectuer les opérations mathématiques de base.

```python
a = 15
b = 4

print(f"{a} + {b} = {a + b}")
print(f"{a} - {b} = {a - b}")
print(f"{a} * {b} = {a * b}")
print(f"{a} / {b} = {a / b}")
print(f"{a} // {b} = {a // b}")
print(f"{a} % {b} = {a % b}")
print(f"{a} ** {b} = {a ** b}")
```

## 2. Les opérateurs de comparaison

Ils permettent de comparer deux valeurs et retournent `True` ou `False`.

```python
x = 20
y = 15

print(x == y)   # False
print(x != y)   # True
print(x < y)    # False
print(x >= y)   # True
```

## 3. Les opérateurs logiques

Ils permettent de combiner plusieurs conditions.

```python
age = 22
permis = True
casier_vierge = False

peut_conduire = (age >= 18) and permis
print(peut_conduire)

peut_louer_voiture = (age >= 21) or (permis and casier_vierge)
print(peut_louer_voiture)

sanction = not casier_vierge
print(sanction)
```

## 4. Mini-projet : Calcul des réductions

### Objectif
Demander le prix d'un produit et les informations du client, appliquer les réductions selon les règles et afficher le prix final.

### Règles de réduction
- Étudiant : réduction de 10 %.
- Fidélité de 5 ans ou plus : réduction de 15 %.
- Prix supérieur à 100 € : réduction supplémentaire de 5 €.

### Code Python

```python
# mini_reduction.py

try:
    prix_initial = float(input("Prix du produit (€) : "))
except ValueError:
    print("Saisie invalide pour le prix.")
    exit(1)

statut = input("Êtes-vous étudiant ? (o/n) ").strip().lower()

try:
    fidelite = int(input("Fidélité (en années) : "))
except ValueError:
    print("Saisie invalide pour la fidélité.")
    exit(1)

reduction = 0.0

if statut == "o":
    reduction += prix_initial * 0.10

if fidelite >= 5:
    reduction += prix_initial * 0.15

if prix_initial > 100:
    reduction += 5.0

prix_final = prix_initial - reduction

if prix_final < 0:
    prix_final = 0.0

print(f"Réduction totale : {reduction:.2f} €")
print(f"Prix final : {prix_final:.2f} €")
```

## 5. Explication des principales instructions

| Instruction | Rôle |
|---|---|
| `input()` | Demander une saisie |
| `float()` | Convertir en nombre décimal |
| `int()` | Convertir en entier |
| `if` | Tester une condition |
| `and` | ET logique |
| `or` | OU logique |
| `not` | Négation logique |
| `try / except` | Gérer les erreurs |
| `print()` | Afficher un résultat |
| `:.2f` | Afficher deux chiffres après la virgule |

## Conclusion

Ce travail permet de comprendre et d'utiliser les opérateurs arithmétiques, les opérateurs de comparaison, les opérateurs logiques et les conditions en Python. Le mini-projet met en pratique ces notions à travers un calcul automatique des réductions et du prix final.
