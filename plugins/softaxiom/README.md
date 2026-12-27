# Soft Axiom Drive for Claude

Find a file in your Soft Axiom Drive, check a detail against the original page, or save a note you choose. This plugin connects to the hosted Drive service. It requires a Soft Axiom account and network access.

## Try it

- `/softaxiom:find-file Which page of the garden plan lists the planting dates?`
- `/softaxiom:save-note Save this as garden.md in Soft Axiom Drive: Start basil indoors in March.`
- `/softaxiom:manage-file Rename garden.md to planting-notes.md in Soft Axiom Drive.`

The first command searches and reads matching files. The second writes text to your Drive and can use storage and daily allowances. Invoke save and file management explicitly. The third command renames a selected file. For a text edit, try `/softaxiom:manage-file Change March to April in planting-notes.md`. Text edits up to 200 KiB preserve the previous version as a separate file in the same folder and count toward storage and daily limits. Editing text, moving files to Trash and restoring them require server support and a connection with those permissions. Files in Trash are permanently removed after 30 days. Check the destination before granting access.

## Connection and privacy

Sign in through the OAuth prompt for [Soft Axiom](https://softaxiom.com) when Claude connects. The bundled MCP configuration points to `https://softaxiom.com/mcp`. Search terms and selected note text go to Soft Axiom. Retrieved excerpts and file details enter the Claude conversation. The server can offer additional file operations beyond these three skills. Review the permissions Claude requests and approve only intended actions.

Use the MCP connection controls to reconnect if sign-in expires. You can revoke the connection in Soft Axiom's connected apps. Disconnecting leaves saved files in Drive. Never paste access tokens into chat.

## Install from Claude Code

Install with

```text
/plugin install softaxiom --marketplace oojuro/softaxiom-plugins
```

From the repository root, run `claude --plugin-dir ./plugins/softaxiom`. Use `/mcp` to check the server. If you already configured the same server manually, use a single connection to avoid duplicate tools.

The plugin is licensed under [Apache-2.0](LICENSE).
