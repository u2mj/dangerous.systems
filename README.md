# dangerous.systems

CS-style script for Roblox. Single self-contained file - UI library, fonts and config folder are handled automatically on first run.

## Run

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/u2mj/dangerous.systems/main/dangerous.systems.lua"))()
```

Re-run the same line any time to get updates and to reload.

## Executor requirements

- `loadstring` + `game:HttpGet` (standard everywhere)
- `getcustomasset` - optional, enables custom bitmap fonts (falls back cleanly)
- `hookfunction` / `getrawmetatable` / `setreadonly` - movement engine and scan hardening; features degrade gracefully if missing

Config saves to the executor workspace under `dangerous/configs/`.

## Known issues (beta 017)

- AA pitch does not apply
- injected cases are local-only (skins > case opener); real store flow pending
