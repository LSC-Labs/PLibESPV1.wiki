## :gear: CFS
> The file system supports the framework with the new LittleFS system.
```
#include <FileSystem.h>

CFS oFS();
```

### Constructor
`CFS()`
> Creates an instance to access the filesystem. 
> You can create multiple instances of this class, the first one will open the filesystem.

### Members
#### getBaseFS
- `FS getBaseFS()`
> returns LittleFS - the base filesystem. Use this function to ensure you get the right filesystem, even if it changes.
***

#### writeStatusTo
- `void writeStatusTo(JsonObject &oNode)`
> Is part of the `IStatusHandler` framework interface.
> Call to get status information of the filesystem.
***

#### getTotalBytes 
- `size_t getTotalBytes()`
> returns the total bytes of the file system.
***

#### getUsedBytes
- `size_t getUsedBytes()`
> returns the used bytes of the file system.
***

#### fileExists
- `bool fileExists(const char *pszFileName)`
- `bool fileExists(String &strFileName)`
> returns true, if the file exists, otherwise false.
***

#### deleteFile
- `void deleteFile(const char *pszFileName)`
- `void deleteFile(String &strFileName)`
> if the file exists, it will be deleted.
***

#### getFileSize
- `size_t getFileSize(const char *pszFileName)`
- `size_t getFileSize(String &strFileName)`
> Gets ths size of the file. If it does not exist, the file size is -1.
***

#### getFileList
- `String getFileList(const char *pszPath)`
> get the list of files in a String. The content is formated as a JSON array, so you can parse it with ArduinoJSON.
- "t" is the type of entry, either "F", "D" or "-" (File/Directory,unknown)
- "s" is the size of the entry.
- "n" is the file name.

- `bool getFileList(JsonDocument &oDoc, const char *pszPath)`
> writes the list of files into the json document - see `getFileList(const char *pszPath)` above.
***

#### loadFile
- `size_t loadFileToBuffer(const char* strFileName, std::unique_ptr<char[]> &pData)`
> loads a file into the buffer pData and returns the size of the file.

- `bool loadFileToString(const char* strFileName, String &strData)`
> loads a file into the string strData and returns true when the file was loaded, or false if the file could not be found.

- `bool loadJsonContentFromFile(const char* strFileName, JsonDocument &oDoc)`
> loads the file 'pszFileName' into the json document 'oDoc'. Returns true if successfully written.
***

#### saveFile
- `bool saveJsonContentToFile(const char* pszFileName, JsonDocument &oDoc)`
- `bool saveJsonContentToFile(const char* pszFileName, JsonObject &oDoc)`
> writes the json document oDoc to the file given in pszFileName. Returns true if successfully written.
***





