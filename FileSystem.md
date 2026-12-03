# :gear: CFS

> The file system helper supports the framework with LittleFS. Modules use `CFS` instead of LittleFS / SPIFFS directly,
> so the file system can be changed in one place.

```cpp
#include <FileSystem.h>

CFS oFS;
if(oFS.fileExists("/config.json")) { ... }
```

## Flash strings (F("") macros)

LittleFS can not read file names stored in flash - a flash string passed directly to LittleFS throws an exception.
Therefore every function of `CFS` with a file name or path offers an overload for `const __FlashStringHelper *`.
It copies the name into RAM and calls the normal version. `saveToFile()` also accepts the **text** as flash string.

```cpp
CFS oFS;
if(oFS.fileExists(F("/config.json"))) { ... }
oFS.saveToFile(F("/info.txt"), F("Created by MyDevice"));
oFS.loadJsonContentFromFile(F("/default.json"), oDoc);
```

| Function | Flash overloads |
| --- | --- |
| `fileExists`, `deleteFile`, `deleteAllFilesOnPath`, `getFileSize` | file name / path |
| `loadFileToBuffer`, `loadFileToString`, `loadJsonContentFromFile`, `saveJsonContentToFile` | file name |
| `saveToFile` | file name, text, or both |
| `getFileList` | path |

> Pass `nullptr` only with an explicit type (i.e. `(const char *) nullptr`) - a plain `nullptr` is ambiguous
> between the RAM and the flash overload.

## Constructor

`CFS()`
> Creates an instance to access the file system.
> You can create multiple instances of this class - the first one opens (mounts) the file system.

## Members

### getBaseFS

`FS getBaseFS()`
> Returns the base file system (LittleFS). Use this function to ensure you get the right file system, even if it changes.

***

### getTotalBytes / getUsedBytes

`size_t getTotalBytes()`
> Total bytes of the file system.

`size_t getUsedBytes()`
> Used bytes of the file system.

***

### fileExists

`bool fileExists(const char *pszFileName)`
`bool fileExists(String &strFileName)`
> `true`, if the file exists.

***

### deleteFile

`void deleteFile(const char *pszFileName)`
`void deleteFile(String &strFileName)`
> Deletes the file, if it exists.

`void deleteAllFilesOnPath(const char *pszPath)`
> Deletes all files below the path.

***

### getFileSize

`size_t getFileSize(const char *pszFileName)`
`size_t getFileSize(String &strFileName)`
> Size of the file in bytes, `(size_t) -1` if the file does not exist or can not be opened.

***

### getFileList

`String getFileList(const char *pszPath = "/")`
> The list of files as JSON array text:
> - `t` - type of the entry: `F` (file), `D` (directory) or `-` (unknown)
> - `s` - size of the entry
> - `n` - file name

`bool getFileList(JsonNode &oDirDoc, const char *pszPath = "/")`
> Writes the list of files into the JSON node - see above.

***

### Loading files

`size_t loadFileToBuffer(const char *pszFileName, std::unique_ptr<char[]> &pData)`
> Loads a file into a zero terminated buffer and returns the size of the file.

`bool loadFileToString(const char *pszFileName, String &strData)`
> Loads a file into the string. Returns `false`, if the file could not be loaded.

`bool loadJsonContentFromFile(const char *pszFileName, JsonNode &oDoc)`
> Loads and parses the file into the [JsonNode](JsonNode). Returns `true` on success.

***

### Saving files

All save functions write the data into a temporary file (`<name>.tmp`) first, which replaces the target afterwards.
The old file stays intact until the new one is completely written - a reset or a full file system during the
write does not destroy it. On error the temporary file is removed and an error is logged.

`bool saveToFile(const char *pszFileName, const uint8_t *pData, size_t nDataLen)`
> Writes a byte array to the file. Returns `true`, if all bytes were written.

| Argument | Type | Description |
| --- | --- | --- |
| pszFileName | const char * | File path (no `F()` macro) |
| pData | const uint8_t * | Data to write. May be `nullptr` if `nDataLen` is `0` - creates an empty file. |
| nDataLen | size_t | Number of bytes to write |

`bool saveToFile(const char *pszFileName, const char *pszData)`
> Writes a zero terminated text (without the terminator). `nullptr` creates an empty file.

`bool saveToFile(const char *pszFileName, const String &strData)`
> Writes a String.

`bool saveToFile(const char *pszFileName, const __FlashStringHelper *pszData)`
> Writes a text stored in flash (`F("")`). All `saveToFile()` variants also accept the file name as `F("")`.

`bool saveJsonContentToFile(const char *pszFileName, JsonNode &oDoc)`
> Serializes the JSON node and writes it to the file. Returns `true` on success.

```cpp
CFS oFS;
oFS.saveToFile("/notes.txt", "Hello device");
oFS.saveToFile("/name.txt", Appl.getDeviceName());

uint8_t tCalib[4] = { 0x12, 0x34, 0x56, 0x78 };
oFS.saveToFile("/calib.bin", tCalib, sizeof(tCalib));
```

***

### writeStatusTo

`void writeStatusTo(JsonNode &oStatus, int nLevel = STATUS_LEVEL_INFO)`
> Part of the [IStatusHandler](Interfaces#istatushandler) interface. With `STATUS_LEVEL_INFO` and higher:

| Key | Description |
| --- | --- |
| `fs_total` | Total bytes |
| `fs_used` | Used bytes |

```cpp
CFS oFS;
// setup(): Appl.addStatusHandler("fs", &oFS);
```

> The system status of [Appl](Application#system-status) already contains `fs_total` and `fs_used`.
