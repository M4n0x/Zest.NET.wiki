# Architecture

Un grand travail s'est orienté sur l'architecture de la solution `Zest.NET`.
Toute cette architecture est décrite au sein de cette page.

## Solution

La solution `Zest.NET` contient deux projets `C#` :

| Projet | Utilité |
| -- | -- |
| `Zest.NET.Entities` | Contient les entités, Client HTTP, Exceptions,... |
| `Zest.NET.Front` | Contient la Web Application `Blazor` (Web Assembly version) |

![fullzest](https://user-images.githubusercontent.com/19173830/117296187-0d270600-ae75-11eb-8b9e-b6f71bbe2d0e.png)

## Projet Front

Le projet `Zest.NET.Front` contient les dossiers suivants :

![zestfront](https://user-images.githubusercontent.com/19173830/117296249-2039d600-ae75-11eb-815e-b973f5f64d8c.png)

**Descriptif des dossiers**

| Dossier | Contenu |
| -- | -- |
| `Helpers` | Helpers permettat d'ajouter des propriétés au router |
| `Pages` | Pages utilisés dans l'application |
| `Properties` | Informations de déploiements |
| `Shared` | Composants Blazor réutilisés à travers plusieurs pages |
| `www` | Fichiers statiques web utilisés (CSS, JS, images,...) |

## Projet Entities

![zestentities](https://user-images.githubusercontent.com/19173830/117296211-14e6aa80-ae75-11eb-8224-736934326b8e.png)

**Descriptif des dossiers**

| Dossier | Contenu |
| -- | -- |
| `` | - |
| `` | - |
| `` | - |
| `` | - |
| `` | - |

### Repository Pattern
