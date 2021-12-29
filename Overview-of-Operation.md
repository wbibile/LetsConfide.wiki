A YAML file is used to configure and feed secret information to LetsConfide, this file is constructed by the administrator and fed to the application using LetsConfide.
LetsConfide loades this information and immediately overwrites the input YAML file with a version that encrypts the secret information.

## Input Yaml File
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
The header section is optional, if not specified these will default to the values shown above.
#### Key type headers
Key type headers are _primaryKeyType_,  _storageKeyType_ and _ephemeralKeyType_. The set of key type headers can be any permutation of AES256, AES128, RSA1024 and RSA2048, If any key type header is not defined  it will default to AES256.

Note that RSA1024 is included for compatibility with TPMs that do not implement other ciphers, however it is not considered secure.
.

##### primaryKeyType:
Defines the type of the primary key that will be generated in the storage hierarchy of the TPM.

##### storageKeyType:
Defines the type of the storage key that will be derived from the primary key.

##### ephemeralKeyType:
Defines the type of the ephemeral key used to encrypt data in-memory. The resultant key will be a primary key in the Null hierarchy of the TPM.

#### PCR configuration headers
The two PCR (Platform Configuration Reigster) configuration headers are _pcrSelection_ and _pcrHash_.

##### pcrSelection
Selects PCR registers, this header supports selecting up to 24 PCR registers simultaneously.
The header value is an integer whose format is as described in the [TPM 2.0 specification ](https://trustedcomputinggroup.org/resource/tpm-library-specification/) see: "(Part 1) architecture" section 17.5: "Selecting Multiple PCR". The default value is 65536 (0x10000), which selects PCR0 on a specific PCR bank. 

##### pcrHash
Selects the PCR bank (corresponding to a hashing algorithm) from which the PCR registers are selected, possible values SHA1 and SHA256.

#### Data section
Defined under "data" in the input YAML file. Allows admins to input secret values, which are keyed by a unique identifiers. These identifiers must be known to your software and it should use them to select secret values.

 