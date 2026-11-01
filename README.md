# myenv

rhi ecosystem configuration manager.

Part of the [rhi](https://rhi.zone) ecosystem.

## Overview

myenv generates per-tool config files from a central `myenv.toml` manifest. Tools never read `myenv.toml` directly - they only read their generated native configs.

```
myenv.toml  →  myenv generate  →  .reincarnate/config.toml
                               →  .dew/config.toml
                               →  .moonlet/config.toml
```

## The Manifest

```toml
# myenv.toml
[project]
name = "my-project"
version = "0.1.0"

[variables]
assets = "./assets"

[reincarnate]
source = "./dump/game.exe"
strategy = "gms2"
output = "{{assets}}/raw"

[dew]
pipeline = "src/pipelines/assets.dew"
input = "{{assets}}/raw"
output = "{{assets}}/processed"

[moonlet]
entry = "scripts/main.lua"
integrations = ["llm", "normalize"]
```

## Seeds

Starter templates for common workflows:

- **creation** - New project from scratch
- **archaeology** - Lifting legacy games
- **lab** - Full ecosystem sandbox

## License

MIT
