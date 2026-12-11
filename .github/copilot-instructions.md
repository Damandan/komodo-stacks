# Komodo resource workflow

- Treat `komodo_dsm.toml` as the source of truth for Komodo resources managed by the `Damandan` ResourceSync.
- When a task changes a Komodo resource object, especially the `Damandan` Repo or ResourceSync, make the change through Komodo's UI or API. Do not edit the live resource outside Komodo.
- The `Damandan` ResourceSync is configured for Managed Mode and targets the single file `komodo_dsm.toml`. In Managed Mode, Komodo writes UI changes back to that file and commits them to the linked GitHub repository.
- Before changing resources, verify the ResourceSync is still managed, targets this repository and file, and has a valid Git Account configured for write-back. After the change, verify the GitHub commit exists and the ResourceSync has no pending changes.
- If write-back credentials are missing or invalid, ask the user to configure them directly in Komodo before making a resource change. Do not claim a change was published unless the GitHub commit is verified.
- Never put GitHub tokens in this repository, in a Git remote URL, or in chat. Keep credentials in Komodo's Git Account management and keep the local Git remote credential-free.
