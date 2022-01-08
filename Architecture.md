## Data formats
Describes data formats used by LetsConfide.

### Bytes to YAML transformation
The following method is used to represent a byte array as a YAML array
* The input byte array is divided into 36 byte sequential blocks 
  * If the array length does not divide by 36 then the last block size will be the remainder
* Convert each block into a base64 encoded string
* Construct a YAML array containing the base64 strings 
  * The element order in this YAML array must be the same as the order of corresponding blocks in the original byte array

### Sized Byte Arrays
The first two bytes in an array encodes the size of the remaining bytes as an unsigned big-endian integer.
```
sizedByteArray=[two bytes encode  N]+[N bytes of data]
```
keep in mind that this limits the size of data that can be stored in this data structure to less than 64KB.

### Composite byte arrays
A composite byte array is constructed by concatenating [sized byte arrays](#Sized-Byte-Arrays).
```
CompositeByteArray = SizedByteArray[0]+sizedByteArray[1]+...+sizedByteArray[n-1]
```

### PKCS 7 padded data
PKCS#7 padding is applied prior to encrypting sensitive information, PKCS#7 block size used is 32 bytes.

## TPM keys
LetsConfide uses three TPM Keys, they are  _primary key_, _storage key_ and  _ephemeral key_. Ciphers associated with these keys are defined in the [key type headers](Overview-of-Operation#Key-type-headers) section of the YAML configuration.

### Primary Key
This is a primary key attached to the storage hierarchy. 

### Storage key
This key is used to encrypt (wrap) the  [data encryption Key](#Encryption-Key), it is attached to the storage hierarchy of the TPM via the [primary key](#primary-key). PCR registers selected according to [PCR configuration headers](Overview-of-Operation#PCR-configuration-headers) are used in combination with a PCRPloicy session to authenticate access to this key.

### Ephemeral Key
This key is part of the chain of keys used to encrypt data in-memory, it is a primary key in the null hierarchy of the TPM.

## Host Key encryption 
The [storage](#storage-key) and [ephemeral](#ephemeral-key) are used as to encrypt (wrap) data encryption keys. The method of wrapping depends on the [configured cipher](Overview-of-Operation#PCR-configuration-headers).

### Key Encryption with AES
This section describes a TPM based AES128 or AES256 key encryption key used to encrypt a AES256 data encryption key (DEK).
The key is encrypted using the following method
* Using the TPM generate a random 16 byte IV(Initialization Vector)
* Using the TPM generate a 32 byte nonce 
* Concatenate the 32 bytes of the  AES256 DEK and the nonce (in the specified order)
* AES-encrypt the concatenated bytes (from the above step) using the following
  * TPM based AES key (128 bit or 256 bit)
  * CFB block cipher mode of operation 
  * Generated IV
* Create a [sized byte array](#Sized-Byte-Arrays) by combining 
  * first the encrypted bytes from the previous step 
  * followed by the generated IV

Note that TPMs do now support key wrap operations such as AESWrap therefor to mitigate risks, the above method of using a random nonce and IV is employed. 

## Encrypted Data 
This describes the _encryptedData_ section within the [encrypted YAML file](Overview-of-Operation#encrypted-yaml-file), which is used to secure the sensitive information.  
The _encryptedData_ section consist of the following sub sections.
### encryptionKey
Key bytes encrypted (wrapped) using the [storage key](#storage-key) are [transformed into a YAML array](#Bytes-to-YAML-transformation) and stored under the this (_encryptionKey_) section. This key is used to decrypt the [cipher data](#cipherData) on the host CPU using AES256-GCM.

### seed
A 512 bit value randomly generated using the TPM. This is used to derive the Initialization Vector (IV) and the associated-text value for the GCM mode of operation used with the [encryption key](#EncryptionKey). The IV and associated-text are derived as follows.
* IV = copyOfBytes(source=seed, startInclusive=0, endExclusive=12)
* associatedText = copyOfBytes(source=seed, startInclusive=12, endExclusive=64)

### cipherData
Cipher data is a YAML array constructed by encrypting the key-value information provided in the _data_ section of the [input YAML file](Overview-of-Operation#input-yaml-file), using the following method.
    toBytes(StringEntry): [sizedBytes](#Sized-Byte-Arrays)([padPKCS7](#PKCS-7-padded-data)(utf8Bytes(stringEntry)))
```
    keyValueBytes = toBytes(key0)+toBytes(value0)+toBytes(key1)+toBytes(value1)+...+toBytes(key[n-1])+toBytes(value[n-1])
``` 
* Decrypt the [encryption key](#Encryption-Key)  using the [storage key](#Storage-Key)
* Encrypt keyValueBytes using the [encryption key](#Encryption-Key)
* Apply [bytes to YAML transformation](#Bytes-to-YAML-transformation) to the encrypted byte array

### deviceTokens
This sub section stores a [composite byte array](#Composite-byte-arrays) using [bytes to YAML transformation](#Bytes-to-YAML-transformation).
The composite byte array contains the private bytes followed by the public bytes of the [storage key](#Storage-Key).
This information is used to reconstitute the [storage key](#Storage-Key) at a later time.


