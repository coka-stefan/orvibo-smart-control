# MixPad Text Announcements and Audio Investigation

The `orvibo_smart_control.speak` service makes a MixPad speak arbitrary text through a dedicated ORVIBO app scene. Custom audio files and HTTP(S) audio URLs still have no known working protocol; the media player entity does not declare `PLAY_MEDIA` and cannot be used as a Home Assistant `tts.speak` target.

This feature was ported from the upstream project (maycode0-0/orvibo-smart-control). In this fork it has only been covered by offline tests; it has not yet been verified on real hardware.

## Prepare a dedicated scene

1. In the ORVIBO (HomeMate / Zhijia 365) app, open Smart / Scenes, create a new scene and add an action for the target MixPad.
2. Add exactly one "Voice announcement" action with some test text. The scene must not contain lights, music, or any other action.
3. Give the scene a unique name, for example `HA announcement`. Make sure no other scene in the same home uses that name. Save it and run it once manually.
4. Confirm that the panel speaks the text, then call the service below from Home Assistant in the default combined mode or in cloud-only mode.

Upstream reports that, on a MixPad 7 Ultra with firmware `5.4.5.500`, the official app scene speaks correctly.

## Calling from Home Assistant

After updating the integration and restarting Home Assistant, run this in Developer Tools → Actions:

```yaml
action: orvibo_smart_control.speak
data:
  scene_name: HA announcement
  message: Welcome home
```

`scene_name` must match the name saved in the app exactly, including spaces. When more than one ORVIBO config entry exists, also provide `entry_id` in `data` (or pick the entry in the UI selector). Automations may use templates in `message`, but the rendered result must be valid text.

The text rules follow the app's ordinary announcement editor: not empty, at most 300 UTF-16 units, and only CJK ideographs `U+4E00..U+9FA5`, ASCII letters, digits, whitespace and the punctuation `, . ! ?` (ASCII or the full-width forms U+FF0C, U+3002, U+FF01, U+FF1F). Emoji, SSML, apostrophes, hyphens, colons and other characters are rejected with an error; text is never truncated.

Each call first reads the latest scene configuration, then saves the new text, and only after a matching cloud success response executes the scene. The app keeps the last announcement text. Do not edit or run the dedicated scene from the app while a call is in progress; concurrent calls inside the integration are serialized, but edits from the app or other clients cannot be locked out. The integration never creates or deletes scenes, and it does not restore the previous text or music playback state.

Add `response_variable` to read the service response. A successful `stage: speech_scene_executed` means the cloud acknowledged the scene trigger; it does not prove that the panel actually spoke. If reading fails, nothing is written. If the update is not acknowledged, the scene is not triggered, but the cloud may already have saved the text. If execution is not acknowledged, the text stays saved and the scene may already have run. The integration never retries these writes automatically. After an execution timeout, check the panel before retrying manually to avoid a duplicate announcement. The announcement text is not written to the integration log or the service response; Home Assistant automation traces and the app scene may still store it.

## Evidence scope (upstream analysis)

- ORVIBO app APK `com.orvibo.homemate`, version `5.2.6.307`.
- APK SHA256: `6ea3f3eff41ad4657ca437d10c79022949a1f080af857a8800dc6b6819abac8c`.
- Read-only discovery on the upstream user's panel returned model `MixPadG7U`, software version `5.4.5.500`.
- That user confirmed the app offers a "Voice announcement" action for the device, and that manually running a test scene containing only that action makes the panel speak. This is real-device feedback for the official scene path only; requests sent by Home Assistant and arbitrary audio URLs were not verified.
- The APK was analyzed statically only and never executed. The panel was only probed for discovery, handshake and a limited service check: no login, playback, settings changes, scene creation or upgrades.

## Song control does not define an arbitrary audio URL format

Java music requests use `cmd=289`. The Flutter bridge forwards `musicInfo`, `curMusic` and `musicArr` unchanged, so their actual content has to be traced in the Dart models; a URL request cannot be built from field names alone.

Additional offline Blutter analysis matched Dart `3.9.2`, arm64 with compressed pointers, with the tool pinned at commit `4a60ac648bf448c5a7596437243bcd0b9376fdf0`. `libapp.so` SHA256 is `88e70f38c571382247223efd02f396803bd874e974c59efb2a24a7d46f3b93ec`.

| Path | Recovered serialization | Conclusion |
| --- | --- | --- |
| `playAndInsertSong`, `0x112e080` | `musicInfo=HMMusicSearchItem.toJson()`, 19 fields | Song ID and metadata; no audio URL/path field |
| `playAssignSong`, `0x1127e44` | `curMusic?.toJson()`, `musicArr.map(toJson)` | Dynamic selector confirmed from the snapshot; no separate URL input |
| `playMusicType`, `0x12e6bf8` | `HmMusicProperty.toJson()`, 16 fields | Song ID, state and cover art; no audio URL/path field |

`picUrl` and `imageUrl` are cover art. `MixPadLocal=10000` is the source ID of the device's local song list; there is no evidence that it accepts an arbitrary file path or HTTP address. This does not prove the firmware cannot play URLs, but it is not enough to implement `{url: ...}`, put a URL in `musicId`, or treat a cover field as a playback source.

Java bridge REA evidence:
`ev_4c06e36504ac42a4f3c38c20b0b9a9d6b5b9cdefc5c781f87777a65732d5460b`,
`ev_297fca4f27b7a3e8d9fdf2b4d8bb30fce62619951a9107e46e240360266e84cf`.
The Dart addresses come from separate Blutter output and have no REA evidence IDs.

## Implemented scene text protocol

The native `MixPadVoiceAnnouncementsFragment.t7` builds an Action with `command="tts play"` and `actionName=name=<text>`, then returns it to the scene editor through an Intent. A SceneBind carrying these values is serialized through `core.c.D → util.d3.f → util.d3.g` and saved with `cmd=194` as `sceneBindList[].order` and `sceneBindList[].actionName`.

That is a scene binding save request; no interface for immediately executing a single text Action was confirmed. The ordinary `cmd=15` control method does not serialize the text field, so it cannot be reused for this. Not every intermediate UI branch from the Activity result to the SceneBind has been traced. The nested `action` channel was also traced: the thing-model execution method can build `{name,arg?,value?}`, and there is a generic channel that accepts a JSONObject, but neither has been linked to `tts play` text. A channel being able to carry JSON is not enough to define a TTS format. Evidence:
`ev_079631bebc678dffba16370650280e04cd6fefb5e58c257bd4a56798df2d3ca6`,
`ev_7a9330db6db76bbad9e21b2956ae8c65a8d94d7e7ecb1a5844e2a369b31a5781`.

Executing a saved scene is built by `core.c.R0` as `cmd=197` with `sceneNo`, `userName` and `triggerType`, plus `sceneId` when the local database has a valid one. It triggers an existing scene by number and carries no replaceable announcement text. REA evidence:
`ev_eaee555f08a7da85e6f7dc302a6a47ef7c5433a73dff2e2e0f1d6a391dc12cfb`.
The manual execution branch of `smartscene.manager.j.x` passes `triggerType=0`. Evidence:
`ev_474774c4d094408dd2684f22c805cb33c005ea828f870c8d46c723efcb26fe3f`.

Editing an existing scene action is done by `core.c.l2` with `cmd=195`, `sceneNo` and `sceneBindList`; the action serialization includes `sceneBindId`. This updates the stored scene content; it is not temporary playback. Evidence: `ev_a7d61d1efcd9a606b550f216f2bebca8caa14260091cc3fecb3229c65aada0f8`.

The service implements `cmd=195 → cmd=197`. It updates only the single ordinary `tts play` binding of the named scene and confirms each step with a matching `serial/uniSerial`. Scenes with any other active action are refused, and missing, duplicate or incomplete scene data aborts the call. `SceneBind` is read through Gson: the integer tag of an ordinary binding and the Action's integer fields default to zero, and the no-argument `Action` constructor initializes `themeId` to an empty string. The write uses the same fields and defaults as the official `d3.g` serializer and changes only the announcement text. Constructor and field-type evidence:
`ev_327cae4c592f14889c4e4d81174baa4ff4605487146c8e539b78768f181e65ad`,
`ev_246a86795c875836b7b816629c9badcf142ab4502980796831a797960e425d48`,
`ev_bd74b757c9595c9831491ea083f2e2804de6f8ddff3ec354885682eab95dd1a4`,
`ev_ba00ae86158ea61a6475617e90331c1f0e7cba7f4c22be202957a8ff131e4ff9`.

The ordinary editor `k7` sets `InputFilter.LengthFilter(300)`, `u7` counts against `/300` (personalized phrase type 3 uses `/20` and is not used here), `Z6` uses Java `String.length()`, and `f7` validates with the `util.m2.g` character regex. REA evidence:
`ev_c6beb5b571ddd292ebd271c4174a2cd623ea5a6b0e776723e1f84460f76c82fd`,
`ev_22a6374537d56a4c7a4e0d58f5274438cb96b114affd323447d710335e7588bf`,
`ev_c5118a2ce625d5aab10d2b65eac85916e2aacc24aa36d6ebe3940088245fe2fc`,
`ev_9b11501eb960f4caf87b19a7d2924a4338d3cb99109967b2066d6dcf07cdb738`.
The character regex was cross-checked against a static constant in the APK DEX as `[0-9a-zA-Z\u4e00-\u9fa5\s\uff0c\u3002\uff01\uff1f,.!?]+` (full-width punctuation shown as escapes); this was a separate read-only parse with no REA evidence ID.

REA evidence:
`ev_0f77acc816696864939f878534ee81a3157e8167e3a772f3bfd779098aac84f5`,
`ev_db3e111e534a83a56889baec893498c0f026b0ac0ba3304bb709b54707a49c4d`,
`ev_eab364e15176794fb2d239872e64f367fe8b63a5da6ca442c951decb7b871cda`,
`ev_2c16a913b121417457d5b81e0d0692f54401c8e0005b329c4835d2b3362c3887`.

## Other entry points and open questions

The APK's voice web entry points go to `/commercial/voice`, `/commercial/intercom` and `/commercial/broadcast`. After finding the current China-region host through public domain discovery, the scripts behind these three pages were read statically. The page components show intercom and broadcast descriptions, illustrations and tips; `methods` is empty and no custom audio or text sending format was found. REA parsed these three scripts but did not recover their Webpack modules, and other scripts were not analyzed, so this does not prove that the site has no such interface.

A limited port scan and SSDP/mDNS discovery against the panel also found no DLNA, AirPlay or Google Cast receiver. These results depend on the chosen ports, discovery timeouts and network filtering and do not prove the device lacks such support.

Open questions: the receiving format for custom audio URLs/files, and real-device results for scene updates and execution sent from Home Assistant. The text service is not a replacement for audio file playback, so no matching media feature flag is added.
