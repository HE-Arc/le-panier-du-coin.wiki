# Design System — Le Panier du coin

Document de référence de la seconde partie du projet (revue UX/UI, issue #47).
Il décrit les tokens, les composants Blade, les règles d'accessibilité et les
écarts connus. Mis à jour à chaque passe de design.

Dernière mise à jour : 2026-12-08 (passe fondation).

## 1. Chaîne CSS

| | Avant (maquettes) | Après (fondation) |
|---|---|---|
| Génération | Tailwind Play CDN v3 (`cdn.tailwindcss.com`) | Tailwind v4 compilé par Vite |
| Tokens | `public/assets/theme.js` (`tailwind.config`) | `resources/css/app.css`, bloc `@theme` |
| Styles globaux | `public/assets/style.css` | `@layer base` de `resources/css/app.css` |
| Polices | `@import` Google Fonts dans `style.css` | idem, déplacé dans `resources/css/app.css` |
| Rendu | styles injectés en JS à chaque chargement | un fichier CSS compilé, caché |

Commandes : `npm run build` (ou `npm run dev`).
Rendu vérifié par comparaison de captures d'écran avant/après sur `/`, `/annonces`,
`/demandes`, `/connexion`, `/qui-sommes-nous`.

## 2. Tokens

### Couleurs (`resources/css/app.css`)

| Rôle | Jeton | Hex | Usage |
|---|---|---|---|
| Fond de page | `cream` | `#faf6f0` | `body` |
| Surface | `paper` | `#fffdf9` | cartes, en-tête, pied de page |
| Texte | `ink` | `#2b2622` | texte principal, ombres |
| Accent chaud | `terracotta-50…900` | `#fbf1ec` → `#5a2c1c` | boutons, liens, badge actif |
| Accent froid | `sage-50…900` | `#f1f4ef` → `#2a3428` | fonds d'icônes, états « ouvert » |

### Typographie

| Jeton | Police | Usage |
|---|---|---|
| `--font-sans` | Instrument Sans (400–700) | corps, interface |
| `--font-display` | Bricolage Grotesque (400–700, axe `opsz`) | titres (`font-display`) |

Chargement : `@import` Google Fonts (variable, `display=swap`). Le self-hosting
(Bunny Fonts via `laravel-vite-plugin/fonts`) est tenté puis abandonné :
le plugin ne supporte pas l'axe `opsz` de Bricolage Grotesque, ce qui change
la chasse des grands titres. À reprendre si le support d'axes est ajouté.

### Ombres

| Jeton | Valeur |
|---|---|
| `--shadow-soft` | `0 1px 2px rgba(43,38,34,.04), 0 10px 30px -18px rgba(43,38,34,.35)` |
| `--shadow-lift` | `0 2px 4px rgba(43,38,34,.05), 0 18px 40px -20px rgba(43,38,34,.45)` |

### Règles globales (`@layer base`)

- `html { scroll-behavior: smooth }`
- `body` : fond `cream`, texte `ink`, antialiasing.
- `::selection` : fond `terracotta-100`, texte `terracotta-800`.
- Focus visible global : contour 2 px `terracotta-500`, décalé de 2 px.
- Curseur pointeur conservé sur les boutons (Tailwind v4 ne l'applique plus).

## 3. Composants Blade (`resources/views/components/ui/`)

| Composant | Rôle | Propriétés |
|---|---|---|
| `button` | bouton ou lien | `variant` primary/secondary/ghost · `size` md/sm · `type` · `href` |
| `card` | conteneur de bloc | merge `$attributes` |
| `field` | libellé + description + erreur | `label`, `name`, `help` |
| `input` / `select` / `textarea` | champs de formulaire | `name`, `value`, `placeholder`…, merge `$attributes` |
| `radio` / `checkbox` | choix | `name`, `value`, `label`, `checked` |
| `badge` | étiquette de statut | `label`, `size` md/sm/xs, couleurs par `:class` |
| `article-card` | carte d'annonces | `article`, slot `meta` (sinon footer par défaut) |
| `deletion-card` | zone de suppression | slot, titre, description optionnelle |
| `breadcrumb` | fil d'Ariane | `items`, `size` |

Non construits : `notice`, `form-errors`, `page-header`, `empty-state`,
`search-form`, `auth-card`.

## 4. Contraste (WCAG AA)

Calculés sur `cream` et `paper` (texte normal ≥ 4,5:1 ; grand texte ≥ 3:1).

| Combinaison | Ratio | Verdict |
|---|---|---|
| `ink` sur `cream` | 13,90 | OK |
| `ink/70` sur `cream` | 5,43 | OK |
| `ink/65` sur `cream` | 4,63 | OK |
| `ink/60` sur `cream` | 4,00 | grand texte uniquement |
| `ink/55` sur `cream` | 3,45 | grand texte uniquement |
| `ink/50` sur `cream` | 3,02 | grand texte uniquement |
| `ink/45` sur `cream` | 2,66 | **échec** |
| `ink/40` sur `cream` | 2,33 | **échec** |
| `paper` sur `terracotta-500` | 4,11 | **échec** (texte normal) |
| `paper` sur `terracotta-600` | 5,36 | OK |
| `terracotta-600` sur `cream` | 5,06 | OK |
| `sage-700` sur `sage-100` | 7,70 | OK |

À corriger dans la passe accessibilité : textes `ink/40…55` sous 16 px,
texte `paper` sur `terracotta-500` (boutons principaux, header).

## 5. Écarts connus de la fondation

1. **Interligne (delta visuel mesuré).** En v3, une classe `leading-*` était
   écrasée par la `line-height` des classes `text-*` responsive (`sm:text-lg`…),
   donc la majorité des `leading-relaxed` / `leading-snug` / `leading-[1.05]`
   déclarés dans les vues n'étaient pas appliqués sur desktop. En v4, les
   classes `leading-*` priment à toutes les largeurs : le corps passe de 1,5 à
   1,625 et les grands titres à `leading-[1.05]`. Mesuré : `qui-sommes-nous`
   3142 px → 3176 px de hauteur. À trancher avec la passe typographie
   (imposer des valeurs explicites plutôt que laisser l'échelle par défaut).
2. Les polices restent chargées depuis Google Fonts (voir § 2).
3. `rounded-full` vaut `calc(infinity)` au lieu de `9999px` : sans effet visuel.
4. **Survol au tactile.** Tailwind v4 n'applique plus les variantes `hover:` sur
   les appareils sans souris (`@media (hover:hover)`), là où le CDN v3 les
   appliquait au tap. 175 occurrences dans 20 fichiers. Aucun delta sur
   ordinateur ; comportement v4 conservé (évite le survol « collant » au doigt).
   Si la parité tactile est exigée : `@custom-variant hover (&:hover);` dans
   `resources/css/app.css`.
5. `focus:outline-none` (19 occurrences) : en v4 il désactive vraiment le
   contour, alors que v3 rendait un contour transparent promu en mode couleurs
   forcées. Le focus visible global `:focus-visible` du `@layer base` reste
   actif partout sauf sur ces champs.

## 6. Preuves

- `npm run build` : exit 0, `public/build/assets/app-*.css` ≈ 45 ko (8,5 ko gzip).
- `./vendor/bin/sail artisan view:cache` / `view:clear` : exit 0.
- `./vendor/bin/sail artisan test` : 26 tests, 49 assertions, exit 0.
- 47 jetons de couleur personnalisés référencés dans les vues, tous générés.
- Comparaison de styles calculés avant/après sur `/` : aucune différence de
  couleur, de bordure, d'ombre, de police ni d'espacement hors interligne.
