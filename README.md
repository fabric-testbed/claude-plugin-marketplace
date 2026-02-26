![License](https://img.shields.io/github/license/fabric-testbed/claude-plugin-marketplace.svg?logo=apache&color=blue&label=License)
![Contributors](https://img.shields.io/github/contributors-anon/fabric-testbed/claude-plugin-marketplace?color=green&label=Contributors)

## Usage

There are two ways to use the FABRIC Testbed Claude Code Plugin Marketplace:

1. To use plugins from the marketplace from within Claude Code, run the following commands:

```bash
/plugin marketplace add fabric-testbed/claude-plugin-marketplace
/plugin install fablib@fabric-testbed
```

2. Modify your `.claude/settings.json` file to include the following:

```json
{
  "extraKnownMarketplaces": {
    "fabric-testbed": {
      "source": {
        "source": "github",
        "repo": "fabric-testbed/claude-plugin-marketplace"
      }
    }
  },
  "enabledPlugins": {
    "fablib@fabric-testbed": true
  }
}
```

## Plugins

| Plugin | Description |
|--------|-------------|
| [fablib](https://github.com/fabric-testbed/claude-plugin-marketplace/tree/main/plugins/fablib) | A plugin for creating and managing FABRIC testbed experiments with Claude Code. |

## Funding

Funded by the National Science Foundation (NSF), the Department of Energy (DOE), and other agencies.
