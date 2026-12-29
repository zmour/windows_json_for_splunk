# Windows JSON Add-on for Splunk

**Download:** [windows_json_for_splunk-1.1.0.tgz](https://github.com/zmour/windows_json_for_splunk/releases/latest)

Search-time add-on that makes Windows event logs **converted to JSON** before indexing
(for example by Cribl Stream reduction packs) usable again by the
**Splunk Add-on for Microsoft Windows (Splunk_TA_windows)** and the CIM.

## What it does

When a pipeline rewrites Windows events as JSON and forwards them "cooked" (S2S or HEC `/event`):

- `Splunk_TA_windows` no longer extracts fields (its extractions expect XML or classic text),
- `date_*` fields are not created,
- eventtypes, tags and CIM data models (Authentication, Change, Endpoint) stay empty.

This add-on fixes that at search time, without touching indexers:

| Feature | How |
|---|---|
| JSON extraction | `KV_MODE = auto` on `source::XmlWinEventLog:...` and `source::WinEventLog:...` (the same override Splunk documents for Splunk_TA_windows) |
| TA field names | `FIELDALIAS ... ASNEW` from nested JSON paths (`Event.System.*`, `Event.EventData.*`, `System.*`, `EventData.*`) to the flat names Splunk_TA_windows reads (`EventCode`, `TargetUserName`, `IpAddress`, `NewProcessName`, Sysmon `Image`, `SourceIp`...) |
| `date_*` | Rebuilt from `_time` only when missing (`coalesce`) |
| Validation marker | `wjfs_format=json` on JSON events |

**Design choice:** the add-on defines **no CIM field** (`user`, `src`, `dest`, `action`, `process`...)
and **no eventtype/tag**. Those stay owned by Splunk_TA_windows, so native (non-JSON) Windows
events are not overridden. `ASNEW` aliases never replace an existing field.

## Requirements

- Splunk Enterprise or Splunk Cloud, search heads.
- **Splunk_TA_windows** installed on the same search heads (CIM mapping comes from it).
- Events keep their original Windows `source` (`XmlWinEventLog:<channel>` or `WinEventLog:<channel>`).
  If your pipeline rewrites `source`, these stanzas do not apply.
- Not for OCSF JSON: use the Splunk-supported OCSF-CIM Add-on (Splunkbase 6841).

## Installation

Install on search heads only (standalone, search head cluster, or Splunk Cloud).
Nothing on indexers or forwarders. No index-time setting, no Python, no JavaScript.

## Validate in your environment (required)

JSON layouts differ between packs and pack versions. Before production, run on your own data:

~~~spl
``` Coverage of JSON events ```
index=<wineventlog_index> wjfs_format=json earliest=-24h
| stats count, dc(EventCode) AS event_codes, count(eval(isnull(EventCode))) AS missing_eventcode by source sourcetype

``` Fields Splunk_TA_windows needs, per EventCode ```
index=<wineventlog_index> wjfs_format=json EventCode IN (4624,4625,4688)
| stats count, count(TargetUserName) AS TargetUserName, count(IpAddress) AS IpAddress, count(NewProcessName) AS NewProcessName, values(tag) AS tags by EventCode

``` CIM through Splunk_TA_windows ```
| tstats count from datamodel=Authentication where nodename=Authentication by Authentication.action Authentication.app

``` Non-regression: compare native events with and without this add-on (disable it, rerun, diff) ```
index=<wineventlog_index> NOT wjfs_format=json earliest=-1h
| fieldsummary | fields field count distinct_count
~~~

Check precedence with `splunk btool props list "source::XmlWinEventLog:Security" --debug`.

## Known limitations

- Field paths are mapped for the JSON layouts listed above. If your pack produces another layout
  (arrays such as `Data{}.Name`, renamed keys), add your own `FIELDALIAS` in `local/props.conf`.
- `date_*` are computed in the timezone of the user running the search, not the timezone written
  in the original event; `date_zone` is set to `local`.
- `KV_MODE = auto` also applies to native events on these sources (same behavior as Splunk's
  documented override). Run the non-regression search above.
- Search-time precedence: this app's directory name sorts after `Splunk_TA_windows` in ASCII order.
  Check the result with `btool` on your stack.

## Prior art

- Splunk documents an override app (`Z_Splunk_TA_windows_override`, `KV_MODE = auto` on
  `source::XmlWinEventLog...`) for its own SPL2 XML-to-JSON pipeline template.
- Splunkbase 7366 "Add-on for Windows XML Events to JSON Cribl Pack" (Fulcrum Technology Solutions,
  archived, Splunk Enterprise only).
- Cribl packs for Windows events (Apache 2.0) document a manual props.conf in their README.
  No code from these sources is copied into this add-on.

## Support

Ali Zemour, ali.zemour@gmail.com. Community support, no SLA.

## Legal

Developed independently. Not affiliated with, endorsed or sponsored by Cribl, Inc.,
Microsoft Corporation or Splunk LLC. "Cribl" and "Cribl Stream" are trademarks of Cribl, Inc.;
"Windows" is a trademark of Microsoft Corporation; "Splunk" is a trademark of Splunk LLC.
They are referenced only to describe compatibility.

Licensed under the Apache License 2.0 (see LICENSE).

## License

Apache-2.0. Bundled libraries keep their own license.
