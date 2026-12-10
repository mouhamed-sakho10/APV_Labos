# TP 5 : Arbres de décision (ID3)

**Apprentissage Supervisé (APV), S1 2026-27**
**Étudiant :** Mouhamed Sakho

---

## Exercice 1 : Construction d'un arbre de décision ID3

On veut prédire si un individu **achètera un nouvel ordinateur** à partir de son **âge** et de son **niveau de revenu**.

### Données

| # | Âge | Niveau de revenu | Achat |
|--:|:----|:-----------------|:-----:|
| 1 | Jeune | Bas | Non |
| 2 | Jeune | Bas | Non |
| 3 | Jeune | Moyen | Oui |
| 4 | Jeune | Moyen | Oui |
| 5 | Jeune | Élevé | Non |
| 6 | Moyen | Bas | Non |
| 7 | Moyen | Bas | Oui |
| 8 | Moyen | Moyen | Oui |
| 9 | Moyen | Moyen | Oui |
| 10 | Moyen | Élevé | Oui |
| 11 | Vieux | Bas | Non |
| 12 | Vieux | Bas | Non |
| 13 | Vieux | Moyen | Oui |
| 14 | Vieux | Moyen | Oui |
| 15 | Vieux | Élevé | Non |

### Méthode

L'**entropie de Shannon** mesure le désordre d'un nœud $S$ à deux classes :

$$H(S) = -p_{\text{Oui}} \log_2 p_{\text{Oui}} - p_{\text{Non}} \log_2 p_{\text{Non}}$$

- $H = 0$ : le nœud est pur (une seule classe).
- $H = 1$ : les deux classes sont à 50 / 50.
- Par convention, $0 \log_2 0 = 0$.

L'**entropie pondérée** après découpage selon un attribut $A$ est la moyenne des entropies des nœuds fils $S_v$, pondérée par leur taille :

$$H(S \mid A) = \sum_{v \in A} \frac{|S_v|}{|S|} H(S_v)$$

Le **gain d'information** est la diminution d'entropie apportée par le découpage :

$$G(S, A) = H(S) - H(S \mid A)$$

À chaque nœud, on retient l'attribut de **gain maximal**.

**Critère d'arrêt :** un nœud devient une feuille dès qu'au moins **80 %** de ses observations appartiennent à la même classe.

---

## (a) Entropie du nœud parent

On compte les classes sur les 15 observations :

| Classe | Lignes | Effectif | Proportion |
|:------:|:-------|:--------:|:----------:|
| Oui | 3, 4, 7, 8, 9, 10, 13, 14 | 8 | 8/15 ≈ 0,5333 |
| Non | 1, 2, 5, 6, 11, 12, 15 | 7 | 7/15 ≈ 0,4667 |

$$
\begin{aligned}
H(S) &= -\frac{8}{15} \log_2 \frac{8}{15} - \frac{7}{15} \log_2 \frac{7}{15} \\
     &= -0{,}5333 \times (-0{,}9069) - 0{,}4667 \times (-1{,}0995) \\
     &= 0{,}4837 + 0{,}5131
\end{aligned}
$$

$$\boxed{H(S) \approx 0{,}9968 \text{ bit}}$$

La valeur est très proche de 1 : les deux classes sont presque équilibrées, le nœud est très incertain.

Aucune classe n'atteint 80 % (la majoritaire, Oui, est à 53,3 %). **Il faut donc découper.**

---

## (b) Premier découpage pour chaque attribut

### Découpage selon l'âge

| Âge | Lignes | Oui | Non | Total | Proportion de Oui |
|:----|:-------|:---:|:---:|:-----:|:-----------------:|
| Jeune | 1 à 5 | 2 | 3 | 5 | 40 % |
| Moyen | 6 à 10 | 4 | 1 | 5 | 80 % |
| Vieux | 11 à 15 | 2 | 3 | 5 | 40 % |
| **Total** | | **8** | **7** | **15** | 53,3 % |

```text
                              Âge ?
                  [8 Oui, 7 Non | 53,3 % de Oui]
                                │
          ┌─────────────────────┼─────────────────────┐
        Jeune                 Moyen                 Vieux
          │                     │                     │
    2 Oui, 3 Non          4 Oui, 1 Non          2 Oui, 3 Non
    40 % de Oui           80 % de Oui           40 % de Oui
```

### Découpage selon le niveau de revenu

| Revenu | Lignes | Oui | Non | Total | Proportion de Oui |
|:-------|:-------|:---:|:---:|:-----:|:-----------------:|
| Bas | 1, 2, 6, 7, 11, 12 | 1 | 5 | 6 | 16,7 % |
| Moyen | 3, 4, 8, 9, 13, 14 | 6 | 0 | 6 | 100 % |
| Élevé | 5, 10, 15 | 1 | 2 | 3 | 33,3 % |
| **Total** | | **8** | **7** | **15** | 53,3 % |

```text
                             Revenu ?
                  [8 Oui, 7 Non | 53,3 % de Oui]
                                │
          ┌─────────────────────┼─────────────────────┐
         Bas                  Moyen                 Élevé
          │                     │                     │
    1 Oui, 5 Non          6 Oui, 0 Non          1 Oui, 2 Non
    16,7 % de Oui         100 % de Oui          33,3 % de Oui
```

---

## (c) Entropie de chaque nœud fils

### Découpage selon l'âge

**Jeune** (2 Oui, 3 Non) :

$$
\begin{aligned}
H(S_{\text{Jeune}}) &= -\frac{2}{5} \log_2 \frac{2}{5} - \frac{3}{5} \log_2 \frac{3}{5} \\
&= -0{,}4 \times (-1{,}3219) - 0{,}6 \times (-0{,}7370) \\
&= 0{,}5288 + 0{,}4422 = \mathbf{0{,}9710}
\end{aligned}
$$

**Moyen** (4 Oui, 1 Non) :

$$
\begin{aligned}
H(S_{\text{Moyen}}) &= -\frac{4}{5} \log_2 \frac{4}{5} - \frac{1}{5} \log_2 \frac{1}{5} \\
&= -0{,}8 \times (-0{,}3219) - 0{,}2 \times (-2{,}3219) \\
&= 0{,}2575 + 0{,}4644 = \mathbf{0{,}7219}
\end{aligned}
$$

**Vieux** (2 Oui, 3 Non) : même répartition que « Jeune », donc

$$H(S_{\text{Vieux}}) = \mathbf{0{,}9710}$$

### Découpage selon le revenu

**Bas** (1 Oui, 5 Non) :

$$
\begin{aligned}
H(S_{\text{Bas}}) &= -\frac{1}{6} \log_2 \frac{1}{6} - \frac{5}{6} \log_2 \frac{5}{6} \\
&= -0{,}1667 \times (-2{,}5850) - 0{,}8333 \times (-0{,}2630) \\
&= 0{,}4308 + 0{,}2192 = \mathbf{0{,}6500}
\end{aligned}
$$

**Moyen** (6 Oui, 0 Non) : le nœud est pur.

$$H(S_{\text{Moyen}}) = -1 \times \log_2 1 - 0 = \mathbf{0}$$

**Élevé** (1 Oui, 2 Non) :

$$
\begin{aligned}
H(S_{\text{Élevé}}) &= -\frac{1}{3} \log_2 \frac{1}{3} - \frac{2}{3} \log_2 \frac{2}{3} \\
&= -0{,}3333 \times (-1{,}5850) - 0{,}6667 \times (-0{,}5850) \\
&= 0{,}5283 + 0{,}3900 = \mathbf{0{,}9183}
\end{aligned}
$$

### Récapitulatif

| Attribut | Nœud fils | Répartition | Entropie |
|:---------|:----------|:------------|:--------:|
| Âge | Jeune | 2 Oui, 3 Non | 0,9710 |
| Âge | Moyen | 4 Oui, 1 Non | 0,7219 |
| Âge | Vieux | 2 Oui, 3 Non | 0,9710 |
| Revenu | Bas | 1 Oui, 5 Non | 0,6500 |
| Revenu | Moyen | 6 Oui, 0 Non | 0 |
| Revenu | Élevé | 1 Oui, 2 Non | 0,9183 |

---

## (d) Entropie pondérée, gain d'information et choix de la racine

### Attribut « Âge »

Chaque valeur de l'âge regroupe 5 des 15 observations.

$$
\begin{aligned}
H(S \mid \text{Âge}) &= \frac{5}{15} \times 0{,}9710 + \frac{5}{15} \times 0{,}7219 + \frac{5}{15} \times 0{,}9710 \\
&= 0{,}3237 + 0{,}2406 + 0{,}3237 \\
&\approx \mathbf{0{,}8879}
\end{aligned}
$$

$$G(S, \text{Âge}) = 0{,}9968 - 0{,}8879 \approx \mathbf{0{,}1088}$$

### Attribut « Revenu »

Les trois valeurs regroupent respectivement 6, 6 et 3 observations.

$$
\begin{aligned}
H(S \mid \text{Revenu}) &= \frac{6}{15} \times 0{,}6500 + \frac{6}{15} \times 0 + \frac{3}{15} \times 0{,}9183 \\
&= 0{,}2600 + 0 + 0{,}1837 \\
&= \mathbf{0{,}4437}
\end{aligned}
$$

$$G(S, \text{Revenu}) = 0{,}9968 - 0{,}4437 = \mathbf{0{,}5531}$$

### Comparaison

| Attribut | Entropie pondérée | Gain d'information |
|:---------|:-----------------:|:------------------:|
| Âge | 0,8879 | 0,1088 |
| **Revenu** | **0,4437** | **0,5531** |

> **L'attribut retenu à la racine est le niveau de revenu.** Il minimise l'entropie pondérée, et son gain est environ cinq fois plus grand que celui de l'âge.

---

## (e) Développement de l'arbre

On part du découpage selon le revenu et on teste le critère d'arrêt sur chacun des trois nœuds fils.

### Branche « Revenu = Bas » : 1 Oui, 5 Non

- Classe majoritaire : **Non**, avec 5/6 ≈ **83,3 %**.
- 83,3 % ≥ 80 % : le critère d'arrêt est atteint.
- **Feuille : Non.**

Le nœud n'est pas pur (la ligne 7 est un « Oui »), mais le critère à 80 % tolère cette erreur.

### Branche « Revenu = Moyen » : 6 Oui, 0 Non

- Classe majoritaire : **Oui**, avec 6/6 = **100 %**.
- 100 % ≥ 80 % : le critère d'arrêt est atteint (le nœud est pur).
- **Feuille : Oui.**

### Branche « Revenu = Élevé » : 1 Oui, 2 Non

- Classe majoritaire : **Non**, avec 2/3 ≈ **66,7 %**.
- 66,7 % < 80 % : le critère d'arrêt **n'est pas atteint**. Il faut continuer à découper.

Le revenu est déjà utilisé sur cette branche : le seul attribut restant est **l'âge**.

#### Observations du nœud

| # | Âge | Revenu | Achat |
|--:|:----|:-------|:-----:|
| 5 | Jeune | Élevé | Non |
| 10 | Moyen | Élevé | Oui |
| 15 | Vieux | Élevé | Non |

#### Entropie du nœud

$$H(S_{\text{Élevé}}) = -\frac{1}{3} \log_2 \frac{1}{3} - \frac{2}{3} \log_2 \frac{2}{3} \approx 0{,}9183$$

#### Découpage selon l'âge

| Âge | Oui | Non | Proportion de Oui | Entropie |
|:----|:---:|:---:|:-----------------:|:--------:|
| Jeune | 0 | 1 | 0 % | 0 |
| Moyen | 1 | 0 | 100 % | 0 |
| Vieux | 0 | 1 | 0 % | 0 |

#### Entropie pondérée et gain

$$H(S_{\text{Élevé}} \mid \text{Âge}) = \frac{1}{3} \times 0 + \frac{1}{3} \times 0 + \frac{1}{3} \times 0 = 0$$

$$G(S_{\text{Élevé}}, \text{Âge}) = 0{,}9183 - 0 = 0{,}9183$$

#### Critère d'arrêt sur les nouvelles feuilles

| Feuille | Répartition | Classe prédite | Pourquoi on s'arrête |
|:--------|:------------|:--------------:|:---------------------|
| Élevé et Jeune | 0 Oui, 1 Non | **Non** | 100 % de Non ≥ 80 % |
| Élevé et Moyen | 1 Oui, 0 Non | **Oui** | 100 % de Oui ≥ 80 % |
| Élevé et Vieux | 0 Oui, 1 Non | **Non** | 100 % de Non ≥ 80 % |

Toutes les branches se terminent par une feuille : **la construction est terminée.**

---

## (f) Arbre final

```text
                                 Revenu ?
                          [8 Oui, 7 Non | 15 obs.]
                                    │
          ┌─────────────────────────┼─────────────────────────┐
         Bas                      Moyen                     Élevé
          │                         │                         │
     ┌─────────┐               ┌─────────┐                  Âge ?
     │   NON   │               │   OUI   │             [1 Oui, 2 Non]
     │   5/6   │               │   6/6   │                  │
     │  83,3 % │               │  100 %  │      ┌───────────┼───────────┐
     └─────────┘               └─────────┘    Jeune       Moyen       Vieux
                                                │           │           │
                                            ┌───────┐   ┌───────┐   ┌───────┐
                                            │  NON  │   │  OUI  │   │  NON  │
                                            │  1/1  │   │  1/1  │   │  1/1  │
                                            │ 100 % │   │ 100 % │   │ 100 % │
                                            └───────┘   └───────┘   └───────┘
```

### Résumé des feuilles

| Chemin | Classe prédite | Ratio de la classe prédite |
|:-------|:--------------:|:--------------------------:|
| Revenu = Bas | Non | 5/6 (83,3 %) |
| Revenu = Moyen | Oui | 6/6 (100 %) |
| Revenu = Élevé et Âge = Jeune | Non | 1/1 (100 %) |
| Revenu = Élevé et Âge = Moyen | Oui | 1/1 (100 %) |
| Revenu = Élevé et Âge = Vieux | Non | 1/1 (100 %) |

L'arbre classe correctement 14 des 15 observations (93,3 %). La seule erreur est la ligne 7 (âge moyen, revenu bas, « Oui »), prédite « Non ».

---

## (g) Prédiction pour Elsa

Elsa est **jeune** et a un **revenu élevé**.

1. **Racine (Revenu ?)** : son revenu est élevé, on suit la branche « Élevé ».
2. **Nœud (Âge ?)** : elle est jeune, on suit la branche « Jeune ».
3. **Feuille** : Non (1/1).

> **Elsa n'achètera pas de nouvel ordinateur.**

**Limite :** cette feuille ne repose que sur **une seule observation** (la ligne 5). Le ratio de 100 % ne signifie donc pas que la prédiction est certaine : une feuille aussi petite est un signe typique de surapprentissage.
