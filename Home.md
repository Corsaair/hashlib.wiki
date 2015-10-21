Welcome to the hashlib wiki!

Why
---

For a small project I needed a small hash function (eg. not some kind of monster like SHA-256),
first I used `HashUtil` from the Flex SDK and then realised the output was not correct, so I searched, tested and ahem got carried away :p.

More importantly, I find myself reimplementing stuff in ActionScript 3.0 and I needed correct hash functions, for example: I want the same result that `java.util.zip.CRC32` generates in Java, not an equivalent, the same; and then you realise you have 36x different implementations of CRC-32.

For ex: [Which CRC-32 algorithm is used in the Java CRC-32 class ?](http://stackoverflow.com/questions/9004016/crc-32-implementation-in-java-util-zip-crc32).

Anyway, it's because of details like this that I need so many different implementations.


Documentation
-------------

TODO

[list of every hash functions implemented in the hash library](Implementations)

[doc from old google code page](https://code.google.com/p/maashaack/wiki/core_hash)

Resources
---------

[Hash function](https://en.wikipedia.org/wiki/Hash_function)  
Wikipedia

[Checksum](https://en.wikipedia.org/wiki/Checksum)  
Wikipedia

[Cyclic redundancy check (CRC)](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)  
Wikipedia

[List of hash functions](https://en.wikipedia.org/wiki/List_of_hash_functions)  
Wikipedia

[General Purpose Hash Function Algorithms](http://www.partow.net/programming/hashfunctions/index.html)  
Arash Partow

[Hash Functions](http://papa.bretmulvey.com/post/124027987928/hash-functions)  
Bret Mulvey  
note: very good explanation of hash functions

[Catalogue of parametrised CRC algorithms](http://reveng.sourceforge.net/crc-catalogue/)  
Sourceforge

[classless-hasher (google code)](https://code.google.com/p/classless-hasher) .NET Hash and Checksum Algorithm Library  
[list of provided algorithms](https://code.google.com/p/classless-hasher/wiki/ProvidedAlgorithms)  
repo moved to [classless-hasher (bitbucket)](https://bitbucket.org/jayclassless/classless-hasher/wiki/Home)

