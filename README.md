# MotoAtelier 3D

Prototype web pour identifier une moto, l'explorer en 3D et suivre des tutoriels d'entretien pas à pas.

> ⚠️ **Prototype pédagogique.** Couples, quantités et références sont indicatifs et non vérifiés. Consultez toujours le manuel d'atelier du constructeur. Le freinage est un organe de sécurité : au moindre doute, faites appel à un professionnel.

## Fonctionnalités

- Identification par plaque (données simulées) et choix manuel de la famille
- Modèle 3D stylisé, rotation et zoom à la souris ou au doigt
- Vue éclatée de 0 à 100 %
- Sélection des pièces au clic ou par bouton
- Quatre tutoriels avec cases à cocher (progression conservée jusqu'au rechargement)

| Plaque | Moto | Famille | Transmission |
|---|---|---|---|
| `AA-123-BB` | Yamaha MT-07 (2019) | roadster | chaîne |
| `CC-456-DD` | BMW R 1250 RT (2021) | routière | cardan |
| `EE-789-FF` | Harley-Davidson Iron 883 (2020) | custom | courroie |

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

## Brancher une vraie API de plaque (SIV)

Le SIV n'offre pas d'API publique ouverte : il faut passer par un fournisseur habilité, généralement payant.

**Ne mettez jamais la clé d'API dans `index.html`.** Passez par un proxy serverless (Cloudflare Workers, Netlify Functions…) qui garde la clé, limite le débit et ne renvoie que le nécessaire. La plaque pouvant être une donnée personnelle, prévoyez l'information des utilisateurs (RGPD).

Remplacez la recherche dans `identify()` :

```js
async function identify(plate){
  $('plate').value = plate;
  try {
    const res = await fetch(`https://VOTRE-PROXY.example/plaque/${encodeURIComponent(plate)}`);
    if (!res.ok) throw new Error(res.status);
    const { name, family } = await res.json(); // family : roadster | routiere | custom
    load(family, { name });
  } catch {
    $('status').textContent = 'Plaque introuvable. Utilisez le choix manuel.';
  }
}
```

Les données de `SPECS` sont classées par **famille**, ce qui ne vaut que pour les trois motos de démonstration. Avec une vraie API, indexez-les par **modèle et année**, et n'affichez aucune valeur pour un modèle inconnu.

## Remplacer les primitives par des fichiers `.glb`

1. Exportez un modèle (Blender : *File → Export → glTF 2.0*) dont les objets de premier niveau s'appellent `front`, `brake`, `rear`, `drive`, `bars`, `tank`, `engine`, `frame`. Respectez l'orientation : avant vers +X, haut vers +Y, sol à Y = 0.
2. Placez-le dans `models/roadster.glb`.
3. Chargez-le avec `GLTFLoader` :

```js
import {GLTFLoader} from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('./models/roadster.glb');
```

Dans `buildBike()`, pour chaque nom, créez le groupe avec `part(nom, x, y, z)` puis ajoutez-y l'objet `gltf.scene.getObjectByName(nom)`. Deux adaptations sont nécessaires, car un `.glb` contient des objets imbriqués :

- au clic, remontez les parents de l'objet touché jusqu'à trouver `userData.id` ;
- clonez les matériaux partagés pour que la surbrillance ne colore qu'une pièce.

## Structure

```
index.html   application complète (HTML, CSS, JavaScript)
README.md    cette documentation
```
