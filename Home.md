# Home Assistant: Remap the volume buttons

[Deutsch](Deutsch)

FreeKiosk Gecko lets the physical **Volume Up** and **Volume Down** buttons control a speaker or AV receiver instead of the tablet when the kiosk is visible. The app sends `{"direction":"up"}` or `{"direction":"down"}` in a POST request to a webhook you choose.

## 1. Check the target in Home Assistant

Go to **Developer Tools → States** and find the desired `media_player` entity. While on, it must report a numeric `volume_level` and support `media_player.volume_set`. If you see several entities for the same speaker, choose the one that changes its physical volume. For an Audio Pro A26, that may be its LinkPlay entity. Start at low volume.

## 2. Create the automation

Open **Settings → Automations & Scenes → Create automation → Create new automation**, then select **Edit in YAML** from the top-right menu. Paste the example. Replace the webhook ID with a long random value (for example from `openssl rand -hex 24`) and set `player` to your own speaker. `schritt: 0.03` changes the level by three percentage points, clamped to 0–100%.

```yaml
alias: FreeKiosk Gecko - Volume buttons
description: Changes the volume of a configurable media player on the local network.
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

Save and enable the automation. This is one automation for the UI editor, not a complete `configuration.yaml`.

## 3. Connect FreeKiosk Gecko

1. Open **Security → Volume control → Send to webhook**.
2. Enter the final address the tablet can reach, for example `http://homeassistant.local:8123/api/webhook/YOUR_SECRET_ID`. Prefer HTTPS if it is already set up with a certificate the tablet trusts. The app does not follow redirects.
3. Select **Test volume down** first. Then save and test the physical buttons on a visible kiosk page.

**Keep it on your own network.** Leave `local_only: true` enabled, treat the ID like a password, and never publish the webhook URL. No Home Assistant token is required. FreeKiosk does not export the URL with portable settings.

## Troubleshooting

- **HTTP 200 but nothing happens:** Check the automation trace and target entity. The example skips a device that is off, unavailable, or not reporting a volume level.
- **The test buttons work but physical buttons do not:** The kiosk must be visible and Android has to deliver the button events to it.
- **Volume Up opens the PIN screen:** The optional five-press shortcut can still be active. The first presses can already raise the volume. Use the touch gesture or turn off the shortcut if needed.

[Home Assistant webhooks](https://www.home-assistant.io/triggers/webhook/) · [Media player actions](https://www.home-assistant.io/integrations/media_player/) · [LinkPlay](https://www.home-assistant.io/integrations/linkplay/).
