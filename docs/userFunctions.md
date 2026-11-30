---
layout: default
title: User Functions
nav_order: 4
---

# Autosave Restore: User-Callable Functions
{: .no_toc}

This page documents the user-callable functions in the Autosave module. These
functions let you configure, control, and monitor save and restore operations.
Most are callable from the IOC shell; a few are C-API functions used by other
code (noted where applicable).

## Table of contents
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Configuration Functions

### save_restoreSet_DatedBackupFiles
---

Controls whether backup files are dated or overwritten.

```
save_restoreSet_DatedBackupFiles(ok)
```

When enabled, backup files are named with date-time stamps (e.g.
`xxx.sav_YYMMDD-HHMMSS`) and are never overwritten. When disabled, backup files
are named `xxx.sav.bu` and overwritten on each reboot. If a save file is
restored in both pass 0 and pass 1, the backup file is written only during
pass 0.

```bash
save_restoreSet_DatedBackupFiles(1)
```

| Parameter | Type | Description |
| - | - | - |
| ok | int | If non-zero, use date-time stamped backup file names. If zero, overwrite `xxx.sav.bu`. |

<br>

### save_restoreSet_periodicDatedBackups
---

Enables periodic creation of dated backup files.

```
save_restoreSet_periodicDatedBackups(periodInMinutes)
```

Creates a dated backup at a fixed interval, independent of reboot-triggered
backups, which is useful for maintaining a time-series of backups.

{: .note }
> Requires `save_restoreSet_DatedBackupFiles(1)` to also be set.

```bash
save_restoreSet_periodicDatedBackups(60)
```

| Parameter | Type | Description |
| - | - | - |
| periodInMinutes | int | Interval in minutes between dated backups. Greater than 0 enables; 0 or negative disables. |

<br>

### save_restoreSet_NumSeqFiles
---

Sets the number of sequenced backup files to maintain.

```
save_restoreSet_NumSeqFiles(numSeqFiles)
```

Sequence files are named `xxx.sav0`, `xxx.sav1`, and so on.

```bash
save_restoreSet_NumSeqFiles(3)
```

| Parameter | Type | Description |
| - | - | - |
| numSeqFiles | int | Number of sequence files (0-10). |

<br>

### save_restoreSet_SeqPeriodInSeconds
---

Sets the time interval between sequenced backups.

```
save_restoreSet_SeqPeriodInSeconds(period)
```

```bash
save_restoreSet_SeqPeriodInSeconds(600)
```

| Parameter | Type | Description |
| - | - | - |
| period | int | Time in seconds between sequence files. Minimum 10. |

<br>

### save_restoreSet_RetrySeconds
---

Sets the delay between a failed save-file write and the retry.

```
save_restoreSet_RetrySeconds(seconds)
```

```bash
save_restoreSet_RetrySeconds(60)
```

| Parameter | Type | Description |
| - | - | - |
| seconds | int | Time in seconds between a failed write and the retry. Minimum 10. Default: 60. |

<br>

### save_restoreSet_CallbackTimeout
---

Sets the time interval between forced save-file writes.

```
save_restoreSet_CallbackTimeout(timeout)
```

Ensures files are written even if the normal trigger mechanism fails.

```bash
save_restoreSet_CallbackTimeout(-1)
```

| Parameter | Type | Description |
| - | - | - |
| timeout | int | Time in seconds between forced writes. -1 means never force writes. |

<br>

### save_restoreSet_CAReconnect
---

Controls whether autosave periodically retries connecting to PVs.

```
save_restoreSet_CAReconnect(ok)
```

```bash
save_restoreSet_CAReconnect(1)
```

| Parameter | Type | Description |
| - | - | - |
| ok | int | If non-zero, retry connecting to disconnected PVs every 60 seconds. |

<br>

### save_restoreSet_IncompleteSetsOk
---

Controls behavior when PV connections are missing.

```
save_restoreSet_IncompleteSetsOk(ok)
```

```bash
save_restoreSet_IncompleteSetsOk(1)
```

| Parameter | Type | Description |
| - | - | - |
| ok | int | If non-zero (default), restore incomplete save files and overwrite them even when some PVs are disconnected. |

<br>

### save_restoreSet_FilePermissions
---

Specifies file permissions for new .sav files.

```
save_restoreSet_FilePermissions(permissions)
```

The value is passed directly to `open()` and `fchmod()`.

```bash
save_restoreSet_FilePermissions(0640)
```

| Parameter | Type | Description |
| - | - | - |
| permissions | int | File permission bits (e.g. 0640 for rw-r-----). |

<br>

### save_restoreSet_NFSHost
---

Specifies the NFS host for file operations.

```
save_restoreSet_NFSHost(hostname, address)
```

Allows autosave to manage its own NFS mount and recover from stale file
handles.

{: .note }
> Only available on vxWorks and RTEMS.

```bash
save_restoreSet_NFSHost("oxygen", "164.54.49.4")
```

| Parameter | Type | Description |
| - | - | - |
| hostname | string | Host name of the NFS server. |
| address | string | IP address of the NFS server. |

<br>

### save_restoreSet_status_prefix
---

Sets the prefix for status PVs.

```
save_restoreSet_status_prefix(prefix)
```

Requires loading `save_restoreStatus.db` with the same prefix.

{: .important }
> Must be called before the first `create_xxx_set()`.

```bash
save_restoreSet_status_prefix("xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| prefix | string | Prefix string for status PVs (e.g. "xxx:"). |

<br>

### save_restoreSet_UseStatusPVs
---

Controls whether status PVs are used.

```
save_restoreSet_UseStatusPVs(ok)
```

{: .important }
> Should be called before the first `create_xxx_set()`.

```bash
save_restoreSet_UseStatusPVs(1)
```

| Parameter | Type | Description |
| - | - | - |
| ok | int | If non-zero, status PVs are updated. |

<br>

### set_saveTask_priority
---

Sets the priority of the save_restore task.

```
set_saveTask_priority(priority)
```

```bash
set_saveTask_priority(50)
```

| Parameter | Type | Description |
| - | - | - |
| priority | int | Task priority value. |

**Returns:** 0 on success.

<br>

## Save Set Management Functions

### create_monitor_set
---

Creates a save set that writes files when PVs change.

```
create_monitor_set(request_file, period [, macrostring])
```

Reads the request file, connects to its PVs, and writes a save file when a
monitored PV changes, checked no more often than `period` seconds. If called
with no arguments, starts the save task without creating a save set. The macro
string can include `SAVEPATHPV` and `SAVENAMEPV` to override default paths and
names.

{: .important }
> Call after `iocInit`. The request file must already exist on disk; generate
> info-node request files with `makeAutosaveFiles` before `iocInit`.

```bash
create_monitor_set("auto_settings.req", 30, "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| period | int | Time in seconds between checks for changes. |
| macrostring | string | Optional. Macro substitutions (e.g. "P=xxx:"). |

**Returns:** 0 on success.

<br>

### create_periodic_set
---

Creates a save set that writes files at regular intervals.

```
create_periodic_set(request_file, period [, macrostring])
```

```bash
create_periodic_set("auto_settings.req", 300, "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| period | int | Time in seconds between saves. |
| macrostring | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### create_triggered_set
---

Creates a save set that writes files when a trigger PV changes.

```
create_triggered_set(request_file, trigger_channel [, macrostring])
```

```bash
create_triggered_set("auto_settings.req", "xxx:saveTrigger", "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| trigger_channel | string | Name of the PV that triggers saves. |
| macrostring | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### create_manual_set
---

Creates a save set that writes files only when manually requested.

```
create_manual_set(request_file [, macrostring])
```

```bash
create_manual_set("auto_settings.req", "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| macrostring | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### manual_save
---

Manually saves the current PV values for a request file.

```
manual_save(request_file)
```

```bash
manual_save("auto_settings.req")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |

**Returns:** 0 on success.

<br>

### manual_save (extended)
---

Saves PV values with an optional alternative file name and completion callback.

```
manual_save(request_file, save_file, callbackFunction, puser)
```

Used by the configMenu implementation.

{: .note }
> This is a C-API function, not an iocsh command.

```c
manual_save("scan1Menu.req", "scan1_myConfig.cfg", myCallback, myUserArg);
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| save_file | string | Alternative save file name. |
| callbackFunction | callbackFunc | Function called when the save completes. |
| puser | void * | User pointer passed to the callback. |

**Returns:** 0 on success.

<br>

### reload_manual_set
---

Changes the PVs associated with a manual save set.

```
reload_manual_set(request_file [, macrostring])
```

```bash
reload_manual_set("auto_settings.req", "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| macrostring | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### reload_monitor_set
---

Changes the PVs and period for a monitor save set.

```
reload_monitor_set(request_file, period [, macrostring])
```

```bash
reload_monitor_set("auto_settings.req", 60, "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| period | int | New time period in seconds. |
| macrostring | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### reload_periodic_set
---

Changes the PVs and period for a periodic save set.

```
reload_periodic_set(request_file, period [, macrostring])
```

```bash
reload_periodic_set("auto_settings.req", 120, "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| period | int | New time period in seconds. |
| macrostring | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### reload_triggered_set
---

Changes the PVs and trigger for a triggered save set.

```
reload_triggered_set(request_file, trigger_channel [, macrostring])
```

```bash
reload_triggered_set("auto_settings.req", "xxx:newTrigger", "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| trigger_channel | string | New trigger PV name. |
| macrostring | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### remove_data_set
---

Deletes a save set.

```
remove_data_set(request_file)
```

```bash
remove_data_set("auto_settings.req")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |

**Returns:** 0 on success.

<br>

### set_savefile_name
---

Changes the save file name for an existing save set.

```
set_savefile_name(request_file, save_file)
```

```bash
set_savefile_name("auto_settings.req", "custom_settings.sav")
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |
| save_file | string | New save file name. |

**Returns:** 0 on success.

<br>

## File Path Functions

### set_requestfile_path
---

Specifies directories to search for request files.

```
set_requestfile_path(path [, pathsub])
```

Call multiple times to specify multiple directories; they are searched in the
order specified. If never called, the current working directory is searched.

```bash
set_requestfile_path(startup, "")
set_requestfile_path(startup, "autosave")
```

| Parameter | Type | Description |
| - | - | - |
| path | string | Base path. |
| pathsub | string | Optional. Subdirectory appended to the base path. |

**Returns:** 0 on success.

<br>

### set_savefile_path
---

Specifies the directory for save files.

```
set_savefile_path(path [, pathsub])
```

Can be called at any time. If autosave is managing its own NFS mount, this
specifies the mount point.

```bash
set_savefile_path(startup, "autosave")
```

| Parameter | Type | Description |
| - | - | - |
| path | string | Base path. |
| pathsub | string | Optional. Subdirectory appended to the base path. |

**Returns:** 0 on success.

<br>

## Restore Functions

### set_pass0_restoreFile
---

Specifies a file to restore before record initialization.

```
set_pass0_restoreFile(save_file [, macroSubstitutions])
```

Call multiple times to specify multiple files. If the file name begins with
"/", the path is used as specified; otherwise the path from
`set_savefile_path()` is prepended.

```bash
set_pass0_restoreFile("auto_positions.sav", "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| save_file | string | Name of the save file. |
| macroSubstitutions | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### set_pass1_restoreFile
---

Specifies a file to restore after record initialization.

```
set_pass1_restoreFile(save_file [, macroSubstitutions])
```

```bash
set_pass1_restoreFile("auto_settings.sav", "P=xxx:")
```

| Parameter | Type | Description |
| - | - | - |
| save_file | string | Name of the save file. |
| macroSubstitutions | string | Optional. Macro substitutions. |

**Returns:** 0 on success.

<br>

### reboot_restore
---

Restores PV values during iocInit.

```
reboot_restore(save_file, init_state)
```

Called automatically by the autosave initHook handler to restore values at
boot time.

{: .warning }
> This is a C-API function called automatically during IOC initialization. Do
> not call it directly from st.cmd.

| Parameter | Type | Description |
| - | - | - |
| save_file | string | Name of the save file. |
| init_state | initHookState | Current initialization state. |

**Returns:** 0 on success.

<br>

### fdbrestore
---

Restores PV values at runtime from a save set.

```
fdbrestore(save_file)
```

Uses Channel Access, which may cause record processing, and creates a backup
file with a ".bu" suffix.

```bash
fdbrestore("auto_settings.sav")
```

| Parameter | Type | Description |
| - | - | - |
| save_file | string | Name of the save file. |

**Returns:** 0 on success.

<br>

### fdbrestoreX
---

Restores PV values at runtime from any file.

```
fdbrestoreX(save_file)
```

The file does not need to end with `<END>`, and no backup file is written.

```bash
fdbrestoreX("custom_settings.dat")
```

| Parameter | Type | Description |
| - | - | - |
| save_file | string | Name of the save file. |

**Returns:** 0 on success.

<br>

### fdbrestoreX (extended)
---

Restores PV values with macro substitution and a completion callback.

```
fdbrestoreX(filename, macrostring, callbackFunction, puser)
```

Used by the configMenu implementation.

{: .note }
> This is a C-API function, not an iocsh command.

```c
fdbrestoreX("scan1_myConfig.cfg", "P=xxx:", myCallback, myUserArg);
```

| Parameter | Type | Description |
| - | - | - |
| filename | string | Name of the save file. |
| macrostring | string | Macro substitutions. |
| callbackFunction | callbackFunc | Function called when the restore completes. |
| puser | void * | User pointer passed to the callback. |

**Returns:** 0 on success.

<br>

## Status and Debug Functions

### save_restoreSet_Debug
---

Sets the debug level for console messages.

```
save_restoreSet_Debug(debug_level)
```

```bash
save_restoreSet_Debug(2)
```

| Parameter | Type | Description |
| - | - | - |
| debug_level | int | Debug level. 0 produces minimal output; higher values are more verbose. |

<br>

### save_restoreShow
---

Lists save sets being managed by the save_restore task.

```
save_restoreShow(verbose)
```

```bash
save_restoreShow(1)
```

| Parameter | Type | Description |
| - | - | - |
| verbose | int | If non-zero, also lists the PVs in each save set. |

<br>

### getMacroString
---

Retrieves the macro string used with a request file.

```
getMacroString(request_file)
```

Used by configMenu so that .cfg files can include macros.

{: .note }
> This is a C-API function, not an iocsh command.

```c
char *macros = getMacroString("auto_settings.req");
```

| Parameter | Type | Description |
| - | - | - |
| request_file | string | Name of the request file. |

**Returns:** The macro string, or NULL if none is set.

<br>

## autosaveBuild Functions

### autosaveBuild
---

Configures automatic generation of request files.

```
autosaveBuild(requestFileName, suffix, enable)
```

{: .important }
> Requires EPICS 3.14.12.5+ (or a patched earlier version) and uncommenting
> `USR_CFLAGS += -DDBLOADRECORDSHOOKREGISTER` in the Makefile.

```bash
autosaveBuild("built_settings.req", "_settings.req", 1)
```

| Parameter | Type | Description |
| - | - | - |
| requestFileName | string | Name of the request file to build. |
| suffix | string | Suffix added to database names (e.g. "_settings.req"). |
| enable | int | If non-zero, enables building for this suffix. |

<br>

### eraseFile
---

Erases a file's contents by truncating it to zero length.

```
eraseFile(filename)
```

Useful for clearing a request file before rebuilding it with `appendToFile()`.
The file is truncated but not deleted. Supports environment variable expansion
via `macEnvExpand()`.

```bash
eraseFile("built_settings.req")
```

| Parameter | Type | Description |
| - | - | - |
| filename | string | Name of the file to erase. |

**Returns:** 0 on success, -1 on error.

<br>

### appendToFile
---

Adds a line to a file being built by autosaveBuild.

```
appendToFile(filename, line)
```

```bash
appendToFile("built_settings.req", "$(P)userStringSeqEnable")
```

| Parameter | Type | Description |
| - | - | - |
| filename | string | Name of the file. |
| line | string | Line to add to the file. |

<br>

## Verification Functions

### asVerify
---

Compares PV values in the IOC with values in a save file.

```
asVerify(fileName, verbose [, restoreFileName])
```

```bash
asVerify("auto_settings.sav", 1, "")
```

| Parameter | Type | Description |
| - | - | - |
| fileName | string | Name of the save file to verify. |
| verbose | int | If non-zero, reports all PVs, not just differences. |
| restoreFileName | string | Optional. If not empty, writes a new restore file. |

**Returns:** The number of differences found.

<br>

## Info Node Functions

### makeAutosaveFiles
---

Generates request files from info nodes in the database.

```
makeAutosaveFiles()
```

Searches for info nodes named `autosaveFields` and `autosaveFields_pass0` and
writes the matching PV names to `info_settings.req` and `info_positions.req`.

{: .important }
> Scans the loaded database at call time and writes the request files
> immediately. Call after all databases are loaded (after
> `dbLoadRecords`/`dbLoadTemplate`), typically just before `iocInit`.

{: .note }
> This does not create any monitor set. Use `create_monitor_set` to consume the
> generated request files.

```bash
makeAutosaveFiles()
```

<br>

### makeAutosaveFileFromDbInfo
---

Generates a request file from a specific info node.

```
makeAutosaveFileFromDbInfo(fileBaseName, info_name)
```

Searches the database for info nodes with the given name and writes the matching
PV names to the named request file. If `fileBaseName` does not contain ".req",
the suffix is appended.

{: .important }
> Scans the loaded database at call time and writes the request file
> immediately. Call after all databases are loaded (after
> `dbLoadRecords`/`dbLoadTemplate`), typically just before `iocInit`.

{: .note }
> This does not create any monitor set. Use `create_monitor_set` to consume the
> generated request file.

```bash
makeAutosaveFileFromDbInfo("custom_settings", "customFields")
```

| Parameter | Type | Description |
| - | - | - |
| fileBaseName | string | Base name for the output file. |
| info_name | string | Name of the info nodes to search for. |
