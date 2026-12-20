# Validation Windows : Market Empire Intégré

**20 décembre 2026 · `MarketEmpire-Integre-261220-01` · Unreal Engine 5.9 · Win64 Development**

Ce rapport concerne **l’export Intégré**, distribué comme **1.2 Bêta** sur la vitrine, et non l’ancienne bêta Lot 2. Il rend compte d’une seconde passe de tests automatisés sur le jeu assemblé, sans ouvrir l’éditeur, avec des profils de sauvegarde isolés. Les tests graphiques utilisent DirectX 12. Les cadences fixes d’automatisation ne sont pas des mesures de FPS.

## Résultat : 19 contrôles réussis, 2 en échec

| Contrôle | Résultat |
| --- | --- |
| Distribution Windows | Les 44 fichiers correspondent au manifeste ; aucune sauvegarde incluse. |
| Éclairage, portes, seuil et passage | Quatre contrôles réussis : lampes, portes/seuil, plan de la réserve et passage en jeu. |
| Cloison | Quatre contrôles réussis : ossature de 122 vis, geste sur 13 passes, départ linteau et départ à droite. |
| Cartons et produits | Trois contrôles réussis : dépose de carton, lecteur de codes et rayon primeur avec pommes bio par six et tomates en barquette. |
| Interface et son | Trois contrôles réussis : Échap et reprise, HUD Architecte, chargement de la piste du menu. L’écoute de la piste n’a pas été évaluée par cette série. |
| Personnages et caisse | Deux contrôles réussis : vues de personnages et parcours de ventes. Les contrôles fins de la prise de carte par la main ont échoué aux deux cadences simulées. |
| Parcours depuis le menu | Deux contrôles réussis : première journée jusqu’aux ventes en espèces et par carte, puis rechargement du Jour 2 dans un nouveau processus. |

## Défaut connu

Lors des essais ciblés de caisse à 30 et à 60 images simulées par seconde, les ventes ont été enregistrées, mais la vérification du contact entre la main, la carte et le terminal n’a pas passé ses critères. Le journal relève une prise hors tolérance et l’absence de mesures sur certaines phases du geste. Cela ne démontre pas un échec du paiement : le parcours complet a bien encaissé les deux modes de règlement.

## Portée

Testé sur le PC de développement : Windows 11, Core i7‑12700K, RTX 3080 10 Go et 32 Go de RAM. La série ne certifie pas les performances sur d’autres PC, les visites VIP en carrière, ni 60 FPS avec 64 clients actifs. Le [relevé de performances à 1080p Épique](../README.md#configuration-et-performances) est séparé de ces tests.

[Télécharger la 1.2 Bêta (ZIP Windows)](https://drive.google.com/file/d/1TyeoZvTe49uDm_OcGE7QvjLu65aQXsBF/view?usp=sharing).
