# Viseme patch for edge-tts

This fork adds **Viseme** event emission to `edge-tts`, matching the Azure
Speech SDK's `viseme_received` event. Microsoft's TTS service already sends
viseme metadata over the WebSocket — upstream `edge-tts` just doesn't request
or parse it.

## What changed

Two files, ~8 lines total:

| File | Change |
|---|---|
| `src/edge_tts/communicate.py` | Add `visemeEnabled:"true"` to WebSocket handshake; parse `Viseme` metadata type into a TTSChunk |
| `src/edge_tts/typing.py` | Add `"Viseme"` to the `TTSChunk.type` Literal |

The viseme IDs follow the [Azure Speech viseme schema](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/how-to-speech-synthesis-viseme) (0-21).

## Usage

```python
import asyncio, json
from edge_tts import Communicate

async def main():
    c = Communicate("Hello world", "en-US-AvaNeural")
    visemes = []
    with open('out.mp3', 'wb') as f:
        async for chunk in c.stream():
            if chunk["type"] == "audio":
                f.write(chunk["data"])
            elif chunk["type"] == "Viseme":
                visemes.append({
                    "viseme_id": int(chunk["text"]),
                    "offset_ms": chunk["offset"] / 10000,
                })
    json.dump(visemes, open('visemes.json', 'w'), indent=2)
    print(f"Got {len(visemes)} visemes")

asyncio.run(main())
```

Output:
```json
[
  {"viseme_id": 0,  "offset_ms": 100.0},
  {"viseme_id": 12, "offset_ms": 150.0},
  {"viseme_id": 4,  "offset_ms": 237.5},
  {"viseme_id": 14, "offset_ms": 287.5},
  {"viseme_id": 8,  "offset_ms": 400.0}
]
```

## Install from this fork

```bash
pip install git+https://github.com/phongcoiydbg99/edge-tts.git@viseme
```

## Branch layout

- `master` — mirrors upstream `rany2/edge-tts` (auto-synced weekly)
- `viseme` — `master` + viseme patch (auto-rebased weekly)

## Sync workflow

`.github/workflows/sync-upstream.yml` runs every Monday at 00:00 UTC:
1. Fast-forwards `master` from `upstream/master`
2. Rebases `viseme` onto new `master`
3. On rebase conflict → opens an issue with instructions for manual fix

## Manual sync (if needed)

```bash
git fetch upstream
git checkout master && git merge --ff-only upstream/master && git push
git checkout viseme && git rebase master && git push --force-with-lease
```
