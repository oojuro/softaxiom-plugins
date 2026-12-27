# Soft Axiom plugins

Plugins that connect AI apps to [Soft Axiom Drive](https://softaxiom.com), where your files are read, filed and searchable.

| Plugin | What it does |
| --- | --- |
| [softaxiom](plugins/softaxiom) | Find and cite files, save a note, and manage a file from Claude |

In Claude Code:

```text
/plugin install softaxiom --marketplace oojuro/softaxiom-plugins
```

You need a Soft Axiom account. The plugin holds no keys and runs no code of its own: it points Claude to `https://softaxiom.com/mcp` and you sign in there. See the [privacy policy](https://softaxiom.com/privacy).

Licensed under [Apache-2.0](LICENSE).
