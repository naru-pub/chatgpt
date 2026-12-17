# Naru

Work on your [Naru](https://naru.pub) website from a conversation with ChatGPT or Codex.
Naru hosts personal websites at `<name>.naru.pub` or your own domain. With this
plugin, your assistant can look through your site's files, edit and add pages, upload
images, and add things visitors can use, such as a guestbook, a blog or comments,
saved with the Naru Data SDK.

## What's inside

- **Naru connector** (`https://naru.pub/mcp`): eighteen tools that reach the site
  of the account you connect. Changes are published as soon as they are made.

  | Permission                  | Tools                                                                                                                                                |
  | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
  | Anyone connected            | `get_sdk_reference`                                                                                                                                  |
  | Read                        | `get_site`, `list_files`, `read_file`, `list_collections`                                                                                            |
  | Change                      | `write_file`, `edit_file`, `import_file`, `create_upload_url`, `finish_upload`, `move_file`, `delete_file`, `delete_folder`, `configure_collections` |
  | Database documents          | `list_documents`, `get_document`                                                                                                                     |
  | Database documents + change | `set_document`, `delete_document`                                                                                                                    |

- **`naru` skill**: how Naru sites work, how to change files without losing
  what's already there, and how to store data with the Naru Data SDK 1.1.0.

## Use it

For ChatGPT and Codex, install the existing private or published Naru plugin
and complete its OAuth connection. The public directory submission is still in
preparation; this repository does not itself publish or authenticate the plugin.
For directory submission, use the ChatGPT ZIP built below.

Choose read-only or editing access, then ask, for example, “Add a guestbook to
my Naru homepage” or “Make my about page match the style of the home page.”
Database documents, which can hold what your visitors wrote, are a separate
permission that stays off unless you turn it on.

Any Naru account can connect and work on its site's files. The site's database
(collections and documents) needs the Naru supporter plan. You can disconnect
apps on your [Naru account page](https://naru.pub/account). See
[Naru's AI app guide](https://naru.pub/docs/ai).

## Repository and package

- `plugin.json`: portable metadata, the listing, and public review cases. It is
  the authoritative ChatGPT source.
- `mcp.json`: the Naru connector and its OAuth settings.
- `skills/naru/`: the workflow and pinned Data SDK 1.1.0 reference.
- `assets/`: branding.
- `docs/chatgpt-submission.md`: review status and remaining submission steps.

Build the package from the committed tree with `git archive`:

```sh
v=$(sed -n 's/.*"version": "\(.*\)".*/\1/p' plugin.json); mkdir -p dist
git archive --prefix=naru/ -o dist/naru-chatgpt-$v.zip HEAD LICENSE README.md skills assets plugin.json mcp.json
```

The output is `dist/naru-chatgpt-<version>.zip`. Generated ZIPs and recordings
are not committed. Version 1.1.0 unified the ChatGPT and Claude sources, and
version 1.2.0 covered the connector's tools at the time and Data SDK 1.1.0.

The Claude plugin, with the same skill, is in
[naru-pub/claude](https://github.com/naru-pub/claude). Keep the
two skills and versions in step.

## Data

The plugin itself stores nothing and runs no code on your computer. Through the
connector, the assistant sends naru.pub the file paths and file contents it reads and
writes on your site, the collections it declares and, if you allow database
documents, the documents it reads and writes, and nothing else. Documents can
hold what your site's visitors wrote, and those go to your assistant when it
reads them. Naru keeps your site's files and database, a record
of each connection (the app's name, when it was connected and last used), and
hashes of its tokens until you disconnect. Naru doesn't receive your
conversations with your assistant. See [Naru's privacy policy](https://naru.pub/privacy).

## License

MIT. See [LICENSE](LICENSE).
