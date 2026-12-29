# Home Assistant: restart VerseLink after SCMDB Live data changes

## Goal

VerseLink synchronizes SCMDB crafting blueprint reference data during application startup. It does not refresh this reference snapshot on a timer. Restarting the VerseLink application process causes the sync to run again; PostgreSQL does not need to restart.

This guide shows a Home Assistant pattern for detecting a new SCMDB Live crafting-data version and asking Portainer to restart the VerseLink DEV and PROD app containers. The database containers are not targeted.

## Recommended trigger: the data VerseLink actually consumes

VerseLink's `syncReferenceData()` reads `https://scmdb.net/data/latest.json`, selects `channels.live.files.crafting_blueprints`, downloads that file, and stores its `live.version` as the source version. Tracking both fields covers a new Live version and a changed crafting-blueprint file reference.

Add a REST sensor (merge this into the existing `rest:` section if one exists):

```yaml
rest:
  - resource: https://scmdb.net/data/latest.json
    scan_interval: 900
    timeout: 15
    sensor:
      - name: SCMDB Live crafting data version
        unique_id: scmdb_live_crafting_data_version
        value_template: >-
          {{ value_json.channels.live.version }}|{{ value_json.channels.live.files.crafting_blueprints }}
```

The sensor state is a pair: the manifest's Live version and the referenced crafting-blueprint file. A state change is the event that should cause the app restart. This is a more direct signal for VerseLink's reference refresh than a social post or a patch announcement.

## Portainer restart commands

Portainer's API can proxy Docker container operations. Create a Portainer API access token for a user with only the permissions needed for these two app containers. Store the token and the two URLs in Home Assistant's `secrets.yaml`, never in the VerseLink repository:

```yaml
portainer_api_key: "REPLACE_WITH_PORTAINER_API_KEY"
verselink_dev_restart_url: "https://PORTAINER_HOST/api/endpoints/ENDPOINT_ID/docker/containers/DEV_APP_CONTAINER_ID/restart?t=10"
verselink_prod_restart_url: "https://PORTAINER_HOST/api/endpoints/ENDPOINT_ID/docker/containers/PROD_APP_CONTAINER_ID/restart?t=10"
```

Add the commands to Home Assistant:

```yaml
rest_command:
  verselink_dev_restart:
    url: !secret verselink_dev_restart_url
    method: POST
    headers:
      X-API-Key: !secret portainer_api_key
  verselink_prod_restart:
    url: !secret verselink_prod_restart_url
    method: POST
    headers:
      X-API-Key: !secret portainer_api_key
```

Use the Portainer environment ID and the container IDs for the **app** containers. Do not use the database container IDs. Keep Portainer reachable only on a trusted network and use HTTPS with a certificate Home Assistant trusts.

## Automation

This example does not restart on first sensor initialization, or when the sensor becomes unavailable. It restarts both app containers in parallel only after a known valid sensor state changes:

```yaml
- id: verselink_restart_after_scmdb_live_data_change
  alias: Restart VerseLink after SCMDB Live data change
  triggers:
    - trigger: state
      entity_id: sensor.scmdb_live_crafting_data_version
  conditions:
    - condition: template
      value_template: >-
        {{ trigger.from_state is not none
           and trigger.to_state is not none
           and trigger.from_state.state not in ['unknown', 'unavailable']
           and trigger.to_state.state not in ['unknown', 'unavailable']
           and trigger.from_state.state != trigger.to_state.state }}
  actions:
    - parallel:
        - action: rest_command.verselink_dev_restart
        - action: rest_command.verselink_prod_restart
  mode: single
```

Review the automation trace after the first real manifest update. Confirm that both app containers restarted and became healthy, and that both logs report a successful SCMDB reference sync. No database restart is part of this flow.

## RSI and Reddit version sources

Checked on 2026-12-29:

- **RSI Status** (<https://status.robertsspaceindustries.com/>) is the best official signal for a full Live deployment. Its public Statuspage incidents endpoint is <https://status.robertsspaceindustries.com/api/v2/incidents.json>; a `Live Deployment` incident can include the full deployed build string. It may not represent every client hotfix.
- **RSI Patch Notes** (<https://robertsspaceindustries.com/en/patch-notes>) is authoritative for major release notes, but the page is not a dependable current-build sensor for every hotfix.
- **RSI Spectrum Patch Notes / Hotfix Central** is where the detailed client and DGS hotfix build numbers are published. It distinguishes the latest LIVE client CL from the DGS build and may be updated without a new full deployment incident.
- **Reddit** can surface/repost Hotfix Central updates quickly, but it is secondary and should not be the automation's authority. For example, the 2026-12-23 community post reported client CL `13486822` on LIVE while DGS CL `13468618` remained on LIVE and the newer DGS build was still testing: <https://www.reddit.com/r/LowSodiumStarCitizen/comments/1yrcqko/hotfix_channel_is_now_open/>.
- The RSI Status deployment entry for 2026-12-19 still reported `5.0.0-live.13468618`. That difference demonstrates why polling only the Status incident feed can miss later client hotfixes.

For VerseLink's purpose, the SCMDB Live manifest is the recommended automation trigger because it is the exact reference-data source VerseLink imports. RSI Status and Spectrum remain useful for explaining which game build caused a change; Reddit is corroboration only.

## Scope and limitations

- Restart the VerseLink DEV and PROD **app** containers only; leave their PostgreSQL containers running.
- The example requires the Portainer environment ID, each app container ID, and a Portainer API token from the local deployment. These values must be filled in locally.
- The example does not restart on initial sensor setup. If Home Assistant was offline for the first manifest change and had no previous valid sensor state, verify the sensor and restart the two app containers manually once.
- A manifest change can reflect SCMDB data publication as well as a Star Citizen build change. Both are relevant because VerseLink needs to import the new crafting-blueprint reference file.
