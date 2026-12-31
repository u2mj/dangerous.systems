# dangerous.systems

Early Beta, Please expect bugs, for issues contact me on discord.

## Run

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/u2mj/dangerous.systems/main/dangerous.systems.lua"))()
```

Re-run the same line any time to get updates and to reload.

## Executor requirements

- `loadstring` + `game:HttpGet`
- `getcustomasset` 
- `hookfunction` / `getrawmetatable` / `setreadonly`

Config saves to the executor workspace under `dangerous/configs/`.

## Known issues (beta 017)

- AA pitch does not apply
- injected cases are local-only (skins > case opener); real store flow pending
