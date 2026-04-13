# 🔍 Checklist SEO Complète en Français

[![SEO Rank Analyzer](https://img.shields.io/badge/Audit%20SEO%20Gratuit-seo--rank--analyzer.fr-blue)](https://seo-rank-analyzer.fr)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> **100+ points de contrôle** pour auditer un site web en 2026.
> Technique, contenu, E-E-A-T, schema markup, Core Web Vitals, GEO (Generative Engine Optimization).

Cette checklist est maintenue par l'équipe de [SEO Rank Analyzer](https://seo-rank-analyzer.fr), un outil d'audit SEO par IA en français.

---

## 📋 Table des matières

- [Crawlabilité & Indexation](#-crawlabilité--indexation)
- [Architecture & URLs](#-architecture--urls)
- [Balises HTML & Métadonnées](#-balises-html--métadonnées)
- [Contenu & E-E-A-T](#-contenu--e-e-a-t)
- [Performance & Core Web Vitals](#-performance--core-web-vitals)
- [Mobile](#-mobile)
- [Sécurité](#-sécurité)
- [Schema Markup](#-schema-markup)
- [Images & Médias](#-images--médias)
- [Liens internes & Navigation](#-liens-internes--navigation)
- [SEO International & Hreflang](#-seo-international--hreflang)
- [GEO — Generative Engine Optimization](#-geo--generative-engine-optimization)
- [SEO Local](#-seo-local)
- [Outils recommandés](#-outils-recommandés)
- [Contribuer](#-contribuer)

---

## 🕷️ Crawlabilité & Indexation

- [ ] Le fichier `robots.txt` est accessible à la racine (`/robots.txt`)
- [ ] Le `robots.txt` ne bloque pas les pages importantes
- [ ] Le `robots.txt` référence le sitemap XML
- [ ] Un sitemap XML est présent et soumis à Google Search Console
- [ ] Le sitemap ne contient que des URLs en statut 200
- [ ] Le sitemap ne dépasse pas 50 000 URLs (ou est découpé en index)
- [ ] Les pages importantes retournent un code HTTP 200
- [ ] Aucune page importante n'a de balise `noindex`
- [ ] Les redirections 301 sont en place (pas de chaînes de redirections)
- [ ] Pas de pages orphelines (toutes les pages sont accessibles par un lien interne)
- [ ] Le budget crawl n'est pas gaspillé sur des pages de faible valeur
- [ ] Les paramètres d'URL sont gérés (canonical ou robots.txt)
- [ ] Le fichier `robots.txt` autorise les crawlers IA (GPTBot, ClaudeBot, Googlebot)

## 🏗️ Architecture & URLs

- [ ] Les URLs sont courtes, lisibles et descriptives
- [ ] Les URLs utilisent des tirets (`-`) et pas des underscores (`_`)
- [ ] La structure d'URL reflète l'arborescence du site
- [ ] Pas de paramètres inutiles dans les URLs
- [ ] Une seule version de chaque URL (pas de duplicat www/non-www, http/https)
- [ ] Le trailing slash est cohérent sur tout le site
- [ ] La profondeur de page est limitée (max 3-4 clics depuis l'accueil)
- [ ] Un fil d'Ariane (breadcrumb) est présent et balisé en schema
- [ ] L'architecture en silo/cocon sémantique est respectée
- [ ] Pas de contenu dupliqué entre les pages

## 🏷️ Balises HTML & Métadonnées

- [ ] Chaque page a une balise `<title>` unique (50-60 caractères)
- [ ] Chaque page a une `meta description` unique (150-160 caractères)
- [ ] Les `<title>` contiennent le mot-clé cible en début de chaîne
- [ ] Les meta descriptions sont incitatives (call-to-action)
- [ ] Chaque page a un seul `<h1>` contenant le mot-clé principal
- [ ] La hiérarchie des headings est respectée (H1 > H2 > H3)
- [ ] Les balises canonical pointent vers la bonne URL
- [ ] Les balises Open Graph sont présentes (og:title, og:description, og:image)
- [ ] Les balises Twitter Card sont présentes
- [ ] La balise `<html lang="fr">` est correctement définie
- [ ] Les meta robots sont correctement configurées par page

## 📝 Contenu & E-E-A-T

- [ ] Le contenu répond à l'intention de recherche de l'utilisateur
- [ ] Le contenu est original et apporte une valeur unique
- [ ] Le contenu est suffisamment long pour couvrir le sujet (pas de thin content)
- [ ] Le mot-clé principal apparaît dans les 100 premiers mots
- [ ] Les mots-clés secondaires et entités liées sont présents
- [ ] Le contenu est structuré avec des sous-titres clairs (H2, H3)
- [ ] Les paragraphes sont courts et lisibles (max 3-4 lignes)
- [ ] Le contenu est à jour et daté
- [ ] **Expérience** : des exemples concrets, captures d'écran, témoignages
- [ ] **Expertise** : l'auteur est identifié avec une bio et des credentials
- [ ] **Autorité** : le site est cité par des sources externes fiables
- [ ] **Fiabilité** : mentions légales, CGU, politique de confidentialité présentes
- [ ] Une page "À propos" détaillée existe
- [ ] Les sources sont citées quand des données sont mentionnées
- [ ] Pas de contenu IA brut non édité (détectable et pénalisable)

## ⚡ Performance & Core Web Vitals

- [ ] **LCP** (Largest Contentful Paint) < 2,5 secondes
- [ ] **INP** (Interaction to Next Paint) < 200 ms
- [ ] **CLS** (Cumulative Layout Shift) < 0,1
- [ ] Le TTFB (Time to First Byte) est < 800 ms
- [ ] Les ressources CSS/JS sont minifiées
- [ ] Les fichiers sont compressés (gzip/brotli)
- [ ] Le lazy loading est activé pour les images sous la ligne de flottaison
- [ ] Les ressources critiques sont préchargées (`<link rel="preload">`)
- [ ] Le CSS critique est inliné
- [ ] Les scripts tiers sont chargés en `async` ou `defer`
- [ ] Un CDN est utilisé pour les assets statiques
- [ ] Le cache navigateur est configuré (headers `Cache-Control`)
- [ ] Les polices sont optimisées (`font-display: swap`)
- [ ] Le score PageSpeed Insights est > 90 sur mobile

## 📱 Mobile

- [ ] Le site est responsive (adapté à toutes les tailles d'écran)
- [ ] La meta viewport est présente (`<meta name="viewport" content="width=device-width, initial-scale=1">`)
- [ ] Les éléments tactiles sont suffisamment grands (min 48x48 px)
- [ ] Pas de contenu masqué uniquement sur mobile
- [ ] Les pop-ups intrusives sont évitées sur mobile
- [ ] Le texte est lisible sans zoom (min 16px)
- [ ] Le test Mobile-Friendly de Google est passé

## 🔒 Sécurité

- [ ] Le site est en HTTPS sur toutes les pages
- [ ] Le certificat SSL est valide et non expiré
- [ ] Les redirections HTTP → HTTPS sont en place
- [ ] Les headers de sécurité sont configurés (HSTS, X-Frame-Options, CSP)
- [ ] Le site n'est pas listé comme dangereux (Google Safe Browsing)
- [ ] Les formulaires sont protégés contre le spam (CAPTCHA, honeypot)
- [ ] Les cookies tiers sont gérés (RGPD, bandeau cookies)

## 📊 Schema Markup

- [ ] Le schema `Organization` ou `LocalBusiness` est présent sur la page d'accueil
- [ ] Le schema `WebSite` avec `SearchAction` est implémenté
- [ ] Le schema `BreadcrumbList` est présent sur les pages internes
- [ ] Les articles ont le schema `Article` ou `BlogPosting`
- [ ] Les pages produits ont le schema `Product` avec prix et disponibilité
- [ ] Les pages FAQ ont le schema `FAQPage`
- [ ] Les avis ont le schema `Review` / `AggregateRating`
- [ ] Le schema est en format JSON-LD (recommandé par Google)
- [ ] Le schema est validé sans erreur sur schema.org Validator
- [ ] Le schema est testé dans le Rich Results Test de Google

## 🖼️ Images & Médias

- [ ] Toutes les images ont un attribut `alt` descriptif
- [ ] Les attributs `alt` contiennent des mots-clés quand c'est pertinent
- [ ] Les images sont au format WebP ou AVIF
- [ ] Les images sont dimensionnées correctement (pas de redimensionnement CSS)
- [ ] Les attributs `width` et `height` sont définis (anti-CLS)
- [ ] Les images sont compressées (< 200 Ko pour le web)
- [ ] Le lazy loading est activé (`loading="lazy"`)
- [ ] Les images importantes sont dans le sitemap images
- [ ] Les vidéos ont le schema `VideoObject`
- [ ] Les noms de fichiers sont descriptifs (`audit-seo-2026.webp` vs `IMG_3847.jpg`)

## 🔗 Liens internes & Navigation

- [ ] Le maillage interne connecte les pages thématiquement liées
- [ ] Les ancres de liens internes sont descriptives (pas de "cliquez ici")
- [ ] Pas de liens internes cassés (erreurs 404)
- [ ] Les pages stratégiques reçoivent le plus de liens internes
- [ ] Le menu principal est accessible et crawlable (pas de JS-only)
- [ ] Le footer contient des liens vers les pages clés
- [ ] La pagination est correctement implémentée (rel="next/prev" ou scroll infini)
- [ ] Pas de liens `nofollow` internes inutiles
- [ ] Le nombre de liens par page est raisonnable (< 100)

## 🌍 SEO International & Hreflang

- [ ] Les balises `hreflang` sont présentes si le site est multilingue
- [ ] Chaque page hreflang a une référence `x-default`
- [ ] Les codes langue/région sont corrects (ISO 639-1 / ISO 3166-1)
- [ ] Les hreflang sont réciproques (page A réfère B et B réfère A)
- [ ] Le contenu est traduit (pas de traduction automatique brute)
- [ ] Les URLs sont adaptées par langue (`/fr/`, `/en/` ou sous-domaines)

## 🤖 GEO — Generative Engine Optimization

> Optimiser votre site pour apparaître dans les réponses des moteurs IA (ChatGPT, Google AI Overviews, Perplexity, Claude).

- [ ] Le fichier `llms.txt` est présent à la racine du site
- [ ] Le contenu est structuré en passages citables (paragraphes autonomes)
- [ ] Les réponses aux questions fréquentes sont directement dans le contenu
- [ ] Les données factuelles sont sourcées et datées
- [ ] Les listes et tableaux comparatifs sont utilisés
- [ ] Le contenu est écrit de manière factuelle et non promotionnelle
- [ ] Les entités (personnes, entreprises, lieux) sont clairement identifiées
- [ ] Le schema markup renforce la compréhension des entités
- [ ] Le site a des signaux E-E-A-T forts (autorité, citations externes)
- [ ] Les crawlers IA ne sont pas bloqués dans le `robots.txt`
- [ ] Le contenu est régulièrement mis à jour (fraîcheur)
- [ ] Les statistiques et données chiffrées sont mises en avant
- [ ] Le site est mentionné sur des sources tierces de confiance

## 📍 SEO Local

- [ ] La fiche Google Business Profile est créée et vérifiée
- [ ] Le NAP (Nom, Adresse, Téléphone) est cohérent partout
- [ ] Le schema `LocalBusiness` est implémenté
- [ ] Les avis Google sont sollicités et gérés
- [ ] Le site est inscrit dans les annuaires locaux pertinents
- [ ] Des pages locales existent si l'activité couvre plusieurs zones

---

## 🛠️ Outils recommandés

| Outil | Usage | Lien |
|---|---|---|
| **SEO Rank Analyzer** | Audit SEO complet par IA en français | [seo-rank-analyzer.fr](https://seo-rank-analyzer.fr) |
| Google Search Console | Suivi indexation et performances | [search.google.com/search-console](https://search.google.com/search-console) |
| Google PageSpeed Insights | Test Core Web Vitals | [pagespeed.web.dev](https://pagespeed.web.dev) |
| Schema.org Validator | Validation du schema markup | [validator.schema.org](https://validator.schema.org) |
| Rich Results Test | Test des résultats enrichis | [search.google.com/test/rich-results](https://search.google.com/test/rich-results) |
| Screaming Frog | Crawl technique | [screamingfrog.co.uk](https://www.screamingfrog.co.uk) |
| Ahrefs Webmaster Tools | Backlinks et audit gratuit | [ahrefs.com/webmaster-tools](https://ahrefs.com/webmaster-tools) |

---

## 🤝 Contribuer

Les contributions sont les bienvenues ! Si vous voulez ajouter des points de contrôle, corriger des informations ou traduire cette checklist :

1. Fork ce repo
2. Crée une branche (`git checkout -b feature/nouveau-point`)
3. Commit tes modifications (`git commit -m 'Ajout: nouveau point de contrôle'`)
4. Push (`git push origin feature/nouveau-point`)
5. Ouvre une Pull Request

Consultez le fichier [CONTRIBUTING.md](CONTRIBUTING.md) pour plus de détails.

---

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## ⭐ Soutenir le projet

Si cette checklist vous est utile, mettez une ⭐ sur le repo !

Vous pouvez aussi tester gratuitement [SEO Rank Analyzer](https://seo-rank-analyzer.fr) pour automatiser votre audit SEO avec l'IA.

---

*Maintenu par [David Meckler](https://seo-rank-analyzer.fr) — Expert SEO & fondateur de SEO Rank Analyzer*
