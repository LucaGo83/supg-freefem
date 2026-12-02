# Stabilisation SUPG pour l'advection-diffusion à fort Péclet (FreeFEM)

Comparaison de trois discrétisations éléments finis P1 du problème

$$
-\varepsilon \Delta u + \mathbf b\cdot\nabla u = f \quad \text{dans } \Omega=(0,1)^2, \qquad u = 0 \text{ sur } \partial\Omega,
$$

dans le régime à convection dominante ($|\mathbf b|/\varepsilon \gg 1$), où la solution présente une couche limite d'épaisseur $O(\varepsilon)$ en sortie.

| Méthode | Consistance | Couche limite | Ordre (solution lisse, L²) |
|---|---|---|---|
| Galerkin standard | oui | oscillations parasites dès que $\mathrm{Pe}_h > 1$ | — (instable) |
| Diffusion artificielle $\varepsilon \to \varepsilon + |\mathbf b| h/2$ | **non** | sans oscillation mais étalée sur $O(h)$ | $O(h)$ |
| SUPG | **forte** | raide, oscillations très réduites | $O(h^{3/2})$ à $O(h^2)$ |

## Paramètre de stabilisation

Péclet de maille $\mathrm{Pe}_K = |\mathbf b|\,h_K / (2\varepsilon)$ et

$$
\tau_K = \frac{h_K}{2|\mathbf b|}\left(\coth \mathrm{Pe}_K - \frac{1}{\mathrm{Pe}_K}\right),
$$

choix optimal en 1D (solution P1 exacte aux nœuds pour $\mathbf b$ et $f$ constants). Limites : $h_K/(2|\mathbf b|)$ si $\mathrm{Pe}_K \gg 1$, $h_K^2/(12\varepsilon)$ si $\mathrm{Pe}_K \ll 1$.

## Fichiers

- `supg.edp` : les trois méthodes sur le problème à couche limite ; figures (`*.eps`) et profil sur $y = 1/2$ (`profil_y05.txt`).
- `convergence.edp` : solution manufacturée $u = \sin(\pi x)\sin(\pi y)$, $\varepsilon = 10^{-6}$ ; ordres de convergence en norme L².
- `doc/memo_supg.pdf` : mémo sur la théorie (analyse 1D de Galerkin, diffusion artificielle, SUPG, GLS, CIP, Galerkin discontinu).

## Résultat

![Profil sur y = 1/2](profil_y05.png)

$\varepsilon = 10^{-3}$, maillage $50\times50$. Galerkin oscille près de la sortie (maximum 1,66 contre 1 pour la solution exacte) ; diffusion artificielle et SUPG restent sans oscillation.

**Ordres de convergence en norme L²** (`convergence.edp`, $\varepsilon = 10^{-6}$, $\mathbf b = (1, 0{,}5)$, solution lisse) :

| $h$ | Diffusion artificielle | SUPG |
|---|---|---|
| 1/20 | 0,76 | 2,02 |
| 1/40 | 0,87 | 2,00 |
| 1/80 | 0,93 | 2,00 |
| 1/160 | 0,97 | 2,00 |

La diffusion artificielle, non consistante, plafonne à l'ordre 1 ; SUPG, fortement consistant, conserve l'ordre 2 des éléments P1.

## Lancement

```bash
FreeFem++ supg.edp
FreeFem++ -nw convergence.edp
```

Paramètres modifiables en tête de `supg.edp` : `n`, `eps`, `b1`, `b2`, `f`.

## Références

- A. N. Brooks, T. J. R. Hughes, *Streamline upwind/Petrov–Galerkin formulations for convection dominated flows*, CMAME 32 (1982).
- H.-G. Roos, M. Stynes, L. Tobiska, *Robust Numerical Methods for Singularly Perturbed Differential Equations*, Springer, 2008.
- A. Ern, J.-L. Guermond, *Theory and Practice of Finite Elements*, Springer, 2004.

Auteur : Luca Gorini
