# Packing and File Structure

[Back to Home](./Home-EN.md)

## Where the IDE stores mods

All mods are stored in:

`Documents/JuneModTools/mods`

Structure of one mod:

```text
Documents/JuneModTools/mods/<GUID>/
├─ unpack/
├─ pack/
├─ translate/
└─ backups/
```

## What each folder means

- `unpack/` - editable mod files;
- `pack/` - packed mod archive;
- `translate/` - service folder;
- `backups/` - backup copies.

## Saving

On `Save`, the IDE:

- creates a backup of `unpack/`;
- saves `mod.json`;
- saves Lua files;
- updates the mod in the local list.

## Auto-save

By default, auto-save runs every `5 minutes` when enabled in settings.

## Packing

When you click `Pack`, the IDE first saves the mod and then creates:

`Documents/JuneModTools/mods/<GUID>/pack/<GUID>.zip`

## Working with archive-only mods

If a mod only has an archive in `pack/`, the IDE can automatically unpack it when opened.

## Mod statuses

- `Unpacked only`
- `Packed only`
- `Packed and unpacked`
