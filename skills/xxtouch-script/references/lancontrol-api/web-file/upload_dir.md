# Upload Device Folder To Controller (LCC.web_file.upload_dir)

```lua
ok, err = LCC.web_file.upload_dir(local_path, remote_path, options?)
```

Call after [connecting](../core/connect.md). Use an absolute device path and a controller Assets path. The second argument is the final folder, including its name. Missing parents are created automatically. Empty folders and hidden files are preserved. Avoid root targets, symbolic links, special files and conflicting paths.

## Options

- `transfer` defaults to `"zip"`, which packs the folder and extracts it at the destination. Use `"files"` to transfer one file per request.
- `mode` defaults to `"normal"` and fails if the target exists. Use `"merge"` to add missing files, `"overwrite-merge"` to replace matching files while keeping others, or `"overwrite"` to replace the entire destination and remove extra files.
- `timeout` defaults to 60 seconds per request. [Retry settings](../core/set_retry_count.md) apply.
- `progress(info)` receives `phase` (scan, pack, transfer, unpack, commit, done), `side` (device or controller), `path`, `files_done`, `files_total`, `bytes_done`, `bytes_total` and optional `percent` (0–100). ZIP byte counts use compressed size. Individual transfers skip pack and unpack.

Returns true on success or false and an error message. The receiver stages all files before writing. A failed merge may have updated some files. Check the target before retrying an unconfirmed commit. Requires XXTouch after 20250914. Byte progress requires a version after 20260402.

[Cleanup and recovery](README.md#interrupted-transfers) run automatically. If recovery restores a missing destination, the default `normal` mode reports a conflict. Inspect that folder before selecting an overwrite mode.

## Example

```lua
local ok, err = LCC.web_file.upload_dir(XXT_HOME_PATH .. "/results", "/results/" .. device.udid(), {
    mode = "overwrite-merge",
    timeout = 120,
})
if not ok then error(err) end
```
