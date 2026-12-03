---
title: "Seaborn - Analyse de corrélation - Solution"
description: "Découvre Seaborn, la surcouche de Matplotlib, pour visualiser tes données et analyser les corrélations."
show_toc: true
parent: "Seaborn - Analyse de corrélation"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-seaborn-analyse-de-correlation/blob/main/challenge.ipynb). Ce n'est pas la seule possible : pour une dataviz, il y a toujours plusieurs bonnes réponses !

On part du DataFrame `df_weather` chargé au début du notebook :

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd

link = "https://raw.githubusercontent.com/simplonco/data-seaborn-analyse-de-correlation/main/data/weather2019.csv"
df_weather = pd.read_csv(link)
df_weather['DATE'] = pd.to_datetime(df_weather['DATE'])
```

## Scatterplot with max and min temperatures

> Create a scatterplot with max (in red) and min (in blue) temperatures on the same graph, temperatures on the Y-axis, dates on the X-axis. Include legend, readable axis ticks, and title.

```python
sns.scatterplot(data = df_weather, x = "DATE", y = "MAX_TEMPERATURE_C", color = 'red')
sns.scatterplot(data = df_weather, x = "DATE", y = "MIN_TEMPERATURE_C", color = 'blue')
plt.title("MIN and MAX temperatures in 2019")
plt.xlabel("Date")
plt.ylabel("Temperature (°C)")
plt.legend(["Max", "Min"])
plt.show()
```

Le titre, les noms des axes et la légende viennent de Matplotlib (`plt.title`, `plt.xlabel`, `plt.ylabel`, `plt.legend`) : Seaborn n'est qu'une surcouche.

## Colorize with hue argument

> Colorize with the `hue` argument, to show the criteria of the `OPINION` column. Add legend, readable axis ticks, and title.

```python
opinions = ["very bad", "bad", "not good not bad", "good", "very good"]

plt.figure(figsize = (10, 5))
sns.scatterplot(data = df_weather,
                x = "DATE",
                y = "MAX_TEMPERATURE_C",
                hue = "OPINION",
                hue_order = opinions,
                palette = "RdYlGn")
plt.title("MAX temperature and opinion in 2019")
plt.xlabel("Date")
plt.ylabel("Temperature (°C)")
plt.show()
```

Deux paramètres rendent le graphique plus lisible :

- `hue_order` range les opinions de la pire à la meilleure, au lieu de l'ordre d'apparition dans le fichier ;
- `palette = "RdYlGn"` est une palette divergente du rouge au vert : le mauvais temps est en rouge, le beau temps en vert.

On voit que les opinions positives se concentrent l'été, quand les températures sont les plus hautes.

## Correlation coefficient and heatmap

> Change the palette (`cmap`) to a "diverging" palette and `center` it on 0. Add a title. Which columns are most correlated with MAX Temperature ?

```python
plt.figure(figsize = (12, 10))
sns.heatmap(df_weather.corr(numeric_only = True),
            cmap = "vlag",
            center = 0)
plt.title("Correlation between weather variables")
plt.show()
```

Pour interpréter la heatmap :

- **La diagonale vaut 1** : chaque colonne est parfaitement corrélée avec elle-même.
- **La ligne et la colonne vides** sont celles de `TOTAL_SNOW_MM` : il n'a pas neigé en 2019, la colonne ne contient que des 0. Une colonne qui ne varie jamais n'a pas de coefficient de corrélation (Pandas renvoie `NaN`).
- **Les colonnes les plus corrélées positivement** avec `MAX_TEMPERATURE_C` sont les autres températures (`HEATINDEX_MAX_C`, `TEMPERATURE_NOON_C`, `TEMPERATURE_EVENING_C` : 0.98 ou plus), puis `DEWPOINT_MAX_C` (0.83) et `SUNHOUR` (0.69). C'est logique : il fait plus chaud quand il y a du soleil.
- **Les colonnes les plus corrélées négativement** sont `HUMIDITY_MAX_PERCENT` (-0.70) et `CLOUDCOVER_AVG_PERCENT` (-0.46) : les journées humides et nuageuses sont plus fraîches.
- **Les colonnes les moins corrélées** ont un coefficient proche de 0, par exemple `PRESSURE_MAX_MB` (0.00) ou `VISIBILITY_AVG_KM` (0.10).

## Pair Plot - Colorize the opinions

> Create a slice of 10 columns (including the "OPINION" column), create a sample of this slice, and draw a Pairplot on this sample, colorized by `OPINION`.

```python
df_slice = df_weather.iloc[:, -10:]
df_sample = df_slice.sample(n = 50, random_state = 1)

sns.pairplot(df_sample, hue = "OPINION", hue_order = opinions, palette = "RdYlGn")
plt.show()
```

`iloc[:, -10:]` sélectionne les 10 dernières colonnes, qui contiennent `OPINION`. Le `random_state` rend l'échantillon reproductible : tu obtiendras les mêmes 50 lignes à chaque exécution. Le pairplot n'affiche que les colonnes numériques : `OPINION` sert à colorer les points.

## Linear regression

> Replace the X-axis with a positively correlated column, then plot another regplot with a negative correlation.

D'après la heatmap, le point de rosée `DEWPOINT_MAX_C` est corrélé positivement avec la température maximale (0.83) :

```python
sns.regplot(data = df_weather, x = "DEWPOINT_MAX_C", y = "MAX_TEMPERATURE_C")
plt.title("Positive correlation")
plt.show()
```

Et l'humidité `HUMIDITY_MAX_PERCENT` est corrélée négativement (-0.70) :

```python
sns.regplot(data = df_weather, x = "HUMIDITY_MAX_PERCENT", y = "MAX_TEMPERATURE_C")
plt.title("Negative correlation")
plt.show()
```

Depuis Seaborn 0.12, les colonnes doivent être passées avec les arguments nommés `x` et `y`. L'ancienne écriture `sns.regplot('WINDSPEED_MAX_KMH', 'MAX_TEMPERATURE_C', data = df_weather)` provoque une erreur.
{:.alert-warning}

## More and more...

> Draw 4 different charts of your choice on the same dashboard. Your goal here is to represent which season has the best weather.

```python
fig, ax = plt.subplots(2, 2, figsize = (15, 12))
fig.suptitle("Which season has the best weather?", size = 20)

sns.scatterplot(data = df_weather, x = "DATE", y = "MAX_TEMPERATURE_C", color = 'red', ax = ax[0, 0])
sns.scatterplot(data = df_weather, x = "DATE", y = "MIN_TEMPERATURE_C", color = 'blue', ax = ax[0, 0])
ax[0, 0].set_title("Temperatures")
ax[0, 0].set_ylabel("Temperature (°C)")
ax[0, 0].legend(["Max", "Min"])

sns.violinplot(data = df_weather, x = "MONTH", y = "SUNHOUR", cut = 0, ax = ax[0, 1])
ax[0, 1].set_title("Hours of sunshine per month")

sns.violinplot(data = df_weather, x = "MONTH", y = "PRECIP_TOTAL_DAY_MM", cut = 0, ax = ax[1, 0])
ax[1, 0].set_title("Precipitation per month")

sns.scatterplot(data = df_weather, x = "DATE", y = "OPINION", hue = "OPINION",
                hue_order = opinions, palette = "RdYlGn", legend = False, ax = ax[1, 1])
ax[1, 1].set_title("Opinion on the weather")

plt.show()
```

Chaque graphique Seaborn est placé dans un subplot grâce au paramètre `ax`. Le paramètre `cut = 0` empêche les violons de dépasser les valeurs réelles (il ne peut pas y avoir moins de 0 mm de pluie).

Les quatre graphiques vont dans le même sens : en été, les températures sont les plus hautes, l'ensoleillement le plus long (plus de 14 heures en moyenne en juin et juillet) et les pluies les plus faibles (en juillet et août). Les trois quarts des opinions `good` ou `very good` se trouvent entre juin et septembre. La saison qui a le meilleur temps est donc l'été.
