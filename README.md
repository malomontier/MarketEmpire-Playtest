# Market Empire

**[Ouvrir la vitrine Malo Games](https://malomontier.github.io/MarketEmpire-Playtest/)**
![Market Empire — couverture officielle de la bande-annonce](medias/couverture-market-empire.jpg)

**Malo Games · Simulation de gestion · Bêta Windows en français**

Tu reprends un supermarché abandonné. Remets le local en état, commande tes produits, garnis les rayons et accueille tes premiers clients. À terme, l’objectif est de transformer ce premier magasin en centre commercial.

**[Télécharger Market Empire 1.2 Bêta (ZIP unique)](https://drive.google.com/file/d/1TyeoZvTe49uDm_OcGE7QvjLu65aQXsBF/view?usp=sharing)** · **[Bande-annonce (1 min 12)](https://github.com/malomontier/MarketEmpire-Playtest/releases/tag/bande-annonce-20261219)** · [Voir le post de Malo sur X](https://x.com/MALO22069057/status/2134320892549501054?s=20)

## Le jeu en images

### Trouver ton magasin dans le Quartier des Halles
![La devanture du magasin éclairée, avec des clients à l’entrée](docs/media/devanture.jpg)

### Remettre le local en état
![Application de l’enduit sur un mur du local, en vue à la première personne](docs/media/renover.jpg)

### Servir tes premiers clients
![Un client présente sa carte au terminal de la caisse](docs/media/caisse.jpg)

*Plans de la bande-annonce de développement, tournée dans Unreal Engine.*

## 1.2 Bêta · 20 décembre 2026

Nouvelle cloison de la réserve, première mise en rayon, primeur, nouveaux modèles de clients et HUD Architecte. Le parcours de vente et la reprise au Jour 2 ont passé leur test. [Bilan de validation et défauts connus](docs/validation-market-empire-integre-261220-01.md).

**SHA-256 du ZIP :** `a26518023769800deb12ff99020e262a9cc7e23dd1a8c523f3ac7d65ce2c76b8`

## Télécharger et jouer
1. [Télécharge le ZIP unique 1.2 Bêta pour Windows (2,24 Go)](https://drive.google.com/file/d/1TyeoZvTe49uDm_OcGE7QvjLu65aQXsBF/view?usp=sharing).
2. Extrais le ZIP dans **un dossier vide**.
3. Lance **MarketEmpire.exe** à la racine. Pas besoin d’ouvrir Unreal Editor ni de déplacer l’exécutable.

Google Drive peut indiquer que le fichier est trop volumineux pour son analyse antivirus.

## Configuration et performances

**PC de développement et de test :** Windows 11, Intel Core i7‑12700K, GeForce RTX 3080 (10 Go), 32 Go de RAM et SSD NVMe. Jeu développé avec Unreal Engine 5.9.

Mesures du 20 décembre 2026 sur la **version intégrée de développement `MarketEmpire-Integre-261220-01`**, correspondant au ZIP 1.2 Bêta ci-dessus. DirectX 12, 1080p Épique, TSR à 100 %, Lumen actif, sans V-Sync. Parcours de test de 35 s par scène, jusqu’à dix clients en magasin.

| Profil à 1080p Épique | Rue (FPS moyens) | Magasin (FPS moyens) | Temps d’image P99 en magasin |
| --- | ---: | ---: | ---: |
| Ray tracing matériel activé | 70,6 | 50,3 | 23,8 ms |
| Ray tracing matériel désactivé | 67,4 | 47,1 | 25,2 ms |

Sur cette RTX 3080, privilégie le **ray tracing matériel en 1080p Épique** si tu veux la qualité visuelle : c’est le plus rapide des deux profils mesurés. Aucun des deux ne tient 60 FPS en magasin. Le profil sans ray tracing matériel réduit le pic de mémoire vidéo de 260 Mio en magasin (5 203 contre 5 463 Mio, toutes applications comprises). La configuration minimale reste à valider.

**Mesures complémentaires du 24 décembre 2026** (même export 1.2 Bêta, même parcours de 35 s par scène, DirectX 12 hors écran, Lumen et ray tracing matériel actifs, réglages Épiques hors échelle TSR, sans V-Sync ni résolution dynamique).

| Résolution · profil TSR | Rue (FPS moyens / 1 % bas) | Magasin (FPS moyens / 1 % bas) | Pic VRAM en magasin |
| --- | ---: | ---: | ---: |
| 1920 × 1080 · Équilibré (58,3 %) | 51,1 / 22,6 | 42,1 / 6,9 | 4 615 Mio |
| 2560 × 1440 · Qualité (66,7 %) | 43,6 / 14,0 | 47,4 / 20,8 | 5 416 Mio |

Le 1 % bas est calculé à partir de la moyenne des durées du 1 % d’images les plus lentes, convertie en FPS. Le test 1080p du 24 décembre comprend une saccade de 1,03 s en magasin ; il ne démontre pas un gain avec le TSR Équilibré. Mesures ponctuelles à des dates différentes : pas de classement de performances garanti entre les profils. Aucun profil testé n’atteint 60 FPS moyens en magasin. VRAM totale du système ; ces relevés de cadence moteur ne certifient pas les FPS affichés ni la latence.

[Consulter le bilan des 21 contrôles de l’export Intégré](docs/validation-market-empire-integre-261220-01.md)

## Quoi tester ?
- Comprends-tu quoi faire en arrivant devant le magasin, sans te faire guider ?
- Les outils de rénovation et les interactions du magasin se comportent-ils comme prévu ?
- Peux-tu quitter puis reprendre ta partie sans perdre ta progression ?

C’est une bêta, pas le jeu fini. L’équilibrage, le contenu et les performances peuvent changer. [Consulter les notes de version et les téléchargements](https://github.com/malomontier/MarketEmpire-Playtest/releases).

## Nous aider
[Signaler un bug](https://github.com/malomontier/MarketEmpire-Playtest/issues/new?template=bug.yml) · [Voir les signalements](https://github.com/malomontier/MarketEmpire-Playtest/issues)

Un retour utile : la version testée, les étapes qui déclenchent le problème et ce que tu as vu. Les signalements sont publics : masque les pseudos et autres données personnelles sur tes captures. N’envoie pas de sauvegarde ou de journal complet dans un ticket.

Ce dépôt est la vitrine de test de **Malo Games**. Le projet Unreal et le code de développement ne sont pas distribués ici.
