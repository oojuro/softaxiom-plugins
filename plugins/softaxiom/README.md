# Soft Axiom Drive for Claude

Find a file in your Soft Axiom Drive, check a detail against the original page, or save a note you choose. This plugin connects to the hosted Drive service. It requires a Soft Axiom account and network access.

## Try it

| Skill | Example request |
| - | - |
| find-file | Which page of the garden plan lists the planting dates? |
| save-note | Save this as a note called Garden in Soft Axiom Drive: Start basil indoors in March. |
| manage-file | Rename my Garden note to Planting notes in Soft Axiom Drive. |

The find-file skill searches and reads matching files. Claude can use it when you ask about a file.

The save-note skill writes text to your Drive and can use storage and daily allowances. The manage-file skill renames, moves or edits one file you choose, moves it to Trash, or restores it. Claude uses these two only when you start them yourself.

Text edits up to 200 KiB keep the previous version as a separate file in the same folder and count toward storage and daily limits. Editing text, moving files to Trash and restoring them require server support and a connection with those permissions. Files in Trash are permanently removed after 30 days. Check the destination before granting access.

## Connection and privacy

Sign in to [Soft Axiom](https://softaxiom.com) when Claude asks you to connect. The plugin connects only to the Soft Axiom server. Search terms and selected note text go to Soft Axiom. Retrieved excerpts and file details enter the Claude conversation. The server can offer additional file operations beyond these three skills. Review the permissions Claude requests and approve only intended actions.

Reconnect from your Claude connections if sign-in expires. You can revoke the connection in Soft Axiom's connected apps. Disconnecting leaves saved files in Drive. Never paste a password into chat.

If you already added Soft Axiom as a connector, use a single connection to avoid duplicate tools.

## Help

See the [connection guide](https://softaxiom.com/docs/mcp) or [contact support](https://softaxiom.com/support).

The plugin is licensed under [Apache-2.0](LICENSE).
