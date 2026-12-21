# Claude Code plugins by Kuba Bureau

This repository is a plugin marketplace for Claude Code. It holds no plugin code itself: each plugin lives in its own repository and has its own releases, and this file only lists them.

Add the marketplace once:

```
/plugin marketplace add kubabureau/claude-plugins
```

Then install what you need.

## Plugins

**Sodan** keeps a journal of your decisions in your own [kbdd](https://github.com/kubabureau/kbdd) bases and reads them before it advises. After installing, run `/sodan:setup`.

```
/plugin install sodan@kubabureau
```

Source: [kubabureau/sodan](https://github.com/kubabureau/sodan)

## Updates

Claude Code doesn't update plugins from third-party marketplaces by default. Turn on auto-update for this marketplace under `/plugin` → Marketplaces, or run `/plugin marketplace update kubabureau` now and then.
