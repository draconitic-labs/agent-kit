# Draconitic Agent Kit

Draconitic Agent Kit adds six skills to coding agents. Three run locally in Python. One searches public records online, and two use Flintglade programs that you install separately.

## Choose a package

### Draconitic Workbench

These tools use Python 3.10 or newer and its standard library. They read the files you name and make no network requests.

- **Evidence Pack** copies selected files into a bundle and records a SHA-256 hash for each file. You can check the bundle against that list later. It refuses symbolic links, paths outside the chosen root, existing output paths and common credential locations, even when you select one as the root.
- **Manifest Review** lists the permissions a browser extension requests and the sites it can reach. Supply an earlier manifest to see what changed in permissions, content scripts, content security policy, external connections and resources exposed to web pages.
- **Snapshot Diff** compares two JSON documents. Each change includes a JSON Pointer to the value. It compares decimals exactly and distinguishes `true` from `1` and a missing field from `null`.

### Draconitic Agents

**Public Evidence** queries dated records through six read-only tools at [agents.draconitic.com](https://agents.draconitic.com/mcp). You can search records, list datasets, check a package identifier or find revisions since a date. Two further checks tell you whether a citation belongs to a record and whether a quoted passage matches.

Tool arguments go to Draconitic Labs. Use public queries and keep private documents and credentials out of them. See [Privacy](docs/PRIVACY.md) and [Terms](docs/TERMS.md).

### Flintglade Product Adapters

Both skills use separately licensed programs that must already be installed.

- [Greenlit Goods](https://github.com/flintglade-tools/greenlit-goods) checks a Google Merchant Center feed with `greenlit audit`. With `greenlit fix`, it writes repairs to a new file.
- [Proscenium](https://github.com/flintglade-tools/proscenium) builds repeatable webhook scenarios and runs them against a receiver on the same computer.

## Build and install

From the repository root, run the build with Python 3.10 or newer. **Each build replaces `dist/`**, so move anything you want to keep out of that folder first.

```bash
python3 scripts/build.py
```

The build creates a ZIP for each plugin and skill, a marketplace ZIP, an unpacked marketplace in `dist/marketplace` and a `SHA256SUMS` file. The same versions of Python and zlib produce byte-identical archives.

To install Workbench in Claude Code, replace `/path/to/agent-kit` with your checkout's full path.

```bash
claude plugin marketplace add /path/to/agent-kit/dist/marketplace
claude plugin install draconitic-workbench@draconitic
```

[Installation and removal](docs/INSTALL.md) covers Claude Code, Codex, Grok Build, ZCode, Cursor, Gemini CLI and standalone archives for other tools that support Agent Skills.

## Check a build

Run the tests, then install the validation dependencies in a virtual environment.

```bash
python3 -m unittest discover -s tests -v
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/python scripts/validate.py
```

The validator checks each manifest, skill header and archive. To check the Agent Plugins schemas too, save the [plugin schema](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json) as `plugin-schema.json` and the [MCP schema](https://agent-plugins.org/schemas/1.0.0/mcp.schema.json) as `mcp-schema.json` in the same directory. Pass that directory to the validator with `--schema-dir DIR`.

Two optional checks use other programs or the network.

- `scripts/check_native.py [receipt.json]` installs and checks the packages with any available `claude`, `codex` and `grok` commands. It uses temporary configuration directories and runs no model.
- `scripts/smoke_remote.py` calls each public read tool once. [The registry entry](integrations/mcp-registry/server.json) describes this remote service using the [Model Context Protocol registry schema](https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json) and Streamable HTTP.

## License

The kit uses the [MIT License](LICENSE). Greenlit Goods and Proscenium have their own licenses.
