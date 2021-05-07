## Présentation
Radzen Blazor Components est une librairie de plus de 60 composants gratuits et open source utilisable dans des pages web Blazor.

Les composants sont implémentés en C# et utilise pleinement le framework Blazor.

## Motivation 
La raison principale qui pousse à l'utilisation d'une bibliothèque de composant est le gain de temps. En effet, au lieu de développer soi-même des composants avec des fonctionnalités avancées, par exemple un calendrier interactif comme celui implémenté dans ce projet, il suffit d'aller chercher un composant qui fait le travail et de l'intégrer à une page web. Parfois il faut effectuer quelques modifications légères mais cela reste toujours plus facile et plus rapide que de développer un composant depuis zéro.

## Ajouter Radzen
Radzen s'ajoute à la solution Visual Studio via un package Nugget. Il faut ensuite importer les namespaces spécifiques, configurer un thème et inclure un script JavaScript nécessaire pour certain composant. 

Pour utiliser les fenêtre de dialogues, les notifications ainsi que d'autres éléments spécifiques il faut encore ajouter des services à l'application.

Pour une marche à suivre détaillé, se référer à la documentation officielle de Radzen: [Get Started with Radzen](https://blazor.radzen.com/get-started)

## Radzen dans Zest.NET
Les composants Radzen employé dans Zest.NET sont les suivants :
 * Radzen Scheduler pour le calendrier
 * Radzen Button
 * Radzen Fieldset