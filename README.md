# Projets de micro-économétrie

**Aya Moussa** · ESSAI, 3ᵉ année · Décembre 2026
Enseignante : Selma Jelassi

## Sommaire
- [Vue d'ensemble](#vue-densemble)
- [Projet 1 : données de panel](#projet-1--économétrie-des-données-de-panel)
- [Projet 2 : modèles (G)ARCH](#projet-2--modèles-garch)
- [Exécution](#exécution)
- [Références](#références)

## Vue d'ensemble

| Notebook | Question posée | Réponse courte |
|---|---|---|
| `Projet_Panel.ipynb` (A) | Qu'est-ce qui explique un salaire ? | Notamment les études, en tenant compte de qualités non observées |
| `Projet_Panel.ipynb` (B) | Une hausse du prix fait-elle moins fumer ? | Oui, mais moins que proportionnellement |
| `Projet_GARCH.ipynb` | Comment mesurer le risque du CAC 40 ? | La volatilité est persistante et monte surtout après les baisses |

---

# Projet 1 : économétrie des données de panel

Des données de panel suivent **les mêmes unités (personnes, États) pendant plusieurs années**. On peut ainsi comparer les unités entre elles et observer chacune évoluer.

## Partie A : déterminants du salaire

### But
Mesurer l'effet des caractéristiques d'un salarié sur son salaire, sachant que certaines (aptitude, motivation) ne sont pas observées.

### Données
PSID (États-Unis) : 595 personnes, 1976-1982, 4 165 observations. La variable expliquée est le logarithme du salaire.

### Méthodes et justification

| Méthode | Pourquoi l'utiliser | Limite |
|---|---|---|
| Statistiques between / within | Voir si les écarts viennent des personnes ou du temps | Descriptif seulement |
| MCO empilés (erreurs groupées) | Point de départ simple ; les erreurs groupées tiennent compte des observations répétées | Biaisé si les qualités cachées sont liées aux variables |
| Between | Isoler les différences entre personnes | Même risque de biais |
| Effets fixes (Within) | Éliminer tout ce qui est constant chez une personne | N'estime pas l'éducation, le sexe ni la couleur de peau |
| Effets aléatoires | Plus précis et estime les variables fixes | Suppose les effets individuels non liés aux variables |
| Test F et Breusch-Pagan | Vérifier que les effets individuels existent | Ne disent pas quel modèle à effets choisir |
| Test de Hausman | Choisir entre effets fixes et aléatoires | La matrice de variance peut ne pas être définie positive |
| Mundlak | Version robuste du test de Hausman | Forme supposée de la corrélation |
| Hausman-Taylor | Garder l'éducation tout en traitant sa corrélation avec les qualités cachées | Dépend du choix des variables exogènes |

### Résultats

| Élément | Résultat |
|---|---|
| Variation du salaire | 72,9 % entre personnes, 27,1 % dans le temps |
| Effets individuels | Significatifs (F = 38,25 ; LM = 3497) |
| Hausman (effets fixes / aléatoires) | Effets aléatoires rejetés (H = 2990) |
| Prime syndicale | 9,7 % en MCO, 3,3 % en effets fixes (non significative) |
| Test de Hausman-Taylor | Non rejeté (p = 0,157) |
| Coefficient de l'éducation | 0,057 (MCO), 0,100 (aléatoires), 0,138 (Hausman-Taylor) |

**Modèle retenu : Hausman-Taylor.** Il n'est pas rejeté et permet d'estimer l'effet de l'éducation (environ +14,8 % par année). Réserve : l'exogénéité du type d'emploi et de la zone de résidence reste discutable.

## Partie B : demande de cigarettes aux États-Unis

### But
Étudier le lien de long terme entre ventes de cigarettes, prix réel et revenu réel, et en déduire l'effet d'une taxe.

### Données
46 États, 1963-1992, 1 380 observations.

### Méthodes et justification

| Étape | Méthode | Pourquoi |
|---|---|---|
| Dépendance entre États | CD de Pesaran | Les chocs communs faussent les tests classiques |
| Racine unitaire (1ʳᵉ génération) | LLC, IPS, Fisher | Vérifier la stationnarité, pour éviter une régression fallacieuse |
| Racine unitaire (2ᵉ génération) | CIPS | Tient compte de la dépendance entre États |
| Cointégration | Fisher-Engle-Granger, Pedroni, Kao | Vérifier qu'une relation de long terme existe ; les hypothèses diffèrent |
| Long terme | LSDV, DOLS | DOLS corrige l'endogénéité et l'autocorrélation |
| Court terme | Modèle à correction d'erreur | Mesurer la vitesse de retour à l'équilibre |

### Résultats

| Élément | Résultat |
|---|---|
| Dépendance entre États | Forte (indépendance rejetée pour les trois variables) |
| Ordre d'intégration | I(1) pour les trois séries |
| Cointégration | Fragile : Fisher et Pedroni rejettent l'absence de cointégration, Kao non |
| Élasticité-prix de long terme | -0,70 (DOLS), -0,66 (group-mean), -0,70 (LSDV) |
| Élasticité-revenu de long terme | -0,02, non significative |
| Élasticité-prix égale à -1 ? | Rejeté (t = 10,3) : demande inélastique |
| Vitesse d'ajustement | -0,08 par an, demi-vie de 8,3 ans |
| Élasticité-prix de court terme | -0,37 |

**Interprétation :** une hausse du prix de 10 % réduit les ventes d'environ 7 % à long terme. L'ajustement est lent, ce qui est cohérent avec l'addiction.

**Limites :** dépendance restant dans les résidus, même élasticité imposée aux États, série courte (30 ans), prix des États voisins non utilisé.

---

# Projet 2 : modèles (G)ARCH

## But
Mesurer et prévoir la **volatilité** du CAC 40, c'est-à-dire l'ampleur de ses variations. Le projet ne cherche pas à prédire la hausse ou la baisse.

## Données
1 860 cours de clôture journaliers, 1991-1998.

## Méthodes et justification

| Étape | Méthode | Pourquoi |
|---|---|---|
| Transformation | Rendements logarithmiques | Les cours ne sont pas stationnaires |
| Forme de la distribution | Jarque-Bera | Vérifier la normalité |
| Stationnarité | ADF | Condition pour modéliser la série |
| Équation de moyenne | Autocorrélogramme, Ljung-Box | Savoir s'il faut une partie ARMA |
| Variance changeante | Test ARCH-LM | Justifier un modèle (G)ARCH |
| Volatilité | ARCH(1), ARCH(5) | La variance dépend des chocs passés |
| Volatilité | GARCH(1,1) | Mémoire longue avec peu de paramètres |
| Queues épaisses | Loi de Student | Les extrêmes sont plus fréquents que sous la loi normale |
| Effet de levier | GJR-GARCH | Les baisses peuvent agiter plus que les hausses |
| Comparaison | AIC, BIC, rapport de vraisemblance | Équilibrer qualité et simplicité |

## Résultats

**Diagnostic**
- Rendement moyen 0,044 % par jour, écart-type 1,10 %, aplatissement 5,39.
- Normalité rejetée (Jarque-Bera = 450,5).
- Cours non stationnaire, rendements stationnaires.
- Pas d'autocorrélation des rendements : moyenne constante.
- Effet ARCH présent aux ordres 1, 5 et 10.

**Comparaison des modèles**

| Modèle | AIC | BIC |
|---|---|---|
| ARCH(1) normal | 5619,3 | 5635,9 |
| ARCH(5) normal | 5605,1 | 5643,8 |
| GARCH(1,1) normal | 5588,4 | 5610,5 |
| GARCH(1,1) Student | 5515,0 | 5542,6 |
| **GJR-GARCH(1,1) Student** | **5498,8** | **5532,0** |

**Lecture des paramètres**
- GARCH(1,1) normal : α = 0,05, β = 0,88, persistance 0,93, volatilité annualisée 17,5 %, demi-vie d'environ 9 jours.
- Effet de levier : γ = 0,093 (p = 0,011), rapport de vraisemblance 18,17.

**Prévisions (modèle retenu)**

| Horizon | 1 jour | 5 jours | 10 jours | 20 jours |
|---|---|---|---|---|
| Volatilité journalière | 1,43 % | 1,36 % | 1,29 % | 1,21 % |

La volatilité prévue redescend vers son niveau de long terme (1,10 %).

**Limites :** paramètres supposés constants sur toute la période, prévisions non évaluées hors échantillon.

---

## Exécution

1. Ouvrir le notebook dans Jupyter ou Google Colab.
2. Choisir « Tout exécuter ».
3. Fournir le fichier Excel du projet, non inclus dans ce dépôt (`donnees_projet_Panel.xlsx` ou `donnees_projet_garch.xlsx`).

En local, le fichier doit être dans le même dossier que le notebook. Les graines aléatoires sont fixées.

**Bibliothèques :** numpy, pandas, scipy, statsmodels, linearmodels, arch, matplotlib, openpyxl.

## Références
- Hausman, J. A. (1978), *Econometrica*.
- Hausman, J. A. et Taylor, W. E. (1981), *Econometrica*.
- Mundlak, Y. (1978), *Econometrica*.
- Pesaran, M. H. (2007), *Journal of Applied Econometrics*.
- Pedroni, P. (2004), *Econometric Theory*.
- Engle, R. F. (1982), *Econometrica*.
- Bollerslev, T. (1986), *Journal of Econometrics*.
- Glosten, L. R., Jagannathan, R. et Runkle, D. E. (1993), *Journal of Finance*.
