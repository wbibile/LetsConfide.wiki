``
## Data storage
TODO introduction

### CipherData entry

The password data provided as a MAP of key-value pairs of keys to password Strings in the input YAML, the CipherData array is used to securely store this data in the encrypted YAML file. This section details the processing involved in converting this input Map to CipherData 

* Function pkcs7(bytes): Adds PCKS#7 padding to the given array of bytes and returns the new array
* Function sized(bytes): Creates a new byte array by prepending two bytes to the given byte array representing the size of the original array. The size is represented as an unsigned integer and the bytes are ordered as a Big Endian integer. Therefore the maximum size of the input byte array is limited to 65535 byes.
* Function utf8Bytes(string): gets UTF-8 bytes from a string 
* Function wrap(bytes) converts a string into a sequence of bytes is defined as 
 ` wrap(string): sized(pkcs7(utf8Bytes(string)))`
* Function encryptUsingStorageDek(bytes): Encrypts an arrays of bytes using the hosts storage data encryption key
If the Map contains key value pair strings `(k0,v0), (k1,v1), (k2,v2), ..., (k[n-1],v[n-1]), (kn,vn)` then the map data is processed as follows

 `storedBytes = wrap(k0)+wrap(v0)+wrap(k1)+wrap(v1)+wrap(k2)+wrap(v2)+...+wrap(k[n-1])+wrap(v[n-1])+wrap(kn)+wrap(vn)`

'+' sign above represents byte array concatenation. 

 `encryptedBytes = encryptUsingStorageDek(storedBytes)`





 

  