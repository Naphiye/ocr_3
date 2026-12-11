# Rapport d'optimisation — Site Nina Carducci

## 1. Conversion des images du carrousel et de la galerie en WebP

**Ce que j'ai fait**
- J'ai converti les 12 images du carrousel (`assets/images/slider/`) et de la galerie (`assets/images/gallery/`) en WebP (qualité 80) avec sharp, dans un nouveau dossier `assets/images-webp/` qui reprend la même arborescence.
- Je les ai redimensionnées à 1920 px de large maximum pour le carrousel et à 800 px pour la galerie, sans jamais agrandir une image plus petite.
- J'ai mis à jour les 12 chemins `src` dans `index.html`.
- J'ai gardé les originaux intacts dans `assets/images/`.

**Pourquoi**
- Les originaux faisaient jusqu'à 6000 px de large et 6 Mo, alors que le carrousel s'affiche au maximum en 1920 px (`max-width` du body) et les vignettes de la galerie à environ 400 px. Le navigateur téléchargeait donc des pixels qu'il n'affichait jamais.
- Pour une photo, le WebP est nettement plus léger que le JPEG à qualité visuelle équivalente.

**Impact attendu**

| | Avant | Après | Gain |
|---|---|---|---|
| Carrousel (3 images) | 8,8 Mo | 0,52 Mo | -94 % |
| Galerie (9 images) | 17,0 Mo | 0,39 Mo | -98 % |
| **Total** | **25,80 Mo** | **0,91 Mo** | **-24,90 Mo (-96,5 %)** |

- La première slide, qui est probablement l'élément LCP, passe de 1586 Ko à 212 Ko. Le LCP et le score Performance de Lighthouse devraient nettement s'améliorer.
- Les données transférées baissent beaucoup, ce qui compte surtout sur mobile et en 4G.
- Il reste à faire : `nina.png` (2,1 Mo) et `camera.png` (1,6 Mo) ne sont pas encore optimisées, et il manque `loading="lazy"`, `width`/`height` et `srcset`.

## 2. Ajout de `width`/`height` et de `loading="lazy"` sur les images

**Ce que j'ai fait**
- J'ai ajouté les attributs `width` et `height` (dimensions réelles du fichier) sur les 15 `<img>` de `index.html`.
- J'ai ajouté `loading="lazy"` sur les 11 images situées sous le premier écran : la photo « À propos » (`nina.png`), les 9 images de la galerie et `camera.png`.
- Je n'ai **pas** mis de lazy loading sur l'icône Instagram du header ni sur les 3 slides du carrousel. Elles sont visibles dès l'arrivée sur la page, et une slide en lazy ne se chargerait qu'au moment où elle apparaît, ce qui provoquerait un flash blanc pendant la transition. La première slide est en plus l'élément LCP.
- Dans `style.css`, j'ai ajouté une règle `img { height: auto; }`. Sans elle, l'attribut `height` imposerait une hauteur fixe en pixels et déformerait les images dont la largeur est réglée en CSS (carrousel en `w-100`, `.picture img` à 100 %, icône Instagram à 20 px). Les vignettes de la galerie gardent leur `height: 100%` grâce à la règle `.gallery-item`, plus spécifique.

**Pourquoi**
- Sans dimensions, le navigateur ne connaît pas le ratio d'une image avant de l'avoir téléchargée. La mise en page « saute » alors à chaque image chargée, ce qui dégrade le CLS (Cumulative Layout Shift) et déclenche l'alerte Lighthouse « Image elements do not have explicit width and height ».
- Sans lazy loading, toutes les images sont téléchargées dès l'ouverture de la page, même celles que l'utilisateur ne verra peut-être jamais.

**Impact attendu**
- Le CLS doit être proche de 0 pour les images, car l'espace est réservé avant leur chargement.
- Au premier affichage, on économise environ 4,2 Mo (galerie 0,39 Mo, `nina.png` 2,1 Mo, `camera.png` 1,6 Mo), qui ne sont plus téléchargés tant que l'utilisateur ne défile pas. Le chargement initial ne comprend plus que le carrousel (0,52 Mo) et l'icône.
- Le LCP doit s'améliorer, car la bande passante est réservée à la première slide.
- L'alerte Lighthouse « Defer offscreen images » doit disparaître.

## 3. Mesures avant / après (PageSpeed + WAVE)

**Ce que j'ai fait** : j'ai mesuré le site avec PageSpeed Insights (mobile et bureau) avant toute modification, puis après l'optimisation des images. J'ai aussi passé WAVE sur la version d'origine. Les captures sont dans `rapport/avant/` et `rapport/apres images/`.

**Pourquoi** : pour vérifier le gain réel et garder une base de comparaison pour la suite.

**Résultat**
- Performances : **66 → 91** en mobile, **61 → 95** en bureau.
- Accessibilité (68), SEO (73) et Bonnes pratiques (100) n'ont pas changé, ce qui est normal puisque seules les images ont été modifiées.
- WAVE avant : 17 erreurs (11 images sans `alt`, 3 champs sans label, pas de `<title>` ni de `lang`), 3 erreurs de contraste et un AIM Score de 4,7/10.
- L'« avant » correspond au site de base fourni par OpenClassrooms (`openclassrooms-student-center.github.io/Nina-Carducci-Dev/`) et l'« après » à ma version optimisée (`naphiye.github.io/ocr_3/`).

**Prochaine étape** : l'accessibilité et le SEO (`alt`, labels, `<title>`, `lang`, contrastes, meta description).
