# Still There design

Still There: a Raspberry Pi base station in an elderly person's home
watches a BLE wristband and checks in with this server; the server texts
a contact list when a check-in is missed, the band is absent, or the band
looks taken off. Proof of concept first.

This doc holds the decisions agreed with staff (2026-10-24) that the code
follows. Open work is in the project's tracker, not here. Migration
`src/api-srv/sql/migrations/0008_device_monitoring.sql` still names the
retired checklist file as the home of this design; a migration can't
change once applied (its checksum is stored), so this doc is that home.

## Hardware and transport

- Pi: Raspberry Pi 3 Model B, Raspbian 10 (buster) 32-bit, wired to the
  home router. Agent (`src/pi-agent/`) is a Go binary
  (`GOOS=linux GOARCH=arm GOARM=7`) run by systemd.
- Band: Minew B7 (firmware "Beacon Plus" 2.3.17), tracked by its static
  address for the PoC. ACC (accelerometer) slot to be enabled in
  BeaconSET+ for stillness. A Minew B6 was ordered; revisit when it
  arrives. The scanner matches by address or ID, not by model.
- Band powered off reads as absent: same alarm as the wearer leaving.
- SMS: Telnyx, behind a sender interface. Toll-free verification takes
  days to weeks (AWS End User Messaging is up to 15 business days too,
  so no gain there).
- Alarm settings live on the server, per device, and are pushed to the
  Pi. Starting values: check-in every 60 s, missed-check-in alarm after
  3, band-absent alarm after 10 min unseen.
- Tamper is in scope: band still while present (off-wrist), Pi missed
  check-ins (unplugged, offline). Pi case switch later.

## Server

- Device = the Pi. It holds the token (shown once at issue, stored as a
  SHA-256 hash, reissue kills the old one). Bands carry no credential;
  the Pi names them by address.
- Contacts are per device (one household). Added by an admin in the
  tenant; the contact gets an invite text and is active only after
  replying Y. STOP opts out of everything; the admin UI shows it, and
  only the contact texting START re-enables (carriers block sends after
  STOP). HELP answers with who we are.
- Tenant settings: time zone, reminder interval (minutes), daily
  reminder time.
- Alarm life: raised -> text all; repeat every reminder interval until
  acknowledged. Acknowledged (reply OK, or in the UI) -> text all "<who>
  acknowledged"; then one reminder a day at the tenant's time while
  still open. Admin turns it off in the UI -> text all "<who> turned
  off"; no more reminders. Band seen again -> resolved; text all
  "alerting re-activated for <band label>" with who acknowledged or
  turned it off. A band absence raises again only after the band was
  seen.
- Reply OK acknowledges every open alarm on the households that number
  is a contact for.
- Per-contact notification preferences per event: raised, reminder,
  acknowledged, turned off, re-activated, daily reminder, device
  offline.
- Check-in history kept in full for the PoC; pruning later.
- Until Telnyx can reach a public server: `SMS_PROVIDER=log` and a
  dev-only "simulate reply" endpoint. Telnyx goes live on `prd-wbm`.

## SMS relay

One inbound webhook for several apps (`src/sms-relay/`, own Go module;
split to its own repo later). Telnyx posts to
`https://webhook.teamtaggle.com/telnyx-inbound/<queue>`; the relay checks
the signature once, stores the text in its own Postgres table and answers
200. Apps read their queue over HTTP: peek, receive (lease), ack.
At-least-once; apps de-duplicate by relay message id. Outbound texts stay
in each app. Still There reads its queue in the watchdog tick;
`/smsInbound` stays for local testing.

## Wi-Fi setup hotspot

When the Pi cannot reach the internet, it opens its own Wi-Fi network
with a plain-HTTP setup page (no TLS, local only) where a phone picks the
home Wi-Fi and enters its password. Band scanning keeps running
meanwhile.
