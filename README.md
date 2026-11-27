# server-mods

The exact mods this Minecraft 1.21.1 server (Youer / NeoForge 21.1.252) runs, plus the
signed list the control panel checks before every start.

## What is here

| Path | What it is |
|---|---|
| `mods/` | The 57 jar files the server loads |
| `mods.sha256` | SHA-256 of every jar, in `sha256sum` format |
| `MODS-NOTICE.md` | The licence each jar declares, and which ones are custom builds |

## How the server uses `mods.sha256`

The panel (`ServerGUI.jar`) downloads

```
https://raw.githubusercontent.com/maxim1470/server-mods/main/mods.sha256
```

when you press **Check mods**, keeps a copy next to the server, and compares the hashes of
`mods/*.jar` with it. Every **Start** also runs that comparison first and lists anything
that is added, missing or changed — so a jar that quietly changed cannot go in unnoticed.

`mods.sha256` is the reference. If it is out of date, the check is meaningless.

## Updating the pack

1. Add or remove jars in the server's `mods` folder.
2. Regenerate the list on the server PC:

   ```
   cd mods
   sha256sum *.jar > ../mods.sha256
   ```

3. Commit the new jars and the new `mods.sha256` here.
4. In the panel press **Check mods** — it pulls this list and reports the difference.

## Checking by hand

```
sha256sum -c mods.sha256
```

## Licences

See `MODS-NOTICE.md`. The repository's own `LICENSE` is unchanged.
