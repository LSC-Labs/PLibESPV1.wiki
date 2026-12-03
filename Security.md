# Security

The library offers helper classes for encryption and authentication:

- [CAccessToken](#caccesstoken) - access tokens for the web frontend, WebSocket and REST calls
- [CAESCryptor](#caescryptor) - AES-128-CBC encryption with PKCS#7 padding
- [CAESToken](#caestoken) - 16 byte key / IV material

***

## CAccessToken

```cpp
#include <AccessToken.h>
```

After a successful login (`/login` of the [web server](WebServer#authentication)) the client gets an access token.
The token is sent with WebSocket commands (`"token"`) and HTTP requests (header `AUTHTOKEN`).

A token is

- bound to the **IP address** of the client,
- valid for **30 minutes** (`TOKEN_TIME_ALIVE`),
- encrypted (AES-128-CBC) **and** authenticated (HMAC-SHA256, "encrypt-then-MAC"). The MAC is checked before
  decrypting - a modified token is rejected.

Token format (base64 of):

```json
{"IV":"<base64 IV>","Data":"<base64 ciphertext>","MAC":"<base64 MAC>"}
```

`Data` is the encrypted `{"TS":<millis>,"IP":"<client ip>","T":"<token key>"}`.

Keys: the AES key is a random secret created at every boot - unless you define your own `APPL_SECURITY_TOKEN_PASS`.
The MAC key is derived from the AES key. With the random secret all tokens become invalid after a reboot.

| Member | Description |
| --- | --- |
| `CAccessToken(const char *pszIPAddress, const char *pszTokenKey, const char *pszIV = nullptr)` | Create a new token for the IP address. |
| `CAccessToken(const char *pszBase64EncodedString)` | Load (decode and verify) a received token. |
| `const char * getTokenAsBase64(bool bRandomIV = true)` | The token as base64 string. |
| `bool isAuthValid(const char *pszIPAddress, const char *pszTokenKey)` | `true`, if structure, MAC, IP address, key and lifetime are valid. |

```cpp
// Create
CAccessToken oToken(strClientIP.c_str(), APPL_SECURITY_TOKEN_KEY);
pResponse->addHeader("AUTHTOKEN", oToken.getTokenAsBase64());

// Check
CAccessToken oReceived(pszTokenFromClient);
bool bOk = oReceived.isAuthValid(strClientIP.c_str(), APPL_SECURITY_TOKEN_KEY);
```

***

## CAESCryptor

```cpp
#include <AESCryptor.h>
```

AES-128-CBC encryption with PKCS#7 padding (BearSSL on ESP8266, mbedTLS on ESP32). Data is encrypted / decrypted
in place.

| Member | Description |
| --- | --- |
| `CAESToken IV` | Initialization vector |
| `CAESToken Passphrase` | Default passphrase (used if no passphrase is given) |
| `size_t encrypt(void *pData, size_t nDataLen, const char *pszPassphrase = nullptr)` | Encrypt in place. Returns the padded length. **`pData` must have room for `nDataLen + 16` bytes.** |
| `size_t decrypt(void *pData, size_t nDataLen, const char *pszPassphrase = nullptr)` | Decrypt in place. Returns the clear text length, `0` on error (no complete blocks, invalid padding / wrong key). |
| `size_t insertPkcs7Padding(unsigned char *pData, size_t nDataLength, size_t nBlockSize = 16)` | Add the padding. |
| `bool removePkcs7Padding(unsigned char *pData, size_t &nDataLength, size_t nBlockSize = 16)` | Check and remove the padding. |

```cpp
CAESCryptor oCryptor;
oCryptor.IV.createRandom();
char szBuffer[64 + AES_CRYPTOR_BLOCK_SIZE] = "Secret text";
size_t nLen = oCryptor.encrypt(szBuffer, strlen(szBuffer), "MyPassphrase1234");
...
nLen = oCryptor.decrypt(szBuffer, nLen, "MyPassphrase1234");
```

> Only the first 16 bytes of a passphrase are used.

***

## CAESToken

One AES block (16 bytes) used as key or IV.

| Member | Description |
| --- | --- |
| `unsigned char Data[16]` | Raw data |
| `CAESToken()` / `CAESToken(const char *pszTokenString)` | Create empty / from a string (truncated / padded to 16 bytes). |
| `void loadFromString(const char *pszTokenString)` | Load from a string. |
| `bool loadFromBase64(const char *pszBase64String)` | Load from base64 (exactly one block). `false` if invalid - data unchanged. |
| `const char * getAsBase64()` / `const char * getAsString()` | Data as base64 / string. |
| `void createRandom()` | Fill with random bytes of the hardware random number generator. |
| `static void fillRandom(unsigned char *pBuffer, size_t nLen)` | Fill a buffer with hardware random bytes. |

***

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `APPL_SECURITY_TOKEN_PASS` | public default | Passphrase for the access tokens (first 16 bytes). If not defined, a random per-boot secret is used for the tokens. Define your own value for tokens that survive a reboot. |
| `APPL_SECURITY_TOKEN_KEY` | public default | Key embedded into the access token |
| `TOKEN_TIME_ALIVE` | `30*60*1000` | Lifetime of a token in ms |

> The defaults are public (source code). Define your own values in `platformio.ini` for production devices.
