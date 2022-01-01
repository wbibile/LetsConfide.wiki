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
The default header values are identical to those shown in the above example.

#### Key type headers
Key type headers are _primaryKeyType_,  _storageKeyType_ and _ephemeralKeyType_. The set of key type headers can be any permutation of AES256, AES128, RSA1024 and RSA2048. Undefined key type headers default to AES256.  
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
The default PCR selection is 65536 (0x10000) which selects PCR0.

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
  - AneVNYJAcLy1mxVHv6EBDH19iKQOmG5SWvWYKJEuTRyxYzMS
  - mpbnTL8j5m4IMVatxW+AVAm0v/UopdB0epxlTw==
  encryptedKey:
  - ABAeNG2rlASkeA9D+cEcUfmiACCSkdaCR0jZvc8ctA76CAXo
  - U3jrFXV3YEBt5lJM8iRs7A==
  cipherData:
  - MGqjKN/QI3Z2v3PKGjFUECzfrKpDpzzPo+FzqFSnZoN1ffEk
  - qLP+I9CwQnmGQaTzWk2vgjoc/iERjfpKxUN/FL3Zjax6TXh9
  - os6RapDIdDi50JOb/Sw48hC0saDv884QaanKZF/nPlfexLOO
  - PsxGwXJXpqgunjg+DdjOSU0ydz5XGEDwtxzNwuhNM+m7Zh+t
  - OsBEevg4URu4NF0IVyQ/QVYqex6z4eh1/OAVFmMCdzpkzZ8R
  - 6k6AKtxP425yONQS25GXmkUEmFUryWcywKgin2j6vOekynwy
  - ez/P36uOmD8zUNIhUCY5X8/lLUhQylitFsAF3LeouV5CZIV4
  - AMKWS/kVdnEP3w0fb/VSoot4VullNPRZm96r4Wotmvf5ZiqN
  - tt2xv3JjFwUMJNjinoARSSknXIcUyFKg5waezo7xnsdz6CHD
  - vsWBS7OETl/ED+JTS6+NOyv3WeJqRxX3dV/s74+gvyFC4ser
  - lSUPIBtF4ZQvn++RnfK0nk/EOudV91t2MyglWqdMvAq1+KBU
  - Tx1E0M5DuGrFiFCVnJjYInk4i1mRX/Ot9zsWATLSindMOsJ5
  - Fh5Vq7p5BVF1VjoBfkQOCGrY9i/ptzCXaH82HoC6tsUOVt2h
  - HhqHP0eALXtoWRbGg+9aKAbTAyCu0Vtdlhpie1RxErwor6+f
  - 9hDUpIlfCiQ9J7G+bXxw657CtGyruS0px/vy4HZQc6MPMfK+
  - s8y4mB0CY5sRpZHX7tGMMOclcSs=
  deviceTokens:
  - AJAAjgAgMIesLB5mMfvkJbHOLzcCngARsc5OrVJbl6KqtNdg
  - Hj0AEOmqxzUQzSGf9Mhxo1O9ZC7SjtRQDFPBMOH6DUMWnVWg
  - SBzzoMOAmHD0bvdF3kB/OFVVstFvlteodSRm8SxufB3uQFJN
  - QvlArS9qqbD/QcMOo83kd1p5yxxFq3zEQVkHnO/73xMZWwdl
  - VRIAUgAlAAsABgAyACAJPOtBGB1HgIhi15RiaO5qF6EOPRt5
  - syNRvFbkvqzv8AAGAIAAQwAgKT4x/nFISdpP49iJML+GkcEI
  - 45kz/LFtfRr/cogQsVA=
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
```
data:
  dbUsername: dbuser1
  dbPassword: WDxb5msP*MFbFbyQ
```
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

