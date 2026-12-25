# FasoHub — L’écosystème manquant de Laravel Go & Rust

> Des packages fiables, documentés et maintenus pour recréer les briques essentielles de Laravel PHP dans **Laravel Go** et **Laravel Rust**.

## Pourquoi FasoHub ?

Laravel Go et Laravel Rust reprennent la philosophie et les conventions de Laravel PHP, mais ce sont des implémentations indépendantes dont l’écosystème de packages reste jeune.

Les packages que les équipes Laravel utilisent au quotidien — Sanctum, Cashier, Intervention Image, Tenancy, Pulse, MCP ou encore les Socialite Providers — manquent encore côté Go et Rust.

**FasoHub existe pour combler cet écart.** Nous portons et maintenons des implémentations open source idiomatiques en **Go** et en **Rust**, avec une priorité claire : la parité fonctionnelle documentée, la qualité des tests et la sécurité par défaut.

## Notre mission

- Recréer pour **Laravel Go** et **Laravel Rust** les packages Laravel PHP les plus utilisés en production.
- Documenter clairement ce qui est implémenté, ce qui manque et ce qui diffère du package PHP d’origine.
- Maintenir une compatibilité suivie et testée avec chaque version supportée de Laravel Go et Laravel Rust.
- Livrer des modules Go et crates Rust testés, versionnés et prêts pour la production.

## Ce que nous ne faisons pas

- Nous ne recréons pas ni ne forquons les packages officiels de Laravel PHP : nous portons leurs fonctionnalités vers Go et Rust.
- Nous ne promettons pas une parité immédiate à 100 % : chaque écart est documenté dans un tableau de parité.
- Nous ne publions pas de versions sans tests unitaires/d’intégration ni documentation exécutable.

## Les packages de l’écosystème

Chaque package est décliné en deux dépôts dédiés : un port **Go** (`go/<package>-go`) et un port **Rust** (`rust/<package>-rs`), tous hébergés sous l’organisation GitHub [@FasoHub](https://github.com/FasoHub).

| Package | Référence Laravel PHP | Dépôt Go | Dépôt Rust | Priorité | Statut |
|---|---|---|---|---|---|
| `sanctum` | `laravel/sanctum` | [`FasoHub/sanctum-go`](https://github.com/FasoHub/sanctum-go) | [`FasoHub/sanctum-rs`](https://github.com/FasoHub/sanctum-rs) | **P0** | Implémenté (`0.1.0`) |
| `cashier` | `laravel/cashier` | [`FasoHub/cashier-go`](https://github.com/FasoHub/cashier-go) | [`FasoHub/cashier-rs`](https://github.com/FasoHub/cashier-rs) | **P0** | Implémenté (`0.1.0`) |
| `image` | `intervention/image` | [`FasoHub/image-go`](https://github.com/FasoHub/image-go) | [`FasoHub/image-rs`](https://github.com/FasoHub/image-rs) | **P1** | Implémenté (`0.1.0`) |
| `tenancy` | `stancl/tenancy` | [`FasoHub/tenancy-go`](https://github.com/FasoHub/tenancy-go) | [`FasoHub/tenancy-rs`](https://github.com/FasoHub/tenancy-rs) | **P1** | Initialisé |
| `pulse` | `laravel/pulse` | [`FasoHub/pulse-go`](https://github.com/FasoHub/pulse-go) | [`FasoHub/pulse-rs`](https://github.com/FasoHub/pulse-rs) | **P2** | Initialisé |
| `mcp` | `laravel/mcp` | [`FasoHub/mcp-go`](https://github.com/FasoHub/mcp-go) | [`FasoHub/mcp-rs`](https://github.com/FasoHub/mcp-rs) | **P3** | Initialisé |
| `socialite-providers` | `socialiteproviders/manager` | [`FasoHub/socialite-providers-go`](https://github.com/FasoHub/socialite-providers-go) | [`FasoHub/socialite-providers-rs`](https://github.com/FasoHub/socialite-providers-rs) | **P3** | Initialisé |
| `admin` *(Backlog)* | `filament/filament` | *(planifié en P4)* | *(planifié en P4)* | **P4** | Backlog |

### Détail des priorités

- **P0 — Sanctum et Cashier.** Sans Sanctum, pas d’authentification SPA / API tokens sérieuse. Sans Cashier, pas de facturation ni d’abonnements récurrents. Ce sont les deux premiers bloqueurs d’une migration réelle.
- **P1 — Image et Tenancy.** Le traitement d’image natif et le multi-tenant couvrent les besoins structurants des applications SaaS et métier.
- **P2 — Pulse.** L’observabilité et les métriques applicatives deviennent indispensables dès la mise en production à l’échelle.
- **P3 — MCP et Socialite Providers.** Extensions avancées pour l’intégration IA (Model Context Protocol) et les fournisseurs OAuth additionnels.
- **P4 (Backlog) — Admin (Filament).** Un panneau d’administration complet de type Filament représente un chantier d’une autre ampleur ; il reste volontairement en fin de feuille de route afin de ne pas ralentir les briques fondamentales.

## Convention de nommage

Le nom `FasoHub` est utilisé comme **organisation**, jamais dupliqué inutilement dans le nom du dépôt.

| Écosystème | Convention | Exemple |
|---|---|---|
| Dépôt GitHub Go | `FasoHub/<package>-go` | `FasoHub/sanctum-go` |
| Module Go | `github.com/fasohub/<package>-go` | `github.com/fasohub/sanctum-go` |
| Dépôt GitHub Rust | `FasoHub/<package>-rs` | `FasoHub/sanctum-rs` |
| Crate crates.io | `fasohub-<package>` | `fasohub-sanctum` |

## Architecture des dépôts

Ce dépôt (`FasoHub/ecosystem`) centralise la vision, la roadmap, la gouvernance et relie les sous-dépôts Go et Rust en tant que **submodules Git** :

```text
ecosystem/
├── go/
│   ├── sanctum-go/               -> github.com/FasoHub/sanctum-go
│   ├── cashier-go/               -> github.com/FasoHub/cashier-go
│   ├── image-go/                 -> github.com/FasoHub/image-go
│   ├── tenancy-go/               -> github.com/FasoHub/tenancy-go
│   ├── pulse-go/                 -> github.com/FasoHub/pulse-go
│   ├── mcp-go/                   -> github.com/FasoHub/mcp-go
│   └── socialite-providers-go/   -> github.com/FasoHub/socialite-providers-go
├── rust/
│   ├── sanctum-rs/               -> github.com/FasoHub/sanctum-rs
│   ├── cashier-rs/               -> github.com/FasoHub/cashier-rs
│   ├── image-rs/                 -> github.com/FasoHub/image-rs
│   ├── tenancy-rs/               -> github.com/FasoHub/tenancy-rs
│   ├── pulse-rs/                 -> github.com/FasoHub/pulse-rs
│   ├── mcp-rs/                   -> github.com/FasoHub/mcp-rs
│   └── socialite-providers-rs/   -> github.com/FasoHub/socialite-providers-rs
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

### Cloner l’écosystème complet

```bash
git clone --recurse-submodules https://github.com/FasoHub/ecosystem.git
```

### Structure interne standard d’un package

**Go (`<package>-go`)** :
```text
<package>-go/
├── .github/workflows/ci.yml
├── docs/
│   └── parity.md
├── examples/
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── SECURITY.md
├── go.mod
├── <package>.go
└── <package>_test.go
```

**Rust (`<package>-rs`)** :
```text
<package>-rs/
├── .github/workflows/ci.yml
├── docs/
│   └── parity.md
├── examples/
├── src/
│   └── lib.rs
├── tests/
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Cargo.toml
├── LICENSE
├── README.md
└── SECURITY.md
```

## Installation (usage prévu)

### Go

```bash
go get github.com/fasohub/sanctum-go
```

### Rust

```bash
cargo add fasohub-sanctum
```

## Matrice de compatibilité

Chaque version publiée déclare et teste explicitement les versions cibles de **Laravel Go** et **Laravel Rust** par rapport à la référence Laravel PHP.

| Package | Référence Laravel PHP | Laravel Go | Laravel Rust | Statut |
|---|---|---|---|---|
| `sanctum` | 11.x, 12.x | 0.4.x | 0.4.x | Implémenté (`0.1.0`) |
| `cashier` | 11.x, 12.x | 0.4.x | 0.4.x | Implémenté (`0.1.0`) |
| `image` | 11.x, 12.x | 0.4.x | 0.4.x | Implémenté (`0.1.0`) |
| `tenancy` | 11.x, 12.x | 0.4.x | 0.4.x | Planifié |
| `pulse` | 11.x, 12.x | 0.4.x | 0.4.x | Planifié |
| `mcp` | 11.x, 12.x | 0.4.x | 0.4.x | Planifié |
| `socialite-providers` | 11.x, 12.x | 0.4.x | 0.4.x | Planifié |
| `admin` *(Filament)* | 11.x, 12.x | — | — | Backlog (P4) |

Une version n’est déclarée stable que si toute la suite de tests passe sur les combinaisons annoncées.

## Feuille de route

### Phase 0 — Fondations
- [x] Organisation GitHub `FasoHub`.
- [x] Dépôt hub `FasoHub/ecosystem` avec gouvernance et roadmap.
- [x] Création des 14 dépôts Go (`*-go`) et Rust (`*-rs`) liés en submodules.
- [x] Workflows CI de base (Go : `go test` / `go vet`, Rust : `cargo test` / `cargo clippy` / `cargo fmt`).
- [ ] Réserver les noms de crates sur crates.io et configurer les secrets de release.
- [ ] Configurer les règles de protection de branche `main`.

### Phase 1 — Débloquer les API (P0)
- `sanctum-go` et `sanctum-rs` (tokens personnels, abilities, middleware/guards, authentification SPA).
- `cashier-go` et `cashier-rs` (abonnements, webhooks signés, factures, portail client).
- Guides de migration depuis `laravel/sanctum` et `laravel/cashier`.

### Phase 2 — Médias et Multi-tenant (P1)
- `image-go` et `image-rs` (redimensionnement, recadrage, encodage WebP/AVIF/JPEG/PNG).
- `tenancy-go` et `tenancy-rs` (résolution par domaine/sous-domaine/en-tête, isolation DB/schéma).

### Phase 3 — Observabilité (P2)
- `pulse-go` et `pulse-rs` (collecte de métriques, requêtes lentes, jobs, tableaux de bord).

### Phase 4 — Extensions (P3)
- `mcp-go` et `mcp-rs` (serveurs, outils, ressources et prompts Model Context Protocol).
- `socialite-providers-go` et `socialite-providers-rs` (fournisseurs OAuth2/OIDC communautaires).

### Phase 5 — Backlog (P4)
- `admin-go` et `admin-rs` (panneau d’administration inspiré de Filament — à cadrer ultérieurement après stabilisation des couches P0–P3).

## Principes de développement

1. **Parité documentée.** Chaque fonctionnalité du package Laravel PHP d’origine est soit implémentée, soit explicitement listée dans `docs/parity.md`.
2. **Tests avant publication.** Aucune release sans tests unitaires et d’intégration.
3. **Documentation exécutable.** Chaque exemple du README doit compiler et tourner tel quel.
4. **Compatibilité explicite.** On ne suppose jamais qu’une version fonctionne : on la vérifie en CI.
5. **API idiomatique.** Un port Go ressemble à du Go, un port Rust à du Rust — jamais de traduction mécanique depuis PHP.
6. **Sécurité par défaut.** Hachage sécurisé des tokens, validation stricte des entrées, vérification des signatures webhook et audits de dépendances (`govulncheck`, `cargo audit`).

## Contribuer

Les contributions sont les bienvenues ! Avant d’ouvrir une pull request, consulte [CONTRIBUTING.md](CONTRIBUTING.md) et ouvre une issue dans le dépôt du package concerné.

## Licence

Chaque package est publié sous licence [MIT](LICENSE), sauf mention contraire dans son dépôt.

## Contact

- GitHub : [github.com/FasoHub](https://github.com/FasoHub)

---

FasoHub n’est pas affilié officiellement à Laravel. Laravel, Laravel Go et Laravel Rust sont des projets de Laravel LLC.
