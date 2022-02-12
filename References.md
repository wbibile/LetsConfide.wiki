# TPM 2.0 Specification 
The TPM 2.0 specification published by the Trusted Computing Group can be found at the [TPM specification page](
<https://trustedcomputinggroup.org/resource/tpm-library-specification/>).

## TPM Architecture
Part 1 of the specification is [_Architecture_](https://trustedcomputinggroup.org/wp-content/uploads/TCG_TPM2_r1p59_Part1_Architecture_pub.pdf). This PDF documents describes the architecture of the TPM. 

### Primary Key: 
See section 4.66: "A key derived from a Primary Seed that is associated with the hierarchy of the Primary Seed"

### Object
See section 4.49 "key or data that has a public portion and, optionally, a sensitive portion; and which is a member of a hierarchy"

## TPM Structures
Part 2 of the specification is [_Structures_](https://trustedcomputinggroup.org/wp-content/uploads/TCG_TPM2_r1p59_Part2_Structures_pub.pdf). This PDF document describes various data structures used by the TPM.
Many of these structures are DTOs (Data Transfer Objects) used by TPM command, parameters and responses.

### Supported Algorithms 
Algorithms supported by TPMs are described using the TPM_ALG_ID data structure described in section 6.3. 
See Table 9 in the PDF document for a full list of supported algorithms.