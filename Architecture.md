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
The [storage](#storage-key) and [ephemeral](#ephemeral-key) TPM keys are used to wrap (encrypt) data encryption keys (see [_encryptedKey_](#encryptedkey)). Ciphers associated with these keys are configurable using [key type headers](Overview-of-Operation#Key-type-headers), therefore the key wrap method depends on the configured cipher. The following sub sections describes how each supported cipher is used to encrypt data. 

### Key Wrap with AES
This section describes how a TPM based AES128 or AES256 key is used to wrap a 256 bit data encryption key.
The key is encrypted using the following method
* The TPM generate a random 16 byte IV(Initialization Vector)
* The TPM generate a 32 byte nonce 
* Append 32 bytes of AES256 data encryption key to the nonce 
* Encrypt the concatenated bytes (from the above step) using 
  * TPM based AES key (128 bit or 256 bit)
  * CFB block cipher mode of operation 
  * Generated IV
* Create a [sized byte array](#Sized-Byte-Arrays) by combining 
  * first the encrypted bytes from the previous step 
  * followed by the generated IV

#### Notes about using CFB mode 
CFB (Cipher Feedback) block cipher mode of operation is used with an AES block cipher to wrap the data encryption key, this mode is not optimal however it is the best option after considering all the ciphers supported by the TPM specification (see [Supported Algorithms](References#supported-algorithms)).
Details about how the problems with using CFB are mitigated under the [Key Wrap Support](#key-wrap-support) section.

### Key Wrap with RSA
This section describes a TPM based RSA1025 or RSA2048 key encryption key used to wrap a 256 bit data encryption key, RSA is configured to use OAEP scheme padding.

### Key wrap support
TPMs do not support key wrap operations such as AESWrap or RSAES-OAEP-ENCRYP. Therefore the following precautions are taken 

#### For AES Key encryption keys:
  * Use a TPM generated random 16 byte IV with special care taken to not reuse  
  * A 256 bit random nonce is prepended to the 256 bit key prior to encryption
  
#### For RSA key encryption keys:
RSA keys use fixed exponent 65537 with padding scheme OAEP.

#### Integrity checks:
  It is not possible to do integrity checks on wrapped AES256 keys as the TPMs do not support any form of key warp. Because the wrapped key is a host side key, LetsConfide uses GCM (Galois/Counter Mode) block cipher mode of operation, which performs integrity checks on both cipher-text and key. 

## Encrypted Data 
This describes the _encryptedData_ section within the [encrypted YAML file](Overview-of-Operation#encrypted-yaml-file), which is used to secure the sensitive information.  
The _encryptedData_ section consist of the following sub sections.
### encryptedKey
Key bytes encrypted (wrapped) using the [storage key](#storage-key) are [transformed into a YAML array](#Bytes-to-YAML-transformation) and stored under the this (_encryptionKey_) section. 
#### Properties
This key has the following properties
* This is a 256 bit host key 
* Needs to be unwrapped using the [storage key](#storage-key) on the before use
* Used exclusively to encrypt the [cipher data](#cipherData)
* The associated cipher is AES256 configured as follows 
   *  Block cipher mode of operation is GCM (Galois counter mode)
   *  12 byte random derived from the [seed](#seed)
   *  GCM associated text derived from the [seed](#seed)

### seed
A 512 bit value randomly generated using the TPM. This is used to derive the Initialization Vector (IV) and the associated-text value for the GCM mode of operation used with the [encryption key](#EncryptionKey). The IV and associated-text are derived as follows.
* IV = copyOfBytes(source=seed, startInclusive=0, endExclusive=12)
* associatedText = copyOfBytes(source=seed, startInclusive=12, endExclusive=64)

### cipherData
Cipher data is a YAML array constructed by encrypting the key-value information provided in the _data_ section of the [input YAML file](Overview-of-Operation#input-yaml-file), using the following method.\
Define constructs the _keyValueBytes_ that needs to be encrypted as follows:
>_keyValueBytes = toBytes(key0)+toBytes(value0)+toBytes(key1)+toBytes(value1)+...+toBytes(key[n-1])+toBytes(value[n-1])_
> 
The _toBytes_ function is defined as follows:
>_toBytes(StringEntry): [sizedBytes](#Sized-Byte-Arrays)([padPKCS7](#PKCS-7-padded-data)(utf8Bytes(stringEntry)))_
>
* Generate a persistent data encryption key
  * This will be an AES256 key used in GCM mode: see [Integrity checks](#integrity-checks) for details
* Encrypt keyValueBytes using this key
* Store the key persistent key for later use (see [encryptedKey section](#encryptedKey))
* Apply [bytes to YAML transformation](#Bytes-to-YAML-transformation) to the encrypted byte array

### deviceTokens
This sub section stores a [composite byte array](#Composite-byte-arrays) using [bytes to YAML transformation](#Bytes-to-YAML-transformation).
The composite byte array contains the private bytes followed by the public bytes of the [storage key](#Storage-Key).
This information is used to reconstitute the [storage key](#Storage-Key) at a later time.



***

***
