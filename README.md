---
title: "README — TP3 Observabilité logicielle (HAI913I)"
author: "Liza Bourouina — M2 Informatique GL, Université de Montpellier"
date: "5 décembre 2026"
---

# Projet

Application de vélos en libre-service fournie par le sujet (deux services Spring Boot, `parc` :8081 et `locations` :8080, et un frontal Angular :4200), rendue observable avec OpenTelemetry, un Collector et Jaeger. Travail individuel. Rapport : `Compte-Rendu.pdf`. Dépôt Git : <https://github.com/LizaBou/hai913i-tp3>.

Arborescence (racine du dépôt, dossier `source/` dans l'archive du rendu) :

| Dossier | Contenu |
|---|---|
| `parc/`, `locations/` | Services Spring Boot, instrumentés |
| `frontend/` | Application Angular, un span par geste utilisateur |
| `observabilite/` | Docker Compose, `collector.yaml`, démarrage avec l'agent, scripts de preuve |
| `scripts/`, `resources/`, `examples/` | Scripts fournis (démarrage, scénarios, lecture de traces) |
| `preuves/` | Journaux, traces, diagnostics (copie à la racine du rendu) |

**Ce qui a été modifié.** Journalisation structurée (format ECS) et spans métier dans `parc` et `locations`, quatre métriques dans `locations`, CORS autorisant `traceparent`, télémétrie du navigateur isolée dans `frontend/src/app/core/telemetrie-navigateur.ts`, plus le dossier `observabilite/`. Le comportement fonctionnel est inchangé : les 21 contrôles et les tests fournis passent.

**Limites connues.** La télémétrie du navigateur est expérimentale. Les métriques ne sont pas conservées au-delà du Collector. Les seaux de l'histogramme des montants sont ceux par défaut, trop larges. Un refus de `parc` pour station hors service est classé `parc-indisponible` côté `locations`. Bonus D1 et D2 non traités ; D3 et D4 traités.


# Environnement

| Élément | Version |
|---|---|
| Système | Ubuntu 24.04.5 LTS |
| JDK | OpenJDK 21.0.12 |
| Maven | 3.8.7 |
| Node.js / npm | 24.21.0 / 11.19.0 |
| Docker | 29.9.2, Compose 5.6.1 |
| Spring Boot | 4.1.1 |
| Angular | 21 |
| Agent OpenTelemetry Java | 2.32.0 |
| OpenTelemetry API (BOM) / annotations | 1.66.0 / 2.32.0 |
| OpenTelemetry Collector (contrib) | 0.162.0 |
| Jaeger | 2.22.0 |
| Bibliothèques navigateur | `@opentelemetry/api` 1.9.1, `sdk-trace-web` 2.12.1, `resources` 2.12.1, `exporter-trace-otlp-http` 0.223.1, `instrumentation-fetch` 0.223.1, `instrumentation` 0.223.1, `semantic-conventions` 1.45.0 |
| Éditeur | IntelliJ IDEA et terminal |

# Construction

Toutes les commandes se lancent depuis la racine du projet (le dossier `source/` dans l'archive du rendu, la racine du dépôt Git).

```bash
(cd parc && mvn -q verify)
(cd locations && mvn -q verify)
(cd frontend && npm ci && npx ng build)
```

L'agent n'est pas dans le rendu. Le télécharger à la racine :

```bash
curl -L -o opentelemetry-javaagent.jar \
 https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.32.0/opentelemetry-javaagent.jar
```

# Démarrage

Un terminal par commande.

```bash
# 1. Infrastructure d'observabilité (Collector + Jaeger)
docker compose -f observabilite/docker-compose.yml up -d

# 2. Services avec l'agent
node observabilite/demarrer-observe.mjs parc
node observabilite/demarrer-observe.mjs locations

# 3. Frontal
(cd frontend && npm start)
```

Adresses : application http://localhost:4200, Jaeger http://localhost:16686, métriques http://localhost:8889/metrics.

Arrêt : Ctrl-C dans chaque terminal, puis `docker compose -f observabilite/docker-compose.yml down`.

# Scénarios

```bash
node resources/scenarios.mjs                    # 7 scénarios fournis
node observabilite/scenarios-perso.mjs          # 4 scénarios ajoutés (8 à 11 : refus, station inconnue, rapport inexistant, allers-retours)
node observabilite/scenarios-perso.mjs --parc-arrete   # cas de panne (diagnostic C2) : parc arrêté, attend un 503
```

Pour le cas « parc arrêté », couper le terminal du service `parc` avant de lancer la commande.

# Observabilité

**Journaux.** Format ECS (JSON), un fichier par service : `journaux/parc.log`, `journaux/locations.log`. Le navigateur écrit une ligne `ui.geste` dans la console (F12).

**Retrouver une trace.** Dans Jaeger, service `locations` ou `velos-frontend`, *Find Traces*. En ligne de commande :

```bash
node examples/lire-trace.mjs --service velos-frontend
node examples/lire-trace.mjs --trace <trace_id>
```

(`lire-trace` regarde les 120 dernières minutes ; `--toutes` liste tout.)

**Rejouer la corrélation journal / trace.**

```bash
node examples/lire-trace.mjs --trace e062a72817611d0bd9749a567bc19dbe
node examples/relier-journal-trace.mjs --journal journaux/locations.log --trace e062a72817611d0bd9749a567bc19dbe
node examples/relier-journal-trace.mjs --journal journaux/parc.log --trace e062a72817611d0bd9749a567bc19dbe
```

Pour une trace neuve : cliquer « Rapport » dans l'application, copier le `trace_id` de la console du navigateur, le coller dans les commandes.

**Propagation entre processus.**

```bash
node observabilite/frontieres.mjs --trace <trace_id>
```

**Diagnostic 1 — parcours lent (rapport).** Cliquer « Rapport » dans l'application, ouvrir la trace dans Jaeger : le span `parc.consolider-indice` prend environ 500 ms, soit 90 % de la durée.

**Diagnostic 2 — échecs.** Refus métier : `node observabilite/scenarios-perso.mjs`, puis dans les journaux `grep '"level":"WARN"' journaux/*.log` et ouvrir un `trace_id` dans Jaeger. Panne : arrêter `parc`, lancer `--parc-arrete`, chercher la ligne `"level":"ERROR"` (cause `parc-injoignable`) et la trace correspondante.

**Métriques.**

```bash
curl -s localhost:8889/metrics | grep locations_
```

# Validation

```bash
node resources/verifier-fonctionnel.mjs                          # attendu : 21 contrôles OK
node resources/verifier-confidentialite.mjs --journaux journaux  # sentinelle
(cd parc && mvn -q test)         # 9 tests
(cd locations && mvn -q test)    # 15 tests
(cd frontend && npm test)        # 15 tests (le premier lancement peut échouer au bout de 60 s : relancer)
```

Les deux services doivent tourner pour `verifier-fonctionnel`.

# Dépannage

| Symptôme | Cause et remède |
|---|---|
| « Les deux services doivent être démarrés » | Lancer `parc` et `locations`, depuis la racine du projet |
| Le Collector redémarre en boucle (`is a directory`) | `collector.yaml` a été créé comme dossier : `docker compose -f observabilite/docker-compose.yml down`, `rmdir observabilite/collector.yaml`, restaurer le fichier, `up -d` |
| Jaeger ne montre que des traces `CREATE`/`DROP` | Lancer d'abord les scénarios, puis *Find Traces* |
| Deux traces au lieu d'une (navigateur et `locations`) | CORS : `traceparent` et `tracestate` doivent être autorisés dans `ConfigurationCors` |
| `lire-trace` renvoie 404 ou vide | Aucune trace dans les 120 dernières minutes : rejouer une session |
| Port déjà utilisé | Arrêter l'ancien processus (`ss -ltnp \| grep 8080`) |

# Bonus

D3 et D4 : quatre métriques (`locations.ouvertes`, `locations.cloturees`, `locations.montant`, `locations.refus`), exposées à Prometheus par le Collector sur le port 8889. Pour les voir : `curl -s localhost:8889/metrics | grep locations_`. La cardinalité et l'interprétation des résultats sont dans le compte-rendu. D1 (Spoon) et D2 (Collector avec comparaison avant/après) ne sont pas traités.
