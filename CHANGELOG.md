# Release Notes

## 0.1.7 - 2026-12-06

### Changed

- The `osamaelnagar/oomycache` constraint is now `^0.1 || ^0.2`, so the bridge resolves alongside core
  0.2.0 (batched version-token reads, per-request memos, per-model invalidation listeners). No bridge
  code changed: the studio reads tokens through `VersionStore::get()` and `VersionStore::global()`,
  which 0.2.0 keeps unchanged.

## 0.1.6 - 2026-11-17

### Added

- Configurable bulk-action invalidation via `oomycache.filament.invalidation.flush_all_bulk_actions`
  (env `OOMYCACHE_FILAMENT_FLUSH_ALL_BULK_ACTIONS`, default `true`). The safe default flushes on every
  bulk action; disabling it flushes only known write action names, reducing cache thrash. Custom bulk
  actions that write via query builders must then call `FilamentCacheInvalidator::flushForAction()`
  explicitly.

## 0.1.5 - 2026-11-16

### Added

- Config-driven Query Cache studio navigation badge (`oomycache.filament.dashboard.navigation_badge`):
  `off` (default), `hit-rate` (success ≥90%, warning ≥70%, danger below), `invalidations` and `models`.
  Badge values reuse the studio's memoized status/model discovery and do not query the database.
- `Oomycache\Filament\Support\HasCachedNavigationBadge` trait: `cachedNavigationBadgeCount()` caches a
  count under `nav-badge:{table}:{scope}` via `Oomycache::rememberQuery()`, bypasses the query cache
  while counting, and returns `null` for zero counts.
- Optional `oomycache.filament.dashboard.studio_page` config to register a validated `QueryCacheStudio`
  subclass instead of the packaged page.
- `FilamentCacheInvalidator::flushForAction($action, $record)` escape hatch for explicit invalidation
  of core-handled actions (relation managers, raw pivot writes), with one flush per call.

### Changed

- Studio access (`canAccess`) and purge authorization (`canPurge`) now use the current Filament panel's
  auth guard and evaluate configured Gates for that panel user. The purge gate remains deny-by-default.

## 0.1.4 - 2026-11-12

### Changed

- Published `composer.json` no longer declares the local `../OoMyCache` path repository. The bridge
  resolves the core from Packagist like any consumer, which also lets dependency updaters work.
- GitHub Actions are pinned to immutable commit SHAs and a weekly Dependabot updater with a 7-day
  update cooldown is configured.

## 0.1.3 - 2026-11-11

### Fixed

- The bridge no longer flushes standard per-record `attach`/`detach`/`delete`/`force-delete`/`restore`
  actions for cacheable models. The core model events and caching pivot relations already invalidate
  those writes, so the bridge flush produced duplicate audit/stats notifications. Event-bypassing
  actions (`reorder`, `import`, bulk actions, non-cacheable models) still flush through the bridge.

## 0.1.2 - 2026-11-11

### Added

- `SECURITY.md` and `CONTRIBUTING.md`, plus README/AGENTS policy links.

## 0.1.1 - 2026-11-11

### Fixed

- Stable releases now pin the core package to the tagged constraint `^0.1` instead of also allowing
  `dev-main`/`dev-master`. This is required for a resolvable standalone stable bridge release.
- Local path-repository development declares the core package version as `0.1.0` so CI and the
  release test gate resolve the same pinned constraint.

## 0.1.0 - 2026-11-11

First stable release of the OoMyCache Filament 5 bridge.

### Added

- `OomycachePlugin` for panel-scoped registration.
- Query Cache studio page (`{panel-path}/query-cache`) with store status, cacheable models and
  version tokens, live hit/miss/bypass/invalidation/clear counters (when stats are enabled),
  selective model invalidation and a global purge.
- Configurable studio navigation label/group/sort; no hardcoded navigation group.
- Filament-aware tenant resolver: panel id in every key; active tenancy without a resolved tenant
  fails closed.
- `FilamentCacheInvalidator` for attach/detach/associate/dissociate/reorder/import and bulk actions
  that bypass Eloquent model events.
- Deny-by-default `oomycache.purge` Gate for destructive studio actions, plus optional
  `oomycache.view` page Gate.
- Companion Boost skill and agent guidance for installing the bridge safely.

### Security

- Destructive actions are hidden and refuse to run unless the operator Gate is configured.
- Tenant/panel keys are composed by the core resolver; unresolved panel tenancy is never cached.
- Bridge tests cover plugin registration, navigation config, invalidator behavior, tenant segments
  and fail-closed tenancy.

### Requirements

- PHP 8.3+, Laravel 12/13, Filament 5, Livewire 4.
- `osamaelnagar/oomycache` `^0.1`.
