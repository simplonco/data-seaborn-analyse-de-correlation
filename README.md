---
title: "Seaborn - Analyse de corrélation"
description: "Découvre Seaborn, la surcouche de Matplotlib, pour visualiser tes données et analyser les corrélations."
show_toc: true
---

## Introduction

Maintenant que tu t'es entraîné à utiliser Matplotlib, je dois te faire un aveu : par défaut, ces graphiques sont moches. Oui, tu as bien lu. Donc pour corriger cela et apporter d'autres améliorations à Matplotlib, nous allons te présenter Seaborn !  
Seaborn est une **surcouche de Matplotlib**. Cela signifie que Seaborn utilise l'architecture technique de Matplotlib, mais ajoute beaucoup de raccourcis, une syntaxe plus simple, et des couleurs et un design plus jolis par défaut.

## Objectifs

- ✅ Comprendre pourquoi nous préférons Seaborn
- ✅ Visualiser les données avec Seaborn

## Pré-requis

Avoir validé les ressources suivantes :

- [Voir la ressource "Matplotlib introduction"](https://simplonco.github.io/data-matplotlib-introduction/)
- [Voir la ressource "Dataviz - Corrélations"](https://simplonco.github.io/data-dataviz-correlations/)

## Connaissances théoriques

### Eléments de syntaxe

La convention est d'importer seaborn en le renommant avec l'alias `sns`.

```python
import seaborn as sns
```

**Premier graphique**  
Tu peux ensuite créer ton premier graphique. Dans cet exemple, c'est un nuage de points. C'est assez proche de la syntaxe MatPlotLib.

```python
sns.scatterplot(x = df_weather["DATE"],
                y = df_weather["HUMIDITY_MAX_PERCENT"],
                color = 'royalblue')
plt.show()
```

Il s'agit d'une surcouche de matplotlib. Pour afficher le graphique, nous utilisons toujours la commande matplotlib `plt.show()`.
{:.alert-warning}

**Le paramètre `data`**

Une syntaxe plus élégante consiste à utiliser le paramètre `data` pour définir notre source de données (ici un DataFrame Pandas). Nous n'avons alors plus qu'à donner le nom des colonnes pour ne pas avoir à les répéter à chaque fois.

```python
sns.scatterplot(data = df_weather,
                x = "DATE",
                y = "HUMIDITY_MAX_PERCENT",
                color = 'royalblue')
plt.show()
```

![](images/scatterplot-humidite.png)

L'axe des abscisses est illisible, car les dates sont considérées comme du texte. Il serait bon de les convertir en format date. Il y aura une ressource dédiée pour cela.
{:.alert-warning}

**Le paramètre `hue`**

Le paramètre `hue` permet de faire une coloration en fonction des données. Ici nous prenons un dégradé de couleur en fonction du nombre d'heures d'ensoleillement. Plus c'est foncé, plus il y a eu d'heures d'ensoleillement. C'est donc plutôt l'été, logique...

```python
sns.scatterplot(data = df_weather,
                x = "DATE",
                y = "HUMIDITY_MAX_PERCENT",
                hue = "SUNHOUR",
                palette = sns.light_palette("seagreen", as_cmap=True))
```

![](images/scatterplot-hue-sunhour.png)

Dans ce cas, nous choisissons une palette de couleur "séquentielle", c'est-à-dire un dégradé de la même couleur. Il existe d'autres types de palettes, notamment les palettes discrètes pour les catégories, ou les palettes divergentes que nous verrons plus bas.  
Suivant les graphiques, les palettes peuvent être indiquées dans le paramètre `cmap` ou `palette`.
{:.alert-info}

**Les palettes dans Seaborn**

[https://seaborn.pydata.org/tutorial/color_palettes.html](https://seaborn.pydata.org/tutorial/color_palettes.html)
{:.alert-info}

### Matplotlib et Seaborn

Seaborn a implémenté un certain nombre de raccourcis, mais tout n'est pas disponible. Il faut parfois mélanger Seaborn et Matplotlib. Par exemple pour ajouter un titre :

```python
sns.scatterplot(data = df_weather,
                x = "DATE",
                y = "HUMIDITY_MAX_PERCENT")
plt.title("My TITLE")
plt.show()
```

![](images/scatterplot-titre.png)

Idem pour ajouter plusieurs graphiques sur la même figure, etc...

### Pairplots, heatmaps et violinplots

**Violinplot**  
Tu peux créer un violinplot avec la fonction suivante :

```python
sns.violinplot(data = df_weather,
               y = "HUMIDITY_MAX_PERCENT",
               inner = "quartile")
```

![](images/violinplot.png)

Pour comparer plusieurs distributions, tu peux ajouter un autre axe :

```python
sns.violinplot(data = df_weather,
                x = "MONTH",
                y = "HUMIDITY_MAX_PERCENT",
                inner = "quartile")
```

![](images/violinplot-par-mois.png)

**Pairplots**

Tu vas voir dans le challenge comment utiliser la fonction `pairplot`. Attention, un pairplot génère beaucoup de sous-graphiques, et par conséquent, il peut être long à calculer. Si ton dataset est trop gros, il faudra parfois travailler sur des échantillons ("samples"), des sous-parties du dataset. Un pairplot est un ensemble de nuages de points (scatterplot) de petites tailles. Quand il y a plus de 50 ou 100 points, il devient difficile de les distinguer. Et ça n'a pas un grand intérêt pour observer des corrélations.  
Afin de conserver des performances acceptables, tu peux générer un échantillon (sample) aléatoire, puis créer le pairplot à partir de ce sample. Ici, nous prenons 50 lignes aléatoires dans notre dataset.

```python
df.sample(n = 50)
```

Attention, à chaque exécution, les 50 lignes seront différentes, car elles sont aléatoirement sélectionnées. Afin d'obtenir 50 lignes aléatoires, mais reproductibles pour une future exécution, tu peux utiliser le paramètre `random_state`, avec n'importe quel nombre entier. Ce paramètre crée une sélection aléatoire "reproductible".  
Tu peux aussi choisir le paramètre `frac` plutôt que `n`. Cela sélectionnera une fraction du dataset. Ici, nous sélectionnons un échantillon de 20% des lignes :

```python
df.sample(frac = 0.2, random_state = 24)
```

Si le calcul est toujours trop long, et que tu es pressé, il faut alors sélectionner moins de colonnes. En effet, chaque colonne du DataFrame nécessite de créer 2 nuages de points plus un histogramme.

**Exemples de pairplots disponibles dans seaborn**

[https://seaborn.pydata.org/generated/seaborn.pairplot.html](https://seaborn.pydata.org/generated/seaborn.pairplot.html)
{:.alert-info}

**Echantillons avec Pandas**

[https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sample.html](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sample.html)
{:.alert-info}

**Correlation heatmap**  
Tu peux créer une heatmap de corrélation avec la commande suivante :

```python
sns.heatmap(df_weather.corr(numeric_only = True))
plt.show()
```

![](images/heatmap-sequentielle.png)

Le paramètre `numeric_only = True` calcule les corrélations uniquement sur les colonnes numériques. Sans lui, les versions récentes de Pandas renvoient une erreur dès que le DataFrame contient une colonne de texte, comme `OPINION`.
{:.alert-warning}

On voit que la palette séquentielle est ici mal adaptée. Il est difficile de distinguer les colonnes peu corrélées des colonnes corrélées négativement.  
Il vaudrait mieux prendre une palette divergente (paramètre `cmap`) pour plus de lisibilité, et centrer la palette sur 0 grâce au paramètre `center`.
{:.alert-info}

Palette divergente et centrée sur 0. Il est nettement plus facile de distinguer les colonnes peu corrélées (en blanc/gris) des colonnes corrélées négativement (en rose).

![](images/heatmap-divergente.png)

La matrice de corrélation se calcule très très vite. Il n'est donc pas nécessaire de faire un échantillon (sample) du dataset.
{:.alert-info}

## Ressources

**Des centaines d'exemples de graphiques sur Seaborn et Matplotlib**

[https://python-graph-gallery.com/](https://python-graph-gallery.com/)
{:.alert-info}

**Un cheatsheet**

[https://cheatography.com/aggialavura/cheat-sheets/python-seaborn-imgs/pdf/](https://cheatography.com/aggialavura/cheat-sheets/python-seaborn-imgs/pdf/)
{:.alert-info}

## Challenge

Crée une copie de [Seaborn - Correlation analysis](https://colab.research.google.com/github/simplonco/data-seaborn-analyse-de-correlation/blob/main/challenge.ipynb).  
Il ne te reste plus qu'à accomplir toutes les missions qu'il contient.

Tu trouveras aussi toutes les missions du notebook ci-dessous. Les consignes sont en anglais.

Commence par exécuter ce code, qui charge des données météo de 2019 dans un DataFrame `df_weather` :

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd

link = "https://raw.githubusercontent.com/simplonco/data-seaborn-analyse-de-correlation/main/data/weather2019.csv"
df_weather = pd.read_csv(link)
df_weather['DATE'] = pd.to_datetime(df_weather['DATE'])
df_weather.head()
```

### Scatterplot with max and min temperatures

Create a scatterplot :

- with max (in red) and min (in blue) temperatures on the same graph
- Y-axis for temperatures
- X-axis for dates
- Include legend, readable axis ticks, and title (there is no seaborn function for that, use matplotlib syntax)

There are lots of colors to choose from here : [https://python-graph-gallery.com/100-calling-a-color-with-seaborn/](https://python-graph-gallery.com/100-calling-a-color-with-seaborn/)

```python
sns.scatterplot(x = df_weather["DATE"], y = df_weather["MAX_TEMPERATURE_C"], color = 'red')
sns.scatterplot(x = df_weather["DATE"], y = df_weather["MIN_TEMPERATURE_C"], color = 'blue')
```

Here is an example of what is expected :

![](images/sortie-attendue-scatterplot-min-max.png)

### Colorize with hue argument

Colorize with the `hue` argument, to show the criteria of the `OPINION` column. With Seaborn, you can use the `data` argument to indicate your DataFrame, syntax will be prettier. Of course, you'll add legend, readable axis ticks, and title.

Here is an example of what is expected :

![](images/sortie-attendue-hue-opinion.png)

### Correlation coefficient and heatmap

For more information : [https://www.statisticshowto.com/probability-and-statistics/correlation-coefficient-formula/](https://www.statisticshowto.com/probability-and-statistics/correlation-coefficient-formula/)

Execute this code :

```python
sns.heatmap(df_weather.corr(numeric_only = True))
plt.show()
```

What does it mean ? Could you interpret this ? Why the diagonal value is `1` ? And why there is a blank column and a blank row ?

Could you find the less correlated columns ? Be careful : the less correlated columns are those with a correlation coefficient close to 0, not -1.

Let's modify it to be more readable. Please change the palette (`cmap`) to a more beautiful one. Choose a "diverging" palette in [this page](https://seaborn.pydata.org/tutorial/color_palettes.html) and `center` it on 0. Then, please add a title of course.

Here is an example of what is expected (but you can improve colors) :

![](images/heatmap-divergente.png)

Try to interpret it : which columns are most correlated with MAX Temperature ? Positively and negatively ? Do you think it's logical ?

### Pair Plot - Colorize the opinions

Another way, and more visual way, to see correlation, is just to plot each column 2 by 2, that's a pairplot. But it's slow to compute on the whole dataset.

- Create a slice of 10 columns (including the "OPINION" column)
- Create a sample of this slice
- Draw a Pairplot on this sample, and colorize it by `OPINION`

### Linear regression

With `regplot`, you can plot a regression line. It's very simple, but here, it's not very adapted, because our 2 columns seem not correlated. But you know lots of correlated columns with MAX Temperature.

```python
sns.regplot(data = df_weather, x = 'WINDSPEED_MAX_KMH', y = 'MAX_TEMPERATURE_C')
plt.show()
```

Replace the X-axis with a positively correlated column, then plot another regplot with a negative correlation.

### More and more...

Draw 4 different charts of your choice on the same dashboard. You're an analyst, you have to be a force of proposal. Your goal here is to represent which season has the best weather.

Remember, a MatPlotLib "figure" is like a dashboard including subplots. So you have to create a MatPlotLib figure with subplots. And these subplots will be Seaborn's charts.

### Critères de réussite

- Toutes les missions sont effectuées

---

[Voir la solution](solution){:.alert-info}
