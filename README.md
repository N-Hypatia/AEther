# AEther - Visualiseur de l'Espace-Temps de Minkowski

Un outil de visualisation interactive de l'espace-temps de Minkowski avec des représentations graphiques des cônes de lumière et des transformations de Lorentz.

## Fonctionnalités

- **Visualisation 3D** : Représentation graphique de l'espace-temps quadridimensionnel
- **Cônes de lumière** : Affichage des cônes passés et futurs
- **Transformations de Lorentz** : Simulation des effets relativistes
- **Événements spatio-temporels** : Création et visualisation d'événements dans l'espace-temps

## Structure du Projet

```
AEther/
├── Minkowski's Space-Time Visualizer/
│   └── Space-time Event.py          # Visualiseur d'événements de base
├── light-cone-plot/
│   └── src/
│       └── light_cone_plot.py       # Tracé des cônes de lumière 3D
├── 3d-light-cone-plot/
│   └── src/
│       └── light_cone_plot.py       # Alternative de visualisation 3D
└── src/                              # Module principal (à créer)
    └── lorentz.py                    # Transformations de Lorentz
```

## Installation

```bash
pip install -r requirements.txt
```

## Utilisation

### Visualisation de base

```python
from Minkowski's Space-Time Visualizer.Space_time_Event import generate_events
time, space_x, space_y = generate_events()
```

### Tracé du cône de lumière

```python
from light_cone_plot.src.light_cone_plot import plot_light_cone
plot_light_cone(t_max=10, num_points=100)
```

### Transformations de Lorentz

```python
from src.lorentz import LorentzTransformation
lt = LorentzTransformation(velocity=0.5)  # v/c = 0.5
transformed_event = lt.transform(t=1, x=0, y=0, z=0)
```

## Concepts Physiques

### Intervalle Espace-Temps

L'intervalle invariant entre deux événements est donné par :

$s^2 = c^2(t_2 - t_1)^2 - (x_2 - x_1)^2 - (y_2 - y_1)^2 - (z_2 - z_1)^2$

### Transformation de Lorentz

Les coordonnées transformées pour un observateur en mouvement à la vitesse v :

$t' = \gamma(t - \frac{vx}{c^2})$
$x' = \gamma(x - vt)$
$y' = y$
$z' = z$

où $\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$

## Demo + Checklist

- Demo interactive (GitHub Pages) : `docs/index.html` — URL publique apres activation : https://n-hypatia.github.io/AEther/
- Checklist 1 page : `docs/checklist.html`
- Si AEther vous aide, Star on GitHub : https://github.com/N-Hypatia/AEther

## Licence

MIT License - Voir le fichier LICENSE

<!-- kuro-docs:start -->
## Project snapshot â€” auto-synced

- **Version** : `0.1.0` (`.release-please-manifest.json`)
- **Stack** : Source
- **Commandes** : `pytest`
- **Docs** : [docs/README.md](docs/README.md) Â· [CHANGELOG.md](CHANGELOG.md)
- **DerniÃ¨re release** : aucun tag pour l'instant
- **Dernier changement** : docs: update README with comprehensive documentation and French translations (2026-03-09)

<!-- kuro-docs:end -->
