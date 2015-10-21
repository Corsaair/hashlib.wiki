Here you will find the list of every hash functions implemented in the **hash** library.

If you're looking for cryptographic hash functions go to the project [cryptolib](https://github.com/Corsaair/cryptolib) (package **crypto.hash**).

Non-cryptographic hash functions
--------------------------------

| name | digest size | description       |
|------|-------------|-------------------|
| ap   | 32bits      | Arash Partow hash function |
| bkdr | 32bits      | Brian Kernighan and Dennis Ritchie hash function |
| brp  | 32bits      | Bruno R. Preiss hash function |
| dek  | 32bits      | Donald E. Knuth hash function |
| djb  | 32bits      | Professor Daniel J. Bernstein hash function |
| elf  | 32bits      | ELF hash function |
| fnv  | 32bits      | Fowler–Noll–Vo hash function |
| js   | 32bits      | Justin Sobel hash function |
| pjw  | 32bits      | Peter J. Weinberger hash function |
| rs   | 32bits      | Robert Sedgwicks hash function |
| sdbm | 32bits      | open source SDBM project hash function |

notes:
- based on [General Purpose Hash Function Algorithms](http://www.partow.net/programming/hashfunctions/)
- tested against C implementations and results
- the helper [mx.utils.HashUtil](https://github.com/apache/flex-sdk/blob/master/frameworks/projects/rpc/src/mx/utils/HashUtil.as) provide faulty implementations


Non-cryptographic checksum functions
------------------------------------

| name | digest size | description       |
|------|-------------|-------------------|
| TODO |             | not implemented   |

Cyclic redundancy checks
------------------------

| name              | digest size | endianness | names, aliases |
|-------------------|-------------|------------|----------------|
| crc8              |  8bits      | big        | CRC-8          |
| crc8_atm          |  8bits      | big        | CRC-8/ATM      |
| crc8_ccitt        |  8bits      | big        | CRC-8/CCITT    |
| crc8_darc         |  8bits      | little     | CRC-8/DARC     |
| crc8_icode        |  8bits      | big        | CRC-8/I-CODE   |
| crc8_itu          |  8bits      | big        | CRC-8/ITU      |
| crc8_j1850        |  8bits      | big        | CRC-8/J1850    |
| crc8_maxim        |  8bits      | little     | CRC-8/MAXIM, DOW-CRC |
| crc8_rohc         |  8bits      | little     | CRC-8/ROHC     |
| crc8_wcdma        |  8bits      | little     | CRC-8/WCDMA    |
| crc16             | 16bits      | little     | CRC-16, ARC, CRC-IBM, CRC-16/ARC, CRC-16/LHA |
| crc16_aug_ccitt   | 16bits      | big        | CRC-16/AUG-CCITT, CRC-16/SPI-FUJITSU |
| crc16_buypass     | 16bits      | big        | CRC-16/BUYPASS, CRC-16/VERIFONE |
| crc16_ccitt_false | 16bits      | big        | CRC-16/CCITT-FALSE, CRC-16/CCITT-FFFF |
| crc16_dds10       | 16bits      | big        | CRC-16/DDS-110 |
| crc16_dect_r      | 16bits      | big        | CRC-16/DECT-R, R-CRC-16 |
| crc16_dect_x      | 16bits      | big        | CRC-16/DECT-X, X-CRC-16 |
| crc16_dnp         | 16bits      | little     | CRC-16/DNP     |
| crc16_en13757     | 16bits      | big        | CRC-16/EN-13757 |
| crc16_genibus     | 16bits      | big        | CRC-16/GENIBUS, CRC-16/EPC, CRC-16/I-CODE, CRC-16/DARC |
| crc16_maxim       | 16bits      | little     | CRC-16/MAXIM   |
| crc16_mcrf4xx     | 16bits      | little     | CRC-16/MCRF4XX |
| crc16_riello      | 16bits      | little     | CRC-16/RIELLO  |
| crc16_t10dif      | 16bits      | big        | CRC-16/T10-DIF |
| crc16_teledisk    | 16bits      | big        | CRC-16/TELEDISK |
| crc16_usb         | 16bits      | little     | CRC-16/USB     |
| kermit            | 16bits      | little     | KERMIT, CRC-16/CCITT, CRC-16/CCITT-TRUE, CRC-CCITT |
| modbus            | 16bits      | little     | MODBUS         |
| x25               | 16bits      | little     | X-25, CRC-16/IBM-SDLC, CRC-16/ISO-HDLC, CRC-B |
| xmodem            | 16bits      | big        | XMODEM, ZMODEM, CRC-16/ACORN |
| crc32             | 32bits      | little     | CRC-32, CRC-32/ADCCP, PKZIP |
| crc32_bzip2       | 32bits      | big        | CRC-32/BZIP2, CRC-32/AAL5, CRC-32/DECT-B, B-CRC-32 |
| crc32_c           | 32bits      | little     | CRC-32C, CRC-32/ISCSI, CRC-32/CASTAGNOLI |
| crc32_d           | 32bits      | little     | CRC-32D        |
| crc32_k           | 32bits      | big        | CRC-32K        |
| crc32_mpeg2       | 32bits      | big        | CRC-32/MPEG-2  |
| crc32_posix       | 32bits      | big        | CRC-32/POSIX, CKSUM |
| crc32_q           | 32bits      | big        | CRC-32Q        |
| jamcrc            | 32bits      | little     | JAMCRC         |
| xfer              | 32bits      | big        | XFER           |

notes:
- based on [Catalogue of parametrised CRC algorithms](http://reveng.sourceforge.net/crc-catalogue/all.htm)
- implemented only 8, 16 and 32bits and discarded others  
  or any CRC generating more than 32bits hash
- big endian means Msbit-first (Most significant bit first)
- little endian means Lsbit-first (Least significant bit first)
- see Wikipedia [Computation of CRC - Bit ordering (endianness)](http://en.wikipedia.org/wiki/Computation_of_cyclic_redundancy_checks#Bit_ordering_.28endianness.29) 