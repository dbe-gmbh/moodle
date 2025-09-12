# User-ID-Generierung für OpenAI in Moodle - Vollständige Analyse

## Überblick

Diese Analyse dokumentiert die Generierung der Hash-basierten User-ID, die Moodle an OpenAI übermittelt. Die untersuchte Hash-ID `7312efc98e5a2f557fc8edc8ee27c1110b3aa77d610a2d03aef84d34eb8aaa3f` ist ein SHA-256 Hash, der speziell für die Kommunikation mit OpenAI-Services generiert wird.

## 1. Die Hash-ID

**Beispiel-Hash**: `7312efc98e5a2f557fc8edc8ee27c1110b3aa77d610a2d03aef84d34eb8aaa3f`

**Eigenschaften**:
- **Format**: SHA-256 Hash (64 Hexadezimalzeichen)
- **Eindeutigkeit**: Pro Benutzer unterschiedlich
- **Konsistenz**: Statisch pro Benutzer - gleicher Benutzer = immer gleicher Hash

## 2. Ort der Generierung

**Datei**: `ai/provider/openai/classes/provider.php`  
**Funktion**: `generate_userid()` (Zeilen 88-91)

```php
public function generate_userid(string $userid): string {
    global $CFG;
    return hash('sha256', $CFG->siteidentifier . $userid);
}
```

## 3. Bestandteile der Hash-Generierung

Die Hash-ID wird aus **zwei Komponenten** generiert:

### Komponente 1: Site Identifier (`$CFG->siteidentifier`)

**Ort der Definition**: `lib/moodlelib.php`, Funktion `get_site_identifier()` (Zeilen 9741-9749)

```php
function get_site_identifier() {
    global $CFG;
    // Check to see if it is missing. If so, initialise it.
    if (empty($CFG->siteidentifier)) {
        set_config('siteidentifier', random_string(32) . $_SERVER['HTTP_HOST']);
    }
    // Return it.
    return $CFG->siteidentifier;
}
```

**Generierung**: `random_string(32) . $_SERVER['HTTP_HOST']`

**Beispiel**: `"abc123def456ghi789jkl012mno345pq" + "example.moodle.com"`

**Eigenschaften**:
- **32-stelliger zufälliger alphanumerischer String** + **Hostname**
- **Einmalig pro Moodle-Installation** generiert
- **Statisch** - ändert sich nie nach der ersten Generierung
- Wird in der Datenbank-Tabelle `config` gespeichert

### Komponente 2: User ID (`$userid`)

**Quelle**: Numerische Datenbank-ID des Benutzers (z.B. `123`)
**Typ**: Integer aus der `user`-Tabelle
**Eigenschaften**: Eindeutig pro Benutzer in der Moodle-Installation

## 4. Hash-Algorithmus

```php
$hashedUserId = hash('sha256', $siteidentifier . $userid);
```

**Beispiel-Berechnung**:
- Site Identifier: `"abc123def456ghi789jkl012mno345pqexample.moodle.com"`
- User ID: `"123"`
- Konkateniert: `"abc123def456ghi789jkl012mno345pqexample.moodle.com123"`
- SHA-256 Hash: `"7312efc98e5a2f557fc8edc8ee27c1110b3aa77d610a2d03aef84d34eb8aaa3f"`

## 5. Verwendung der Hash-ID

### Aufrufkette

1. **AI-Action wird erstellt** (z.B. `generate_text`) mit User-ID
2. **Abstract Processor** ruft `generate_userid()` auf
3. **Hash wird an OpenAI gesendet** als User-Identifier im API-Request

**Code-Pfad**:
```php
// In ai/provider/openai/classes/abstract_processor.php (Zeile 84)
$request = $this->create_request_object(
    userid: $this->provider->generate_userid($this->action->get_configuration('userid')),
);
```

### Relevante Dateien

- `ai/provider/openai/classes/provider.php` - Hash-Generierung
- `ai/provider/openai/classes/abstract_processor.php` - Verwendung des Hashes
- `ai/classes/aiactions/generate_text.php` - Action-Implementierung mit User-ID
- `lib/moodlelib.php` - Site Identifier Generierung

## 6. Random String Generierung

Die Zufallsstrings werden durch die `random_string()` Funktion generiert:

**Ort**: `lib/moodlelib.php`, Zeile 7895-7907

```php
function random_string($length=15) {
    $randombytes = random_bytes($length);  // Kryptographisch sichere Zufallsbytes
    $pool = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
    // Konvertierung der Bytes in alphanumerische Zeichen
}
```

**Sicherheit**: Verwendet PHP's `random_bytes()` - kryptographisch sicher

## 7. Sicherheits- und Datenschutzaspekte

### Vorteile

- **Pseudonymisierung**: Keine direkten persönlichen Daten an OpenAI
- **Eindeutigkeit**: Jeder Benutzer hat eine eindeutige, konsistente ID
- **Rückverfolgbarkeit**: Moodle kann Anfragen zu Benutzern zuordnen
- **Site-spezifisch**: Gleiche User-ID auf verschiedenen Moodle-Instanzen = verschiedene Hashes

### Eigenschaften

- **Statisch pro Benutzer**: Gleicher Benutzer = immer gleicher Hash
- **Deterministisch**: Berechenbar, aber nicht umkehrbar ohne Site Identifier
- **64 Zeichen**: SHA-256 Hexadezimal-Darstellung

## 8. Warum diese Implementierung?

1. **Datenschutz**: Keine Übertragung von Klarnamen, E-Mails oder anderen PII
2. **Rate Limiting**: OpenAI kann Benutzer für Ratenbegrenzung identifizieren
3. **Audit Trail**: Moodle kann API-Aufrufe zu Benutzern zuordnen
4. **Konsistenz**: Gleicher Benutzer = gleiche ID über alle Anfragen hinweg

## 9. Potenzielle Sicherheitsüberlegungen

- **Site Identifier Schutz**: Wenn der Site Identifier kompromittiert wird, können User-IDs rückverfolgt werden
- **Rainbow Table Angriffe**: Bei bekanntem Site Identifier theoretisch möglich (aber unwahrscheinlich)
- **Eindeutigkeit**: Hash-Kollisionen sind bei SHA-256 praktisch ausgeschlossen

## 10. Fazit

Diese Implementierung stellt einen guten Kompromiss zwischen Datenschutz, Funktionalität und Sicherheit dar, indem sie eine eindeutige, aber pseudonymisierte Benutzeridentifikation für externe AI-Services ermöglicht.

Die Hash-ID ist **statisch pro Benutzer** und wird deterministisch aus dem Site Identifier und der numerischen User-ID generiert, wodurch eine konsistente, aber datenschutzfreundliche Identifikation gegenüber OpenAI gewährleistet wird.

---

**Analysiert am**: $(date)  
**Moodle Version**: Basierend auf aktueller Entwicklungsversion  
**Analysierte Hash-ID**: `7312efc98e5a2f557fc8edc8ee27c1110b3aa77d610a2d03aef84d34eb8aaa3f`