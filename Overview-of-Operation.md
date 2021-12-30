A [input YAML file](#input-yaml-file) is used to configure and feed secret information to LetsConfide, this file is constructed by the administrator and fed to an application that uses LetsConfide.
LetsConfide loads this file and immediately overwrites it with a version that encrypts the secret information (an [encrypted YAML file](#encrypted-yaml-file)).

## Input YAML File
This file is created by the administrator as shown in the example given below.

```
headers:
  primaryKeyType: AES256
  storageKeyType: AES256
  ephemeralKeyType: AES256
  pcrSelection: 65536
  pcrHash: SHA256
data:
  primary_passwd: ub,KbVsh/XUj~=~F#
  primary_user_name: primaryadmin
  my_password: U7MeKLkU8te4FbZZ
  my_user_name: wbibile
  pg_pass: 4R4SHY97sDv9GnH7
  pg_user_name: pgadmin
  mongo_pass: fSGvnu6b4VSGUFFm
  mongo_user_name: mongoadmin
```

###  Header section
The header section is optional, if a header section is not specified LetsConfide will use default values.  
The header values are identical to those shown in the above example.

#### Key type headers
Key type headers are _primaryKeyType_,  _storageKeyType_ and _ephemeralKeyType_. The set of key type headers can be any permutation of AES256, AES128, RSA1024 and RSA2048. If a key type header is not defined it will default to AES256.  
Note that RSA1024 is included for compatibility with TPMs that do not implement other ciphers, however it is not considered secure.

##### primaryKeyType:
Defines the type of the primary key that will be generated in the storage hierarchy of the TPM. 

##### storageKeyType:
Defines the type of the storage key that will be secured by the primary key. The resultant (persistent) key will be the last link in the chain of keys used to encrypt secret information persisted to disk. 

##### ephemeralKeyType:
This type of key will be generated as a primary key in the Null hierarchy of the TPM. The resultant (ephemeral) key will be the last link in the chain of keys used to encrypt secret information in-memory. 

#### PCR configuration headers
There are two PCR (Platform Configuration Reigster) configuration headers _pcrSelection_ and _pcrHash_.

##### pcrSelection
Selects PCR registers, this supports selecting 24 PCR registers simultaneously.
The header value is an integer whose format is as described in the [TPM 2.0 specification ](https://trustedcomputinggroup.org/resource/tpm-library-specification/) see: "(Part 1) architecture" section 17.5: "Selecting Multiple PCR".  
The default PCR selection is 65536 (0x10000) this selects PCR0.

##### pcrHash
Identifies the PCR bank (corresponding to a hashing algorithm) from which the PCR registers are selected, possible values are SHA1 and SHA256.  
The default PCR hash is SHA256.

#### Data section
Defined under _data_ in the input YAML file, this section allows admins to input secret values keyed by unique identifiers. These identifiers provide binding between the target application and the input YAML file.

## Encrypted YAML File
When the LetsConfide parser sees an [input YAML file](#input-yaml-file) it overwrites it with an encrypted YAML file. 
This file has the following properties:
* It can be passed to the LetsConfide parser instead of the original file
* The _data_ section is replaced with an _encryptedData_ section 
* _encryptedData_ section cannot be decrypted 
  * by a user without read-write access to the TPM device 
  * on a different host
  * Using a different TPM 
  * If the operating system, boot loader or firmware is compromised

```
headers:
  primaryKeyType: AES128
  storageKeyType: AES128
  ephemeralKeyType: AES128
  pcrSelection: '65536'
  pcrHash: SHA256
encryptedData:
  seed:
  - oEYt4C8/TGA1v1hcw/LpbdsHK68zf7nQl/0I8XxKSoE=
  - Y7UCApDZMJBCMgj0oyCUxr5yoHjnnWQaYK2fFGsmJcs=
  encryptedKey:
  - ABDmBRMLKV4mZUnqjJ4M1+U8ACDG1iWO05qzZpiOQks=
  - tzg19H8l1QFPLO1wguObzRSJd3U=
  cipherData:
  - XXv+i1WpRuG4z53KsD09kFZclpEX68edlAeCBzkvXWQ=
  - QWhvdGIBzIeyA/FCtXAjWDKV8Kfakmf/fi1aFP5nDdI=
  - LGEeHppm8GfrxYB4kzA0ow4JcYH9Cq8R2Q/B3/FjVEc=
  - aXo/vw2Ft1BqukDk0GIH4PHzcdbYUK/G0PbXDQDR7vA=
  - E8wW+Te/FUFAQ+yzRodUx1rDvHUO9HWgv6/D3PgHG7Y=
  - MSWSSqEMwRcJmEb9PUbml8hMOVzB3ZB1l0s8obNC2wg=
  - iZoI/tiqnmFWjLqN7fk0jKyhh9eXLkiSe9UWXriN0K8=
  - lTzxG9vdIT7sbSUYaXN2tYJ5kmtiPn2REkmttaUwdwA=
  - +aZ3T3vnmORiUeMa1ncI6biDPZREL55ZiC4PWLMemGo=
  - hAjOtVqlhdPoMS7LyTTvM8hxkn2ZmAIEE34Cpw/FsYI=
  - D9m3tH596d9ORyxn6WB/EoC6iztJ5dqeKcyJ+Wc6xvE=
  - YRvvqnwoyu70qUz4cOOaNqyySvOmQv+2d7HC/peMx/s=
  - bqPi5ha7Ao9L7Xz0O5tsuT9PCxImDLTp74WN6c+9Y+M=
  - bqiAH7cmzVHUzLY4WHbNfNsJWirw/gsOrMU4KnaqUr8=
  - tde0lftAoGe/mKs4dXQM9jUTNgQZsjoeEA8F3hzZVgY=
  - 8DrGxBKdTvB+A3FCCmdeYGUIaSnEepRxKJI5czh0rfo=
  - SGaXz8jMwA5PGWV/etTzaHJYZrKPkarsoZmH/QuTyRw=
  - 7KwLHPXE29K9dDj5a5pXwQ==
  deviceTokens:
  - AJAAjgAgcD5oE9tmRvpp/FKrT8X/u6/LJ4US++3ZhZw=
  - m4vt94zbABCDhrG/qv/fyZhvxCH9nNI2xDhSvhfimkE=
  - fSWHwZ3dZihmE5qAEYZCpi8zXHBbsebn83Zt4Knn1I8=
  - LvtItSJBpkPiTF9N178Z4wji9rCtzKmsvfK4pWsemoA=
  - cQ6T9nnCu02IlPoVQzsOKq/KAFIAJQALAAYAMgAgCTw=
  - 60EYHUeAiGLXlGJo7moXoQ49G3mzI1G8VuS+rO/wAAY=
  - AIAAQwAg8yVqxr2zQ4kGAnWbLewA+o7hX4oN35AjYBE=
  - kiHFAfx1
```
As shown above the _data_ section in the [input YAML file](#input-yaml-file) file is replaced by an _encryptedData_ section, which contains the necessary information to securely reconstitute the secret information. Details of the various sub-sections in _encryptedData_ will be discussed under LetsConfide architecture.

## Example: Securing Database Credentials

Our target application is [[EvaluateLetsConfide|EvaluateLetsConfide.java]], this is a Java application that uses LetsConfide to securely retrieve database credentials. [[EvaluateLetsConfide|EvaluateLetsConfide.java]] defines two constants that binds to the [input YAML file](#input-yaml-file).

```
    // This key selects database username from LetsConfide.
    private static final String DB_USERNAME_KEY = "dbUsername";
    // This key selects database password from LetsConfide.
    private static final String DB_PASSWORD_KEY = "dbPassword";
```

Shown below is a minimal  [input YAML file](#input-yaml-file) whose keys match the binding shown above.

File: LetsConfide.yaml:
```
data:
  dbUsername: dbuser1
  dbPassword: WDxb5msP*MFbFbyQ
```
Note: A _headers_  section is not defined in the input YAML, therefore default values will be used.  
First [[EvaluateLetsConfide|EvaluateLetsConfide.java]] must instantiate a SensitiveDataManager by parsing the [input YAML file](#input-yaml-file).
```
dataManager = new ConfigParser().parse(yamlFile, TPMDeviceFactory.PLATFORM_INSTANCE);
```
This causes the [input YAML file](#input-yaml-file) to be overwritten with an encrypted version see: [Encrypted YAML File](#Encrypted-yaml-file). 
 
Now [[EvaluateLetsConfide|EvaluateLetsConfide.java]] can use the SensitiveDataManager to retrieve the database credentials.
```
// Initializing a session is expensive in terms of time and TPM resource usage.
try(SensitiveDataManager.DataAccessSession session = dataManager.startDataAccessSession())
{
     // When a session is open the ephemeral data-encryption-key is decrypted in memory.
    // this make subsequent operations faster. However, data is vulnerable as a heap dump
    // can reveal the key and the data being encrypted.
    initDatabase(new String(session.decrypt(DB_USERNAME_KEY)), session.decrypt(DB_PASSWORD_KEY));

}
```
### Sensitive Data Manager
An instance of SensitiveDataManager acts a facade for accessing services provided by LetsConfide. Avoid creating multiple SensitiveDataManagers for the same YAML file as it is expensive to create these in terms of performance and TPM resource usage, prefer using a global instance.

### Data Access Session
Sensitive information is retrieved using an instance of a DataAccessSession. It is expensive to create these sessions as it involves using the TPM to decrypt the data encryption key, however subsequent operations on the session are significantly faster. 

A session defines a period where the data encryption key is not encrypted, therefore if the session is long-lived then it is possible that a heap dump might capture enough information to decrypt sensitive information. However if heap security is not an issue and performance is more important then, users may keep a DataAccessSession open for a longer period. 

#### DataAccessSession.decrypt(String key):
This method decrypts a sensitive values corresponding to the given key (Map/dictionary key) using the data encryption key. This operation is significantly fast as the value is decrypted on the host CPU.
 

#### DataAccessSession.close(): 
Is an implementation of the java.lang.AutoCloseable interface. This method is responsible for clearing the decrypted data encryption key from memory.

