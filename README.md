# Lecteur Flash (Ruffle) — animations .swf sur tablette (iPad)

Site statique publié automatiquement sur **GitLab Pages** de la Forge
(forge.apps.education.fr) via `.gitlab-ci.yml`.

## Contenu du dépôt
- `index.html` : joue `c502_mv_liq.swf`, avec un menu vers l'autre animation
- `c501_mv_soli.html` : joue `c501_mv_soli.swf`
- `c502_mv_liq.swf`, `c501_mv_soli.swf` : les animations (550 × 400 px)
- `ruffle/` : **Ruffle v0.8.0 auto-hébergé** (build « web-selfhosted » officiel :
  `ruffle.js` + 2 fichiers `.wasm` + licences MIT/Apache-2.0) → **aucune dépendance externe**,
  le site fonctionne même si le réseau bloque les CDN (comme sur pccl.fr)
- `.gitlab-ci.yml` : publie le contenu du dépôt dans `public/` à chaque push sur la branche par défaut

## Utilisation
- Ouvrir dans **Safari sur iPad** : `https://<user>.forge.apps.education.fr/lecteur-flash-ruffle/`
  (ou `https://<groupe>.forge.apps.education.fr/lecteur-flash-ruffle/` si le projet est dans un groupe)
- Sur iPad, le son démarre au **premier toucher** de l'écran (restriction Safari iOS).

## Ajouter une nouvelle animation
1. Déposer le fichier `.swf` à la racine du dépôt.
2. Créer une page `<nom>.html` sur le modèle de `c501_mv_soli.html`
   (changer uniquement le `player.load("<nom>.swf")` et le titre).
3. Ajouter un bouton correspondant dans le menu `<nav class="menu">` de chaque page.
