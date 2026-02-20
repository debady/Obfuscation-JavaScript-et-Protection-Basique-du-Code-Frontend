# README — Obfuscation JavaScript et Protection Basique du Code Frontend

## Objectif

Ce guide explique comment rendre un fichier `script.js` difficile à lire (obfuscation) et ajouter une dissuasion simple contre l’inspection du code (clic droit, Ctrl+U, F12) sur un site HTML statique.

Important :
Ces méthodes ne rendent pas le code invisible. Elles le rendent seulement moins lisible pour un utilisateur non technique.

---

## 1. Obfuscation du fichier JavaScript (méthode recommandée)

### Pourquoi obfusquer ?

* Rendre le code illisible
* Protéger la logique frontend
* Dissuader la copie directe du code
* Approche minimale utilisée en production pour les sites statiques

---

## 2. Installation de l’outil (méthode professionnelle)

Dans le dossier de ton projet :

```bash
npm install -g javascript-obfuscator
```

Ou sans installation globale :

```bash
npx javascript-obfuscator script.js --output script.min.js
```

---

## 3. Générer le fichier obfusqué

Commande à exécuter à la racine du projet :

```bash
npx javascript-obfuscator script.js --output script.min.js
```

Résultat :

* `script.js` (lisible, pour développement)
* `script.min.js` (obfusqué, pour production)

---

## 4. Modifier le HTML (étape obligatoire)

Dans `index.html`, remplacer :

```html
<script src="script.js"></script>
```

Par :

```html
<script src="script.min.js"></script>
```

Ainsi, le navigateur charge uniquement la version obfusquée.

---

## 5. Structure recommandée du projet

Exemple avec site statique :

```
index.html
style.css
script.js        (code source propre)
script.min.js    (code obfusqué)
statiques/
   xxxxxxxxxxxx.apk
```

Ne jamais supprimer le `script.js` original pour faciliter la maintenance.

---

## 6. Dissuasion contre l’inspection (optionnelle)

Ajouter ce bloc à la fin de ton `script.js` avant obfuscation :

```js
// Désactiver clic droit
document.addEventListener('contextmenu', e => e.preventDefault());

// Bloquer raccourcis de base (dissuasion uniquement)
document.addEventListener('keydown', function(e) {
  if (e.ctrlKey && (e.key === 'u' || e.key === 'U')) {
    e.preventDefault();
  }
  if (e.key === 'F12') {
    e.preventDefault();
  }
});
```

Limite technique :
Un développeur expérimenté pourra toujours accéder au code via les DevTools ou l’onglet Network.

---

## 7. Bonnes pratiques de sécurité frontend

* Ne jamais exposer de clés API dans le JavaScript
* Ne jamais mettre de logique sensible côté frontend
* Toujours garder les secrets côté serveur
* Utiliser l’obfuscation uniquement comme couche de dissuasion

---

## Conclusion

Pour un site HTML statique :

* Le code source sera toujours techniquement accessible
* L’obfuscation JavaScript est la meilleure protection minimale
* Le blocage du clic droit et des raccourcis est une dissuasion, pas une sécurité réelle
* La vraie sécurité repose sur le backend, pas sur le frontend
