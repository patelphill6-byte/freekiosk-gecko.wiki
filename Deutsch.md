[English](Home) · [Deutsche Projektbeschreibung](https://github.com/patelphill6-byte/freekiosk-gecko/blob/gecko-fire-beta5/README.de.md)

# Home Assistant: Lautstärketasten umbelegen

Ab FreeKiosk Gecko Beta 5 können die physischen Tasten **Lauter** und **Leiser** im sichtbaren Kiosk statt des Tablets z. B. einen WLAN-Lautsprecher steuern. Die App sendet per POST ein JSON-Objekt mit `{"direction":"up"}` oder `{"direction":"down"}`.

## 1. Ziel wählen

Unter **Entwicklerwerkzeuge → Zustände** die gewünschte `media_player`-Entität suchen. Sie muss bei eingeschaltetem Gerät ein numerisches Attribut `volume_level` liefern und `media_player.volume_set` unterstützen. Bei einem Audio Pro A26 kann das die LinkPlay-Entität sein. Zuerst bei niedriger Lautstärke testen.

## 2. Automation anlegen

Unter **Einstellungen → Automatisierungen & Szenen → Automation erstellen → Neue Automation** im Menü oben rechts **In YAML bearbeiten** wählen. Im folgenden Beispiel den Platzhalter für die Webhook-ID durch eine lange zufällige ID ersetzen (z. B. mit `openssl rand -hex 24`) und für `player` die eigene Lautsprecher-Entität einsetzen. `schritt: 0.03` entspricht drei Prozentpunkten.

```yaml
alias: FreeKiosk Gecko - Lautstärketasten
description: Ändert die Lautstärke eines auswählbaren Media Players im lokalen Netzwerk.
triggers:
  - trigger: webhook
    webhook_id: "HIER_EIGENE_ZUFAELLIGE_WEBHOOK_ID_EINTRAGEN"
    allowed_methods:
      - POST
    local_only: true
conditions:
  - condition: template
    value_template: >-
      {{ trigger.json is defined and trigger.json is mapping
         and trigger.json.get('direction') in ['up', 'down'] }}
actions:
  - variables:
      player: media_player.beispiel_lautsprecher
      schritt: 0.03
  - condition: template
    value_template: >-
      {{ states(player) not in ['unknown', 'unavailable', 'off']
         and is_number(state_attr(player, 'volume_level')) }}
  - action: media_player.volume_set
    target:
      entity_id: "{{ player }}"
    data:
      volume_level: >-
        {% set alt = state_attr(player, 'volume_level') | float %}
        {% set delta = schritt if trigger.json.direction == 'up' else -schritt %}
        {{ [[alt + delta, 0] | max, 1] | min | round(2) }}
mode: queued
max: 8
```

Speichern und aktivieren. Der Block ist eine einzelne Automation für den UI-Editor, keine vollständige `configuration.yaml`.

## 3. In FreeKiosk Gecko eintragen

1. **Sicherheit → Lautstärkeregelung → An Webhook senden** öffnen.
2. Die direkt erreichbare Adresse eintragen, z. B. `http://homeassistant.local:8123/api/webhook/DEINE_GEHEIME_ID`. Wenn möglich HTTPS mit einem vom Tablet akzeptierten Zertifikat nutzen. Die App folgt keinen Weiterleitungen.
3. Zuerst **Leiser testen**, dann speichern und die physischen Tasten im sichtbaren Kiosk ausprobieren.

**Nur im eigenen Netz verwenden.** `local_only: true` beibehalten, die ID wie ein Passwort behandeln und den Webhook nicht ins Internet freigeben. Es braucht keinen Home-Assistant-Token. Die Webhook-Adresse wird nicht in portable Einstellungen exportiert.

## Wenn es nicht klappt

- **HTTP 200, aber der Lautsprecher reagiert nicht:** Den Trace der Automation und die Zielentität prüfen. Bei ausgeschaltetem oder nicht verfügbarem Gerät wird nichts geändert.
- **Testknöpfe funktionieren, physische Tasten nicht:** Die App muss ihren Kiosk anzeigen und Android muss ihr die Tastenereignisse zustellen.
- **Lauter öffnet die PIN:** Der optionale Fünffach-Lauter-Kurzbefehl kann aktiv bleiben. Die ersten Tastendrücke können das Gerät lauter stellen. Nutze bei Bedarf die Touch-Geste oder deaktiviere den Kurzbefehl.

[Home-Assistant-Webhooks](https://www.home-assistant.io/triggers/webhook/) · [Media-Player-Aktionen](https://www.home-assistant.io/integrations/media_player/) · [LinkPlay](https://www.home-assistant.io/integrations/linkplay/).
