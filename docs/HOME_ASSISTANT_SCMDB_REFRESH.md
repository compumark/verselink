# Home Assistant: restart VerseLink after a Star Citizen Live server patch

## Goal

When RSI deploys a new full Live server patch (for example 4.10.3 or 5.0.0), Home Assistant can restart the VerseLink DEV and PROD **app** containers so VerseLink imports current SCMDB crafting-blueprint reference data. Client-only hotfix build changes do not trigger a restart. PostgreSQL does not need to restart.

## Official RSI RSS source

Use RSI's official incident-history feed:

<https://status.robertsspaceindustries.com/index.xml>

The feed is RSS 2.0 and includes incidents titled `[Resolved] Live Deployment`. Their descriptions contain the full LIVE version, for example `Star Citizen Alpha 5.0.0-live.13468618` and `4.10.3-live.13165946`. Extract the semantic version (`5.0.0`, `4.10.3`) and ignore the build suffix after `-live.`.

The same feed also includes maintenance and service-disruption incidents. Filter by a title containing `Live Deployment` and require a LIVE version matching `<major>.<minor>.<patch>-live.<build>` in the description. Compare the extracted semantic version with the last handled version. This ignores PTU items and server/client hotfix build changes that do not change the semantic patch version.

The live feed has been inspected and its current entries use this structure. RSI could change the format, so keep the title and version checks and review Home Assistant traces after feed changes.

## Home Assistant event flow

1. Add the RSI RSS URL to Home Assistant's Feedreader integration.
2. Feedreader polls once per hour by default and emits a `feedreader` event when it sees a new entry. Home Assistant's current UI integration does not expose a custom polling interval; expect up to about one hour of feed polling delay, plus any delay before RSI adds or updates its feed entry.
3. Create an `input_text` helper named `input_text.sc_live_server_patch_version` and initialize it to the currently deployed semantic version (for example `5.0.0`). This prevents the first feed event after setup from causing an unnecessary restart.
4. Trigger on `feedreader` events for this feed URL. Continue only when the title contains `Live Deployment`, the description contains a full LIVE build string, and the extracted semantic version differs from the helper's stored value.
5. Call the two Portainer restart commands below for DEV and PROD, then store the new semantic version in the helper. Do not target either PostgreSQL container.

Example extraction expression for the feed event description:

```jinja
{{ trigger.event.data['description']
   | regex_findall_index('Star Citizen Alpha ([0-9]+\\.[0-9]+\\.[0-9]+)-live\\.[0-9]+', 0) }}
```

The filter should also check `trigger.event.data['feed_url']` against the RSI feed URL and `trigger.event.data['title']` for `Live Deployment`. Since feed descriptions are HTML, use the description field and verify the extraction in the automation trace before enabling the Portainer restart actions.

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

Use the Portainer environment ID and the container IDs for the **app** containers. Do not use database container IDs. Keep Portainer reachable only on a trusted network and use HTTPS with a certificate Home Assistant trusts.

## Validation and scope

- First verify the parsed title, description, and semantic version in a Home Assistant automation trace without calling the restart actions.
- After the next new server patch, confirm both VerseLink app containers restarted and became healthy.
- Check both app logs for a successful SCMDB reference sync.
- The example requires Portainer environment/container IDs and a Portainer API token. None of these values belong in this repository.
- This is a Home Assistant guide; the VerseLink PR does not change application code, the database, Portainer, or the user's Home Assistant instance.
