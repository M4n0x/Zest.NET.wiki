# Composants

Blazor permet tout comme VueJs une gestion des composants. Ces différents composants sont des éléments qui sont complétement indépendant de la page qui les appelle. Leur particularité réside sur le fait qu'elles n'ont pas de route `@page('url')` en début de page outre cette mention elles ont exactement le même format que les pages simples de Blazor. Quand un composant est créée il suffit de l'appeler via des balises du type <NomDuComposant/> (le nom du composant est lié au nom du fichier).

## Parameter

Il est possible de passer des paramètres aux différents composants en leur donnant des attributs supplémentaires 

```html
<NomDuComposant resource="@MyResource"/>
```

Pour que le paramètre soit fonctionnel il faut que dans le composant il soit déclaré comme tel 

```csharpposant resource="@MyResource"/>
```