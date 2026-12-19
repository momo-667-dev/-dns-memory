# dns-memory
Résolveur DNS local persistant et versionné, avec réplication P2P optionnelle
# dns-memory

Réseau DNS décentralisé, persistant et pair-à-pair — pour ne plus dépendre
des résolveurs centralisés (Google, Cloudflare, FAI) et continuer à résoudre
même quand l’infrastructure DNS classique tombe ou est censurée.

## Pourquoi

Le DNS est devenu un point de contrôle centralisé :
- quelques acteurs concentrent la résolution mondiale ;
- les FAI et États peuvent filtrer, rediriger ou bloquer des noms ;
- si le résolveur amont tombe, une grande partie du réseau devient aveugle.

`dns-memory` propose une autre voie : chaque nœud conserve une mémoire
persistante et versionnée des correspondances DNS qu’il a observées, les
réplique auprès de ses pairs, et peut continuer à résoudre en mode dégradé
sans contacter les résolveurs centralisés.

À terme : une infrastructure DNS collective, décentralisée, résistante à la
censure et à la surveillance centralisée.

## État actuel (honnête)

- [x] Dépôt initialisé, vision et roadmap publiées
- [ ] **Jalon 1** — résolveur local autonome + stockage persistant versionné
- [ ] **Jalon 2** — réplication P2P entre nœuds (gossip / anti-entropy)
- [ ] **Jalon 3** — validation DNSSEC, quarantaine, défense contre l’empoisonnement
- [ ] **Jalon 4** — confidentialité et résistance à l’analyse de trafic

Le Jalon 1 fonctionne **sans P2P** : un nœud seul a déjà de la valeur
(résolution locale, historique, mode `serve-stale` RFC 8767).
Le réseau P2P arrive au Jalon 2.

## Pour qui

- Opérateurs de réseaux mesh et communautaires (Freifunk, Guifi.net, NYC Mesh…)
- Réseaux contraints, edge, IoT, zones à connectivité intermittente
- Analystes sécurité / passive DNS / threat intel
- Toute personne refusant la dépendance à un résolveur DNS centralisé

## Ce que ça fera (Jalon 1)

- Résolution DNS locale avec fallback vers le DNS système
- Stockage persistant des correspondances sur disque (SQLite)
- 4 états explicites : `fresh`, `stale`, `archived`, `invalid`
- Respect des TTL + mode `serve-stale` (RFC 8767)
- Historique versionné consultable (base de passive DNS locale)
- Démo en une commande (Docker)

## Ce que ça ne fait pas encore

- Pas de réplication P2P au Jalon 1
- Pas d’anonymat de type Tor (routage oignon) — voir Jalon 4
- Pas de validation DNSSEC complète avant le Jalon 3

## Démo (à venir — Jalon 1)

```bash
docker run --rm -p 5353:53/udp ghcr.io/momo-667-dev/dns-memory
dig @127.0.0.1 -p 5353 example.com