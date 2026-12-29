# MotoAtelier 3D

Prototype web pour explorer trois motos Honda en 3D et suivre des tutoriels d'entretien pas à pas.

> ⚠️ **Prototype pédagogique.** Couples, quantités et dimensions sont indicatifs et non vérifiés. Consultez le manuel d'atelier. Pour le freinage, au moindre doute, faites appel à un professionnel.

## Fonctionnalités

| Moto | Moteur | Transmission | Frein arrière |
|---|---|---|---|
| CBF 500 (2005) | bicylindre parallèle | chaîne | disque |
| Shadow VT125C (2000) | V-twin 125 | chaîne | tambour |
| Gold Wing GL1500 | flat-six 1520 | cardan | disque couplé |

- Un modèle 3D stylisé par moto, rotation, zoom et vue éclatée
- Douze tutoriels avec cases à cocher (progression conservée jusqu'au rechargement)

## Lancer en local

Aucune installation npm ni build. Une connexion internet est nécessaire (Three.js via jsDelivr).

```bash
python3 -m http.server 8000
```

Puis ouvrez <http://localhost:8000>.

## Déployer sur GitHub Pages

1. Créez un dépôt et ajoutez `index.html` et `README.md` à la racine.
2. Ouvrez **Settings → Pages**.
3. Source : **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Après une à deux minutes, le site est disponible sur `https://<utilisateur>.github.io/<depot>/`.

## Remplacer les primitives par des fichiers `.glb`

1. Exportez un modèle (Blender : *File → Export → glTF 2.0*) dont les objets de premier niveau s'appellent `front`, `brake`, `rear`, `rearbrake`, `drive`, `bars`, `tank`, `engine`, `coolant`, `battery`, `body`, `frame`. Respectez l'orientation : avant vers +X, haut vers +Y, sol à Y = 0.
2. Placez-le dans `models/cbf.glb`.
3. Chargez-le avec `GLTFLoader` :

```js
import {GLTFLoader} from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('./models/cbf.glb');
```

Dans `buildBike()`, pour chaque nom, créez le groupe avec `part(nom, x, y, z)` puis ajoutez-y l'objet `gltf.scene.getObjectByName(nom)`. Deux adaptations sont nécessaires, car un `.glb` contient des objets imbriqués :

- au clic, remontez les parents de l'objet touché jusqu'à trouver `userData.id` ;
- clonez les matériaux partagés pour que la surbrillance ne colore qu'une pièce.

## Structure

```
index.html   application complète (HTML, CSS, JavaScript)
README.md    cette documentation
```
