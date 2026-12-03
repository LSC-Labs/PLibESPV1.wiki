# :gear: CFS

> The file system helper supports the framework with LittleFS. Modules use `CFS` instead of LittleFS / SPIFFS directly,
> so the file system can be changed in one place.

```cpp
#include <FileSystem.h>

CFS oFS;
if(oFS.fileExists("/config.json")) { ... }
```

> Do not store file names in `F("")` macros - LittleFS throws an exception.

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
> Size of the file in bytes, `0` if it can not be read.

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

`bool saveJsonContentToFile(const char *pszFileName, JsonNode &oDoc)`
> Serializes the JSON node and writes it to the file. Returns `true` on success.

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
