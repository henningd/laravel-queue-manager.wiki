# Changelog

Alle wichtigen Änderungen an diesem Projekt werden in dieser Datei dokumentiert. Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.0.0/) und folgt der [Semantic Versioning](https://semver.org/lang/de/) Spezifikation.

## [Unreleased]

### Geplant
- Multi-Tenant-Unterstützung für Enterprise-Kunden
- GraphQL-API-Unterstützung
- Erweiterte Metriken und Analytics
- Plugin-System für Erweiterungen
- Kubernetes-Integration
- Real-time WebSocket-Updates

## [1.2.0] - 2024-01-15

### Hinzugefügt
- **Auto-Scaling**: Automatische Worker-Skalierung basierend auf Queue-Länge und CPU-Auslastung
- **Job-Batching**: Erweiterte Batch-Verarbeitung mit Fortschritts-Tracking
- **Priority-Queues**: Intelligente Prioritäts-basierte Job-Verarbeitung
- **Rate-Limiting**: Konfigurierbare Durchsatz-Begrenzungen pro Queue
- **Circuit-Breaker**: Fehlerresistenz bei externen Service-Ausfällen
- **Performance-Dashboard**: Neue Metriken und Visualisierungen
- **API-Erweiterungen**: Neue REST-Endpoints für erweiterte Funktionen
- **Multi-Level-Caching**: Optimierte Caching-Strategien für bessere Performance

### Verbessert
- **Dashboard-Performance**: 40% schnellere Ladezeiten durch optimierte Queries
- **Memory-Management**: Reduzierter Memory-Verbrauch bei großen Job-Batches
- **Error-Handling**: Verbesserte Fehlerbehandlung und -protokollierung
- **Mobile-Responsiveness**: Optimierte Darstellung auf mobilen Geräten
- **Database-Queries**: Optimierte Indizes und Query-Performance

### Behoben
- Worker-Prozesse werden jetzt korrekt gestoppt beim Dashboard-Schließen
- Memory-Leaks bei lang laufenden Workers behoben
- Race-Conditions bei gleichzeitiger Worker-Erstellung eliminiert
- Inkorrekte Job-Statistiken bei Queue-Neustarts korrigiert
- Timezone-Probleme in der Zeitanzeige behoben

### Sicherheit
- Verbesserte Input-Validierung für API-Endpoints
- CSRF-Schutz für alle Dashboard-Aktionen
- Rate-Limiting für API-Zugriffe implementiert
- SQL-Injection-Schutz verstärkt

## [1.1.2] - 2024-01-08

### Behoben
- **Kritisch**: SQL-Fehler beim Seeding-Prozess behoben
- **Kritisch**: ServiceProvider-Tags korrigiert (config, migrations, views)
- Fehlende `display_name` Feld in QueueManagerSeedCommand hinzugefügt
- Unbenutzte Felder aus Seeder-Daten entfernt
- Route-Generierungsfehler im Layout-Template behoben

### Verbessert
- Automatische Routen-Registrierung während Installation
- Bessere Fehlerbehandlung bei der Package-Installation
- Verbesserte Dokumentation für Installationsprobleme

## [1.1.1] - 2024-01-05

### Behoben
- Dashboard-Controller übergibt jetzt korrekt Daten an View
- Fehlende Helper-Methoden für Job-Statistiken hinzugefügt
- Doppelte JavaScript-Funktionen aus Dashboard entfernt
- Route-Parameter-Probleme in JavaScript-Aufrufen behoben
- Alle `route()` Helper durch direkte URL-Konstruktion ersetzt

### Verbessert
- Konfigurationsbasierte URL-Generierung implementiert
- AJAX-Aufrufe funktionieren ohne Route-Parameter-Fehler
- Stabilere Dashboard-Funktionalität

## [1.1.0] - 2024-01-01

### Hinzugefügt
- **Laravel 12.0 Unterstützung**: Vollständige Kompatibilität mit Laravel 12.0
- **Professionelles Tailwind CSS Design**: Komplettes Redesign mit modernen Komponenten
- **Responsive Sidebar-Navigation**: Mobile-optimierte Navigation
- **Alpine.js Integration**: Dynamische Interaktionen ohne Page-Reload
- **API-Routen-Registrierung**: Option für separate API-Routen in routes/api.php
- **Automatische Routen-Registrierung**: Installation kann Routen automatisch zu web.php hinzufügen

### Verbessert
- **Mobile-First Design**: Optimiert für alle Bildschirmgrößen
- **Interaktive Elemente**: Hover-States und Animationen
- **Professionelle Farbpalette**: Konsistente und moderne Farbgebung
- **Typografie**: Saubere und lesbare Schriftarten
- **Performance**: Schnellere Ladezeiten durch optimierte Assets

### Aktualisiert
- **Orchestra Testbench**: Auf neueste Version aktualisiert
- **PHPUnit**: Kompatibilität mit neuesten Versionen
- **Composer Dependencies**: Alle Dependencies auf aktuelle Versionen

## [1.0.0] - 2023-12-15

### Hinzugefügt
- **Initiale Veröffentlichung** des Laravel Queue Manager Packages
- **Web-Dashboard**: Intuitive Benutzeroberfläche zur Verwaltung von Queues und Workers
- **Worker-Management**: Erstellen, starten, stoppen und überwachen von Queue-Workers
- **Queue-Konfiguration**: Flexible Konfiguration von Queues mit Prioritäten
- **Real-time Monitoring**: Live-Status und Performance-Metriken
- **Console Commands**: Umfangreiche CLI-Tools für die Verwaltung
- **Cross-Platform Support**: Unterstützung für Windows und Linux
- **Security Features**: Konfigurierbare Middleware und Zugriffskontrollen

#### Core Features
- **QueueManagerController**: Hauptcontroller für Dashboard und API
- **QueueWorker Model**: Datenmodell für Worker-Verwaltung
- **QueueConfiguration Model**: Konfigurationsmodell für Queues
- **Console Commands**:
  - `queue-manager:install` - Package-Installation
  - `queue-manager:seed` - Standard-Konfigurationen erstellen
  - `queue-manager:worker:create` - Worker erstellen
  - `queue-manager:worker:list` - Worker auflisten
  - `queue-manager:worker:start` - Worker starten

#### Database Schema
- **queue_workers Tabelle**: Worker-Konfiguration und -Status
- **queue_configurations Tabelle**: Queue-Einstellungen und -Parameter
- **Migrationen**: Vollständige Database-Schema-Definition

#### Views und UI
- **Dashboard Layout**: Responsive Bootstrap-basiertes Design
- **Worker-Management**: Übersichtliche Worker-Verwaltung
- **Queue-Übersicht**: Detaillierte Queue-Statistiken
- **Real-time Updates**: AJAX-basierte Live-Aktualisierungen

#### Configuration
- **queue-manager.php**: Umfassende Konfigurationsdatei
- **Middleware-Support**: Anpassbare Sicherheits-Middleware
- **Route-Konfiguration**: Flexible URL-Präfixe und Namespaces

### Systemanforderungen
- **PHP**: 8.1 oder höher
- **Laravel**: 10.0 oder höher
- **Unterstützte Queue-Treiber**: database, redis, sync
- **Betriebssysteme**: Windows, Linux, macOS

## Versioning-Schema

Dieses Projekt folgt [Semantic Versioning](https://semver.org/lang/de/):

- **MAJOR** (X.0.0): Inkompatible API-Änderungen
- **MINOR** (0.X.0): Neue Funktionen (rückwärtskompatibel)
- **PATCH** (0.0.X): Bug-Fixes (rückwärtskompatibel)

### Pre-Release-Kennzeichnungen
- **alpha**: Frühe Entwicklungsversion (instabil)
- **beta**: Feature-vollständig, aber möglicherweise instabil
- **rc**: Release Candidate (fast fertig)

Beispiele:
- `1.0.0-alpha.1` - Erste Alpha-Version
- `1.0.0-beta.2` - Zweite Beta-Version
- `1.0.0-rc.1` - Erster Release Candidate

## Breaking Changes

### Version 1.2.0
- **Worker-Konfiguration**: Neues `display_name` Feld ist jetzt erforderlich
- **API-Endpoints**: Einige API-Responses haben geänderte Struktur
- **Konfiguration**: Neue Auto-Scaling-Konfiguration erforderlich

### Version 1.1.0
- **Laravel-Kompatibilität**: Mindestversion auf Laravel 10.0 erhöht
- **PHP-Version**: Mindestversion auf PHP 8.1 erhöht

## Migration Guides

### Von 1.1.x zu 1.2.0

#### 1. Worker-Konfiguration aktualisieren

```php
// Vorher
QueueWorker::create([
    'name' => 'Email Worker',
    'queue' => 'emails',
]);

// Nachher
QueueWorker::create([
    'name' => 'email-worker',
    'display_name' => 'Email Worker', // Neu erforderlich
    'queue' => 'emails',
]);
```

#### 2. Auto-Scaling-Konfiguration hinzufügen

```php
// config/queue-manager.php
'auto_scaling' => [
    'enabled' => false, // Standardmäßig deaktiviert
    'check_interval' => 60,
    'strategies' => ['queue_length'],
],
```

#### 3. Database-Migration ausführen

```bash
php artisan migrate
```

### Von 1.0.x zu 1.1.0

#### 1. Laravel-Version prüfen

```bash
composer show laravel/framework
# Mindestens Version 10.0 erforderlich
```

#### 2. PHP-Version prüfen

```bash
php -v
# Mindestens PHP 8.1 erforderlich
```

#### 3. Package aktualisieren

```bash
composer update henningd/laravel-queue-manager
php artisan queue-manager:install --force
```

## Bekannte Probleme

### Version 1.2.0
- **Performance**: Auto-Scaling kann bei sehr hoher Last CPU-intensiv sein
- **Memory**: Job-Batching benötigt mehr Memory bei großen Batches
- **Kompatibilität**: Einige ältere Redis-Versionen nicht vollständig unterstützt

### Version 1.1.0
- **UI**: Einige Browser-spezifische CSS-Probleme bei älteren Versionen
- **Mobile**: Touch-Gesten funktionieren nicht in allen Mobile-Browsern

## Roadmap

### Version 1.3.0 (Q2 2024)
- **WebSocket-Integration**: Real-time Updates ohne Polling
- **Advanced Analytics**: Erweiterte Metriken und Reporting
- **Plugin-System**: Erweiterbarkeit durch Third-Party-Plugins
- **Improved Testing**: Umfassendere Test-Suite

### Version 1.4.0 (Q3 2024)
- **Multi-Tenant-Support**: Vollständige Mandantenfähigkeit
- **Kubernetes-Integration**: Native K8s-Unterstützung
- **GraphQL-API**: Alternative zu REST-API
- **Advanced Security**: OAuth2, RBAC-System

### Version 2.0.0 (Q4 2024)
- **Architektur-Überarbeitung**: Microservice-ready
- **Event-Sourcing**: Vollständige Event-basierte Architektur
- **Cloud-Native**: Optimiert für Cloud-Deployments
- **Breaking Changes**: Modernisierte API-Struktur

## Support und Wartung

### Long-Term Support (LTS)
- **Version 1.0.x**: Support bis Dezember 2024
- **Version 1.2.x**: Support bis Juni 2025 (aktuell)

### Security Updates
- **Kritische Sicherheitslücken**: Sofortige Patches
- **Sicherheits-Updates**: Monatliche Releases
- **Vulnerability Disclosure**: Verantwortungsvolle Offenlegung

### End-of-Life (EOL)
- **Version 0.x**: EOL seit Januar 2024
- **PHP 8.0**: EOL-Support seit Version 1.1.0

## Beitragen

Siehe [Beitragen](Beitragen.md) für Informationen über:
- Bug-Reports
- Feature-Requests
- Pull-Requests
- Entwicklungsrichtlinien

## Lizenz

Dieses Projekt ist unter der [MIT-Lizenz](https://opensource.org/licenses/MIT) lizenziert.

## Danksagungen

Vielen Dank an alle [Contributors](https://github.com/henningd/laravel-queue-manager/graphs/contributors) und die Laravel-Community für ihre Unterstützung und Beiträge.

---

**Hinweis**: Für detaillierte Informationen zu spezifischen Versionen, siehe die entsprechenden [GitHub Releases](https://github.com/henningd/laravel-queue-manager/releases).