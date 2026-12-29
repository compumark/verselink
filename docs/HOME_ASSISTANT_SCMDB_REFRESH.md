# Home Assistant: restart VerseLink after a Star Citizen Live server patch

## Goal

When RSI deploys a new full Live server patch (for example 4.10.3 or 5.0.0), Home Assistant can restart the VerseLink DEV and PROD **app** containers so VerseLink imports current SCMDB crafting-blueprint reference data. Client-only hotfix build changes do not trigger a restart. PostgreSQL does not need to restart.

## TrackerSC as the notification source

TrackerSC's website says it monitors the RSI website around the clock and sends email or Discord notifications as changes are detected. Its public site describes this as “real-time,” but does not publish a polling interval or a public API/feed for Home Assistant.

The Discord notification shown in the related report is useful because it is a **Live Deployment** alert containing the full RSI build string, such as `4.10.3-live.13165946`. The automation should extract only the semantic server patch (`4.10.3`) and ignore the build number after `-live.`. It should act only on a new Live Deployment patch version.

The Home Assistant Discord integration is outbound only; it cannot read incoming Discord messages or trigger automations from them. TrackerSC email notifications can instead be received by Home Assistant's IMAP integration. IMAP-Push is enabled by default when supported by the mail server; if the server is unreliable, Home Assistant falls back to polling. TrackerSC does not document how often its own RSI checks run, so the end-to-end delay cannot be stated exactly.

## Home Assistant event flow

1. Enable TrackerSC email notifications for RSI Live Deployment messages, using the same alert type already arriving in Discord.
2. Add the mailbox to Home Assistant's IMAP integration. Enable message text in the IMAP event options so the automation can inspect the message body.
3. Create an `input_text` helper named `input_text.sc_live_server_patch_version` and initialize it to the currently deployed semantic version (for example `5.0.0`). This prevents the first message read after setup from causing an unnecessary restart.
4. Trigger on new IMAP messages. Continue only when the text identifies `Live Deployment`, contains a semantic version followed by `-live.<build>`, and the semantic version differs from the helper's stored value.
5. Call the two Portainer restart commands below for DEV and PROD, then store the new semantic version in the helper. Do not target either PostgreSQL container.

Example extraction expression for the IMAP message text:

```jinja
{{ trigger.event.data['text']
   | regex_findall_index('Star Citizen Alpha ([0-9]+\\.[0-9]+(?:\\.[0-9]+)?)-live\\.[0-9]+', 0) }}
```

The TrackerSC email body should be checked once before relying on this expression, since its exact email layout is not documented. If the email does not include the same Live Deployment text as the Discord embed, the filter needs to match the email's actual body.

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

## RSI status page as a direct alternative

RSI's public incident history shows Live Deployment entries with the deployed version. The page is available at <https://status.robertsspaceindustries.com/issues/index.html>. The commonly documented Statuspage JSON URL `/api/v2/incidents.json` returned a 404 when checked on 2026-12-29, so it must not be used as if it were a working feed. A Home Assistant page scraper could be considered only after its current HTML and extraction behavior are verified.

## Validation and scope

- After the first new server patch, review the Home Assistant automation trace and confirm both VerseLink app containers restarted and became healthy.
- Check both app logs for a successful SCMDB reference sync.
- The example requires local TrackerSC email setup, the IMAP config entry, Portainer environment/container IDs, and a Portainer API token. None of these values belong in this repository.
- This is a Home Assistant guide; the VerseLink PR does not change application code, the database, Portainer, or the user's Home Assistant instance.
