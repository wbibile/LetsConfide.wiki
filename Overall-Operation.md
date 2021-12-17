
## Data storage
TODO introduction

### CipherData entry

The password data provided as a MAP of key-value pairs of keys to password Strings in the input YAML, the CipherData array is used to securely store this data in the encrypted YAML file. This section details the processing involved in converting this input Map to CipherData 

* Function pkcs7(bytes): Adds PCKS#7 padding to the given array of bytes and returns the new array
* Function sized(bytes): Creates a new byte array by prepending two bytes to the given byte array representing the size of the original array. The size is represented as an unsigned integer and the bytes are ordered as a Big Endian integer. Therefore the maximum size of the input byte array is limited to 65535 byes.
* Function wrap(bytes) is defined as 
  wrap(bytes): sized(pkcs7(bytes))

 

  