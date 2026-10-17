## Overview

Note that there was never an official Jacksum 2 release and I lifted the version number immediately to 3 due to the feature richness of Jacksum 3.

|Feature|Jacksum 1.0.0|Jacksum 1.7.0|Jacksum 3.7.0|Jacksum 4.0.2|
|-------|-------------|-------------|-------------|-------------|
|**Core Attributes**|||||
|Release in year|2002|2006|2023|2026|
|Supported standard algorithms|8|58|489|586|
|Supported CRCs|2|\[8..64\] bits|\[1..64\] bits|\[1..64\] bits|
|Manpage|English+German|English+German|English|English+German|
|Default algorithm|crc32|sha1|sha3-256|sha3-256|
||||||
|**Supported Platforms**|||||
|Microsoft Windows|yes|yes|yes|yes|
|macOS|yes|yes|yes|yes|
|GNU/Linux|yes|yes|yes|yes|
||||||
|**Costs**|||||
|Free of charge for individuals / students / orgs / commercial users|✔/✔/✔/✔|✔/✔/✔/✔|✔/✔/✔/✔|✔/✔/✔/✔|
|Free of ads|✔|✔|✔|✔|
|Free of registration|✔|✔|✔|✔|
|Free of espionage|✔|✔|✔|✔|
|No timelimits and no nags|✔|✔|✔|✔|
|No network traffic for digesting|✔|✔|✔|✔|
||||||
|**Freedom**|||||
|License|GPLv2+|GPLv2+|GPLv3+|GPLv3+|
|Freeware / Open Source (as per opensource.org) / Free Software (as per FSF.org)|✔/✔/✔|✔/✔/✔|✔/✔/✔|✔/✔/✔|
|Binaries available / sharing permitted|✔/✔|✔/✔|✔/✔|✔/✔|
|Source code available / sharing permitted|✔/✔|✔/✔|✔/✔|✔/✔|
|Source code modifiable / sharing permitted|✔/✔|✔/✔|✔/✔|✔/✔|
|Additional software required|Java 1.3.0|Java 1.3.1|Java 11+|Java 21+|
|Additional software recommended|Java 1.3.0|Java 1.4.2+|Java 17+|Java 25+|
|Additional software is free of charge / Open Source (as per opensource.org) / Free Software (as per FSF.org)|✔/✔/✔|✔/✔/✔|✔/✔/✔|✔/✔/✔|
||||||
|**Operation Modes**|||||
|Hashing files|yes|yes|yes|yes|
|Hashing files recursively|yes|yes|yes|yes|
|Hashing files recursively with a specific depth|-|-|yes|yes|
|Hashing raw disks|-|-|yes|yes|
|Hashing raw partitions|-|-|yes|yes|
|Hashing ADS|-|-|yes|yes|
|Hashing special Unix file types|-|-|yes|yes|
|Hashing stdin|yes (text only)|yes (text only)|yes|yes|
|Hashing single strings (text)|-|yes|yes|yes|
|Hashing single strings (text, UTF-8)|-|-|yes|yes|
|Hashing single strings (hex encoded)|-|yes|yes|yes|
|Hashing single strings (decimal encoded)|-|yes|yes|yes|
|Hashing single strings (octal encoded)|-|-|yes|yes|
|Hashing single strings (binary encoded)|-|-|yes|yes|
|Hashing single strings (Base32, Base32hex, Base64, Base64url, Z85 encoded)|-|-|yes|yes|
|Hashing single strings (z-base-32, BubbleBabble encoded)|-|-|-|yes|
|Hashing single strings read from the console (password mode, readline mode)|-|-|yes|yes|
|Hashing many strings stored in a text file (one string per line)|-|-|yes|yes|
|Calculating HMACs (incl. truncated HMACs)|-|-|yes|yes|
|Verifying files|-|yes|yes|yes|
|Verifying ADS|-|-|yes|yes|
|Verifying special Unix file types|-|-|yes|yes|
|Verifying stdin|-|-|yes|yes|
|Verifying in strict mode (invalid lines)|-|-|yes|yes|
|Verifying in strict mode (also no files added or removed)|-|-|-|yes|
|Verifying with ignoring stored hashes, file sizes, or timestamps|-|-|-|yes|
|Finding files by providing both algorithm and hash|-|yes|yes|yes|
|Finding all files that match a hash set|-|-|yes|yes|
|Finding all files that don't match a hash set|-|-|yes|yes|
|Finding hash/crc algorithms (smart brute force) by providing both input and output|-|-|yes|yes|
|Finding CRCs with a width below 8 bits|-|-|-|yes|
||||||
|**Algorithm Investigation**|||||
|CRC parameters and polynomial representations (--info)|-|-|yes|yes|
|HMAC parameters and RFC recommendations (--info)|-|-|yes|yes|
|Security state "broken" of an algorithm incl. explanation (--info)|-|-|-|yes|
|Avalanche effect (--info)|-|-|-|yes|
||||||
|**Output**|||||
|Character set can be specified (e. g. UTF-8, UTF-16)|-|-|yes|yes|
|GNU filename escaping can be enabled/disabled|-|-|yes|yes|
|Output style like the corresponding native application (e.g. cksum)|yes|yes|yes|yes|
|Customizable style|-|yes|yes|yes|
|BSD/tagged style|-|-|yes|yes|
|FCIV style|-|-|yes|yes|
|Linux/untagged style|-|-|yes|yes|
|openssl style (OpenSSL 3.x and later)|-|-|yes|yes|
|openssl style (OpenSSL 1.1.1 and earlier)|-|-|-|yes|
|SFV (legacy) style|-|-|yes|yes|
|Solaris/tagged style|-|-|yes|yes|
|Solaris/untagged style|-|-|yes|yes|
|Hash data base (hdb) style, used by ClamAV's sigtool|-|-|-|yes|
|Styles full, without-hashes, without-sizes, without-timestamps, sizes-and-names, timestamps-and-names|-|-|-|yes|
|Header can be suppressed (--no-header)|-|-|-|yes|
|Encoding Z85|-|-|yes|yes|
|Timestamp formats in UTC (default-utc, iso8601utc)|-|-|-|yes|
||||||
|**Performance**|||||
|Alternate algorithm implementations provided|-|yes|yes|yes|
|multi-thread support to read many files in parallel|-|-|yes|yes|
|multi-thread support to use many algorithms in parallel|-|-|yes|yes|
||||||
|**Documentation and Usability**|||||
|Help search by keyword (-h &lt;word&gt;)|-|-|yes|yes|
|Exact help search (--exact)|-|-|-|yes|
|Help in German (-h de)|-|-|-|yes|
|Algorithm selection guide|-|-|-|yes|
|Task oriented cookbook (use cases)|-|-|-|yes|
||||||
|**Library Usage (API)**|||||
|Query whether an algorithm is broken|-|-|-|yes|
|Bundled Bouncy Castle relocated, no clash with a Bouncy Castle on the same classpath|-|yes|-|yes|
||||||
|**Algorithm support**|||||
|adler32|yes|yes|yes|yes|
|ascon-hash|-|-|yes|yes|
|ascon-hasha|-|-|yes|yes|
|ascon-xof|-|-|yes|yes|
|ascon-xofa|-|-|yes|yes|
|aststrsum|-|-|yes|yes|
|belt-hash|-|-|-|yes|
|blake2b-8|-|-|yes|yes|
|blake2b-16|-|-|yes|yes|
|blake2b-24|-|-|yes|yes|
|blake2b-32|-|-|yes|yes|
|blake2b-40|-|-|yes|yes|
|blake2b-48|-|-|yes|yes|
|blake2b-56|-|-|yes|yes|
|blake2b-64|-|-|yes|yes|
|blake2b-72|-|-|yes|yes|
|blake2b-80|-|-|yes|yes|
|blake2b-88|-|-|yes|yes|
|blake2b-96|-|-|yes|yes|
|blake2b-104|-|-|yes|yes|
|blake2b-112|-|-|yes|yes|
|blake2b-120|-|-|yes|yes|
|blake2b-128|-|-|yes|yes|
|blake2b-136|-|-|yes|yes|
|blake2b-144|-|-|yes|yes|
|blake2b-152|-|-|yes|yes|
|blake2b-160|-|-|yes|yes|
|blake2b-168|-|-|yes|yes|
|blake2b-176|-|-|yes|yes|
|blake2b-184|-|-|yes|yes|
|blake2b-192|-|-|yes|yes|
|blake2b-200|-|-|yes|yes|
|blake2b-208|-|-|yes|yes|
|blake2b-216|-|-|yes|yes|
|blake2b-224|-|-|yes|yes|
|blake2b-232|-|-|yes|yes|
|blake2b-240|-|-|yes|yes|
|blake2b-248|-|-|yes|yes|
|blake2b-256|-|-|yes|yes|
|blake2b-264|-|-|yes|yes|
|blake2b-272|-|-|yes|yes|
|blake2b-280|-|-|yes|yes|
|blake2b-288|-|-|yes|yes|
|blake2b-296|-|-|yes|yes|
|blake2b-304|-|-|yes|yes|
|blake2b-312|-|-|yes|yes|
|blake2b-320|-|-|yes|yes|
|blake2b-328|-|-|yes|yes|
|blake2b-336|-|-|yes|yes|
|blake2b-344|-|-|yes|yes|
|blake2b-352|-|-|yes|yes|
|blake2b-360|-|-|yes|yes|
|blake2b-368|-|-|yes|yes|
|blake2b-376|-|-|yes|yes|
|blake2b-384|-|-|yes|yes|
|blake2b-392|-|-|yes|yes|
|blake2b-400|-|-|yes|yes|
|blake2b-408|-|-|yes|yes|
|blake2b-416|-|-|yes|yes|
|blake2b-424|-|-|yes|yes|
|blake2b-432|-|-|yes|yes|
|blake2b-440|-|-|yes|yes|
|blake2b-448|-|-|yes|yes|
|blake2b-456|-|-|yes|yes|
|blake2b-464|-|-|yes|yes|
|blake2b-472|-|-|yes|yes|
|blake2b-480|-|-|yes|yes|
|blake2b-488|-|-|yes|yes|
|blake2b-496|-|-|yes|yes|
|blake2b-504|-|-|yes|yes|
|blake2b-512|-|-|yes|yes|
|blake2bp|-|-|yes|yes|
|blake2s-8|-|-|yes|yes|
|blake2s-16|-|-|yes|yes|
|blake2s-24|-|-|yes|yes|
|blake2s-32|-|-|yes|yes|
|blake2s-40|-|-|yes|yes|
|blake2s-48|-|-|yes|yes|
|blake2s-56|-|-|yes|yes|
|blake2s-64|-|-|yes|yes|
|blake2s-72|-|-|yes|yes|
|blake2s-80|-|-|yes|yes|
|blake2s-88|-|-|yes|yes|
|blake2s-96|-|-|yes|yes|
|blake2s-104|-|-|yes|yes|
|blake2s-112|-|-|yes|yes|
|blake2s-120|-|-|yes|yes|
|blake2s-128|-|-|yes|yes|
|blake2s-136|-|-|yes|yes|
|blake2s-144|-|-|yes|yes|
|blake2s-152|-|-|yes|yes|
|blake2s-160|-|-|yes|yes|
|blake2s-168|-|-|yes|yes|
|blake2s-176|-|-|yes|yes|
|blake2s-184|-|-|yes|yes|
|blake2s-192|-|-|yes|yes|
|blake2s-200|-|-|yes|yes|
|blake2s-208|-|-|yes|yes|
|blake2s-216|-|-|yes|yes|
|blake2s-224|-|-|yes|yes|
|blake2s-232|-|-|yes|yes|
|blake2s-240|-|-|yes|yes|
|blake2s-248|-|-|yes|yes|
|blake2s-256|-|-|yes|yes|
|blake2sp|-|-|yes|yes|
|blake3|-|-|yes|yes|
|blake224|-|-|yes|yes|
|blake256|-|-|yes|yes|
|blake384|-|-|yes|yes|
|blake512|-|-|yes|yes|
|bluemidnightwish224|-|-|-|yes|
|bluemidnightwish256|-|-|-|yes|
|bluemidnightwish384|-|-|-|yes|
|bluemidnightwish512|-|-|-|yes|
|cksum|yes|yes|yes|yes|
|cksum_minix|-|-|yes|yes|
|crc8|-|yes|yes|yes|
|crc16|yes|yes|yes|yes|
|crc16_minix|-|-|yes|yes|
|crc24|-|yes|yes|yes|
|crc32|yes|yes|yes|yes|
|crc32_bzip2|-|yes|yes|yes|
|crc32_fddi|-|-|yes|yes|
|crc32_go-koopman|-|-|-|yes|
|crc32_mpeg2|-|yes|yes|yes|
|crc32_php|-|-|yes|yes|
|crc32_ubi|-|-|yes|yes|
|crc32c|-|-|yes|yes|
|crc64|-|yes|yes|yes|
|crc64_ecma|-|-|yes|yes|
|crc64_go-iso|-|-|yes|yes|
|crc64_nvme|-|-|-|yes|
|crc64_xz|-|-|yes|yes|
|crc82_darc|-|-|yes|yes|
|cubehash224|-|-|-|yes|
|cubehash256|-|-|-|yes|
|cubehash384|-|-|-|yes|
|cubehash512|-|-|-|yes|
|dha256|-|-|yes|yes|
|echo224|-|-|yes|yes|
|echo256|-|-|yes|yes|
|echo384|-|-|yes|yes|
|echo512|-|-|yes|yes|
|ed2k|-|yes|yes|yes|
|edonr224|-|-|-|yes|
|edonr256|-|-|-|yes|
|edonr384|-|-|-|yes|
|edonr512|-|-|-|yes|
|elf|-|yes|yes|yes|
|esch256|-|-|yes|yes|
|esch384|-|-|yes|yes|
|fcs16|-|yes|yes|yes|
|fletcher16|-|-|yes|yes|
|fnv-0_32|-|-|yes|yes|
|fnv-0_64|-|-|yes|yes|
|fnv-0_128|-|-|yes|yes|
|fnv-0_256|-|-|yes|yes|
|fnv-0_512|-|-|yes|yes|
|fnv-0_1024|-|-|yes|yes|
|fnv-1_32|-|-|yes|yes|
|fnv-1_64|-|-|yes|yes|
|fnv-1_128|-|-|yes|yes|
|fnv-1_256|-|-|yes|yes|
|fnv-1_512|-|-|yes|yes|
|fnv-1_1024|-|-|yes|yes|
|fnv-1a_32|-|-|yes|yes|
|fnv-1a_64|-|-|yes|yes|
|fnv-1a_128|-|-|yes|yes|
|fnv-1a_256|-|-|yes|yes|
|fnv-1a_512|-|-|yes|yes|
|fnv-1a_1024|-|-|yes|yes|
|fork256|-|-|yes|yes|
|fugue2-224|-|-|-|yes|
|fugue2-256|-|-|-|yes|
|fugue2-384|-|-|-|yes|
|fugue2-512|-|-|-|yes|
|fugue224|-|-|yes|yes|
|fugue256|-|-|yes|yes|
|fugue384|-|-|yes|yes|
|fugue512|-|-|yes|yes|
|gost|-|yes|yes|yes|
|gost:crypto-pro|-|-|yes|yes|
|groestl-224|-|-|yes|yes|
|groestl-256|-|-|yes|yes|
|groestl-384|-|-|yes|yes|
|groestl-512|-|-|yes|yes|
|hamsi224|-|-|-|yes|
|hamsi256|-|-|-|yes|
|hamsi384|-|-|-|yes|
|hamsi512|-|-|-|yes|
|has160|-|yes|yes|yes|
|haval_128_3|-|yes|yes|yes|
|haval_128_4|-|yes|yes|yes|
|haval_128_5|-|yes|yes|yes|
|haval_160_3|-|yes|yes|yes|
|haval_160_4|-|yes|yes|yes|
|haval_160_5|-|yes|yes|yes|
|haval_192_3|-|yes|yes|yes|
|haval_192_4|-|yes|yes|yes|
|haval_192_5|-|yes|yes|yes|
|haval_224_3|-|yes|yes|yes|
|haval_224_4|-|yes|yes|yes|
|haval_224_5|-|yes|yes|yes|
|haval_256_3|-|yes|yes|yes|
|haval_256_4|-|yes|yes|yes|
|haval_256_5|-|yes|yes|yes|
|jh224|-|-|yes|yes|
|jh256|-|-|yes|yes|
|jh384|-|-|yes|yes|
|jh512|-|-|yes|yes|
|joaat|-|-|yes|yes|
|kangarootwelve|-|-|yes|yes|
|keccak224|-|-|yes|yes|
|keccak256|-|-|yes|yes|
|keccak288|-|-|yes|yes|
|keccak384|-|-|yes|yes|
|keccak512|-|-|yes|yes|
|kupyna-256|-|-|yes|yes|
|kupyna-384|-|-|yes|yes|
|kupyna-512|-|-|yes|yes|
|lsh-256-224|-|-|yes|yes|
|lsh-256-256|-|-|yes|yes|
|lsh-512-224|-|-|yes|yes|
|lsh-512-256|-|-|yes|yes|
|lsh-512-384|-|-|yes|yes|
|lsh-512-512|-|-|yes|yes|
|luffa224|-|-|yes|yes|
|luffa256|-|-|yes|yes|
|luffa384|-|-|yes|yes|
|luffa512|-|-|yes|yes|
|marsupilamifourteen|-|-|yes|yes|
|md2|yes|yes|yes|yes|
|md4|-|yes|yes|yes|
|md5|yes|yes|yes|yes|
|md6-8|-|-|-|yes|
|md6-16|-|-|-|yes|
|md6-24|-|-|-|yes|
|md6-32|-|-|-|yes|
|md6-40|-|-|-|yes|
|md6-48|-|-|-|yes|
|md6-56|-|-|-|yes|
|md6-64|-|-|-|yes|
|md6-72|-|-|-|yes|
|md6-80|-|-|-|yes|
|md6-88|-|-|-|yes|
|md6-96|-|-|-|yes|
|md6-104|-|-|-|yes|
|md6-112|-|-|-|yes|
|md6-120|-|-|-|yes|
|md6-128|-|-|-|yes|
|md6-136|-|-|-|yes|
|md6-144|-|-|-|yes|
|md6-152|-|-|-|yes|
|md6-160|-|-|-|yes|
|md6-168|-|-|-|yes|
|md6-176|-|-|-|yes|
|md6-184|-|-|-|yes|
|md6-192|-|-|-|yes|
|md6-200|-|-|-|yes|
|md6-208|-|-|-|yes|
|md6-216|-|-|-|yes|
|md6-224|-|-|-|yes|
|md6-232|-|-|-|yes|
|md6-240|-|-|-|yes|
|md6-248|-|-|-|yes|
|md6-256|-|-|-|yes|
|md6-264|-|-|-|yes|
|md6-272|-|-|-|yes|
|md6-280|-|-|-|yes|
|md6-288|-|-|-|yes|
|md6-296|-|-|-|yes|
|md6-304|-|-|-|yes|
|md6-312|-|-|-|yes|
|md6-320|-|-|-|yes|
|md6-328|-|-|-|yes|
|md6-336|-|-|-|yes|
|md6-344|-|-|-|yes|
|md6-352|-|-|-|yes|
|md6-360|-|-|-|yes|
|md6-368|-|-|-|yes|
|md6-376|-|-|-|yes|
|md6-384|-|-|-|yes|
|md6-392|-|-|-|yes|
|md6-400|-|-|-|yes|
|md6-408|-|-|-|yes|
|md6-416|-|-|-|yes|
|md6-424|-|-|-|yes|
|md6-432|-|-|-|yes|
|md6-440|-|-|-|yes|
|md6-448|-|-|-|yes|
|md6-456|-|-|-|yes|
|md6-464|-|-|-|yes|
|md6-472|-|-|-|yes|
|md6-480|-|-|-|yes|
|md6-488|-|-|-|yes|
|md6-496|-|-|-|yes|
|md6-504|-|-|-|yes|
|md6-512|-|-|-|yes|
|mdc2|-|-|yes|yes|
|panama|-|-|yes|yes|
|photon-beetle|-|-|yes|yes|
|prng|-|-|yes|yes|
|radiogatun:32|-|-|yes|yes|
|radiogatun:64|-|-|yes|yes|
|ripemd128|-|yes|yes|yes|
|ripemd160|-|yes|yes|yes|
|ripemd256|-|yes|yes|yes|
|ripemd320|-|yes|yes|yes|
|romulush|-|-|-|yes|
|sha0|-|yes|yes|yes|
|sha3-224|-|-|yes|yes|
|sha3-256|-|-|yes|yes|
|sha3-384|-|-|yes|yes|
|sha3-512|-|-|yes|yes|
|sha-1|yes|yes|yes|yes|
|sha-224|-|yes|yes|yes|
|sha-256|-|yes|yes|yes|
|sha-384|-|yes|yes|yes|
|sha-512|-|yes|yes|yes|
|sha-512/224|-|yes|yes|yes|
|sha-512/256|-|yes|yes|yes|
|shabal192|-|-|-|yes|
|shabal224|-|-|-|yes|
|shabal256|-|-|-|yes|
|shabal384|-|-|-|yes|
|shabal512|-|-|-|yes|
|shake128|-|-|yes|yes|
|shake256|-|-|yes|yes|
|simd224|-|-|-|yes|
|simd256|-|-|-|yes|
|simd384|-|-|-|yes|
|simd512|-|-|-|yes|
|skein-256-8|-|-|yes|yes|
|skein-256-16|-|-|yes|yes|
|skein-256-24|-|-|yes|yes|
|skein-256-32|-|-|yes|yes|
|skein-256-40|-|-|yes|yes|
|skein-256-48|-|-|yes|yes|
|skein-256-56|-|-|yes|yes|
|skein-256-64|-|-|yes|yes|
|skein-256-72|-|-|yes|yes|
|skein-256-80|-|-|yes|yes|
|skein-256-88|-|-|yes|yes|
|skein-256-96|-|-|yes|yes|
|skein-256-104|-|-|yes|yes|
|skein-256-112|-|-|yes|yes|
|skein-256-120|-|-|yes|yes|
|skein-256-128|-|-|yes|yes|
|skein-256-136|-|-|yes|yes|
|skein-256-144|-|-|yes|yes|
|skein-256-152|-|-|yes|yes|
|skein-256-160|-|-|yes|yes|
|skein-256-168|-|-|yes|yes|
|skein-256-176|-|-|yes|yes|
|skein-256-184|-|-|yes|yes|
|skein-256-192|-|-|yes|yes|
|skein-256-200|-|-|yes|yes|
|skein-256-208|-|-|yes|yes|
|skein-256-216|-|-|yes|yes|
|skein-256-224|-|-|yes|yes|
|skein-256-232|-|-|yes|yes|
|skein-256-240|-|-|yes|yes|
|skein-256-248|-|-|yes|yes|
|skein-256-256|-|-|yes|yes|
|skein-512-8|-|-|yes|yes|
|skein-512-16|-|-|yes|yes|
|skein-512-24|-|-|yes|yes|
|skein-512-32|-|-|yes|yes|
|skein-512-40|-|-|yes|yes|
|skein-512-48|-|-|yes|yes|
|skein-512-56|-|-|yes|yes|
|skein-512-64|-|-|yes|yes|
|skein-512-72|-|-|yes|yes|
|skein-512-80|-|-|yes|yes|
|skein-512-88|-|-|yes|yes|
|skein-512-96|-|-|yes|yes|
|skein-512-104|-|-|yes|yes|
|skein-512-112|-|-|yes|yes|
|skein-512-120|-|-|yes|yes|
|skein-512-128|-|-|yes|yes|
|skein-512-136|-|-|yes|yes|
|skein-512-144|-|-|yes|yes|
|skein-512-152|-|-|yes|yes|
|skein-512-160|-|-|yes|yes|
|skein-512-168|-|-|yes|yes|
|skein-512-176|-|-|yes|yes|
|skein-512-184|-|-|yes|yes|
|skein-512-192|-|-|yes|yes|
|skein-512-200|-|-|yes|yes|
|skein-512-208|-|-|yes|yes|
|skein-512-216|-|-|yes|yes|
|skein-512-224|-|-|yes|yes|
|skein-512-232|-|-|yes|yes|
|skein-512-240|-|-|yes|yes|
|skein-512-248|-|-|yes|yes|
|skein-512-256|-|-|yes|yes|
|skein-512-264|-|-|yes|yes|
|skein-512-272|-|-|yes|yes|
|skein-512-280|-|-|yes|yes|
|skein-512-288|-|-|yes|yes|
|skein-512-296|-|-|yes|yes|
|skein-512-304|-|-|yes|yes|
|skein-512-312|-|-|yes|yes|
|skein-512-320|-|-|yes|yes|
|skein-512-328|-|-|yes|yes|
|skein-512-336|-|-|yes|yes|
|skein-512-344|-|-|yes|yes|
|skein-512-352|-|-|yes|yes|
|skein-512-360|-|-|yes|yes|
|skein-512-368|-|-|yes|yes|
|skein-512-376|-|-|yes|yes|
|skein-512-384|-|-|yes|yes|
|skein-512-392|-|-|yes|yes|
|skein-512-400|-|-|yes|yes|
|skein-512-408|-|-|yes|yes|
|skein-512-416|-|-|yes|yes|
|skein-512-424|-|-|yes|yes|
|skein-512-432|-|-|yes|yes|
|skein-512-440|-|-|yes|yes|
|skein-512-448|-|-|yes|yes|
|skein-512-456|-|-|yes|yes|
|skein-512-464|-|-|yes|yes|
|skein-512-472|-|-|yes|yes|
|skein-512-480|-|-|yes|yes|
|skein-512-488|-|-|yes|yes|
|skein-512-496|-|-|yes|yes|
|skein-512-504|-|-|yes|yes|
|skein-512-512|-|-|yes|yes|
|skein-1024-8|-|-|yes|yes|
|skein-1024-16|-|-|yes|yes|
|skein-1024-24|-|-|yes|yes|
|skein-1024-32|-|-|yes|yes|
|skein-1024-40|-|-|yes|yes|
|skein-1024-48|-|-|yes|yes|
|skein-1024-56|-|-|yes|yes|
|skein-1024-64|-|-|yes|yes|
|skein-1024-72|-|-|yes|yes|
|skein-1024-80|-|-|yes|yes|
|skein-1024-88|-|-|yes|yes|
|skein-1024-96|-|-|yes|yes|
|skein-1024-104|-|-|yes|yes|
|skein-1024-112|-|-|yes|yes|
|skein-1024-120|-|-|yes|yes|
|skein-1024-128|-|-|yes|yes|
|skein-1024-136|-|-|yes|yes|
|skein-1024-144|-|-|yes|yes|
|skein-1024-152|-|-|yes|yes|
|skein-1024-160|-|-|yes|yes|
|skein-1024-168|-|-|yes|yes|
|skein-1024-176|-|-|yes|yes|
|skein-1024-184|-|-|yes|yes|
|skein-1024-192|-|-|yes|yes|
|skein-1024-200|-|-|yes|yes|
|skein-1024-208|-|-|yes|yes|
|skein-1024-216|-|-|yes|yes|
|skein-1024-224|-|-|yes|yes|
|skein-1024-232|-|-|yes|yes|
|skein-1024-240|-|-|yes|yes|
|skein-1024-248|-|-|yes|yes|
|skein-1024-256|-|-|yes|yes|
|skein-1024-264|-|-|yes|yes|
|skein-1024-272|-|-|yes|yes|
|skein-1024-280|-|-|yes|yes|
|skein-1024-288|-|-|yes|yes|
|skein-1024-296|-|-|yes|yes|
|skein-1024-304|-|-|yes|yes|
|skein-1024-312|-|-|yes|yes|
|skein-1024-320|-|-|yes|yes|
|skein-1024-328|-|-|yes|yes|
|skein-1024-336|-|-|yes|yes|
|skein-1024-344|-|-|yes|yes|
|skein-1024-352|-|-|yes|yes|
|skein-1024-360|-|-|yes|yes|
|skein-1024-368|-|-|yes|yes|
|skein-1024-376|-|-|yes|yes|
|skein-1024-384|-|-|yes|yes|
|skein-1024-392|-|-|yes|yes|
|skein-1024-400|-|-|yes|yes|
|skein-1024-408|-|-|yes|yes|
|skein-1024-416|-|-|yes|yes|
|skein-1024-424|-|-|yes|yes|
|skein-1024-432|-|-|yes|yes|
|skein-1024-440|-|-|yes|yes|
|skein-1024-448|-|-|yes|yes|
|skein-1024-456|-|-|yes|yes|
|skein-1024-464|-|-|yes|yes|
|skein-1024-472|-|-|yes|yes|
|skein-1024-480|-|-|yes|yes|
|skein-1024-488|-|-|yes|yes|
|skein-1024-496|-|-|yes|yes|
|skein-1024-504|-|-|yes|yes|
|skein-1024-512|-|-|yes|yes|
|skein-1024-520|-|-|yes|yes|
|skein-1024-528|-|-|yes|yes|
|skein-1024-536|-|-|yes|yes|
|skein-1024-544|-|-|yes|yes|
|skein-1024-552|-|-|yes|yes|
|skein-1024-560|-|-|yes|yes|
|skein-1024-568|-|-|yes|yes|
|skein-1024-576|-|-|yes|yes|
|skein-1024-584|-|-|yes|yes|
|skein-1024-592|-|-|yes|yes|
|skein-1024-600|-|-|yes|yes|
|skein-1024-608|-|-|yes|yes|
|skein-1024-616|-|-|yes|yes|
|skein-1024-624|-|-|yes|yes|
|skein-1024-632|-|-|yes|yes|
|skein-1024-640|-|-|yes|yes|
|skein-1024-648|-|-|yes|yes|
|skein-1024-656|-|-|yes|yes|
|skein-1024-664|-|-|yes|yes|
|skein-1024-672|-|-|yes|yes|
|skein-1024-680|-|-|yes|yes|
|skein-1024-688|-|-|yes|yes|
|skein-1024-696|-|-|yes|yes|
|skein-1024-704|-|-|yes|yes|
|skein-1024-712|-|-|yes|yes|
|skein-1024-720|-|-|yes|yes|
|skein-1024-728|-|-|yes|yes|
|skein-1024-736|-|-|yes|yes|
|skein-1024-744|-|-|yes|yes|
|skein-1024-752|-|-|yes|yes|
|skein-1024-760|-|-|yes|yes|
|skein-1024-768|-|-|yes|yes|
|skein-1024-776|-|-|yes|yes|
|skein-1024-784|-|-|yes|yes|
|skein-1024-792|-|-|yes|yes|
|skein-1024-800|-|-|yes|yes|
|skein-1024-808|-|-|yes|yes|
|skein-1024-816|-|-|yes|yes|
|skein-1024-824|-|-|yes|yes|
|skein-1024-832|-|-|yes|yes|
|skein-1024-840|-|-|yes|yes|
|skein-1024-848|-|-|yes|yes|
|skein-1024-856|-|-|yes|yes|
|skein-1024-864|-|-|yes|yes|
|skein-1024-872|-|-|yes|yes|
|skein-1024-880|-|-|yes|yes|
|skein-1024-888|-|-|yes|yes|
|skein-1024-896|-|-|yes|yes|
|skein-1024-904|-|-|yes|yes|
|skein-1024-912|-|-|yes|yes|
|skein-1024-920|-|-|yes|yes|
|skein-1024-928|-|-|yes|yes|
|skein-1024-936|-|-|yes|yes|
|skein-1024-944|-|-|yes|yes|
|skein-1024-952|-|-|yes|yes|
|skein-1024-960|-|-|yes|yes|
|skein-1024-968|-|-|yes|yes|
|skein-1024-976|-|-|yes|yes|
|skein-1024-984|-|-|yes|yes|
|skein-1024-992|-|-|yes|yes|
|skein-1024-1000|-|-|yes|yes|
|skein-1024-1008|-|-|yes|yes|
|skein-1024-1016|-|-|yes|yes|
|skein-1024-1024|-|-|yes|yes|
|sm3|-|-|yes|yes|
|streebog256|-|-|yes|yes|
|streebog512|-|-|yes|yes|
|sum8|-|yes|yes|yes|
|sum16|-|yes|yes|yes|
|sum24|-|yes|yes|yes|
|sum32|-|yes|yes|yes|
|sum40|-|-|yes|yes|
|sum48|-|-|yes|yes|
|sum56|-|-|yes|yes|
|sum64|-|-|yes|yes|
|sum_bsd|yes|yes|yes|yes|
|sum_minix|-|-|yes|yes|
|sum_sysv|yes|yes|yes|yes|
|tiger|-|yes|yes|yes|
|tiger2|-|yes|yes|yes|
|tiger128|-|yes|yes|yes|
|tiger160|-|yes|yes|yes|
|tiger-128-4-php|-|-|yes|yes|
|tiger-160-4-php|-|-|yes|yes|
|tiger-192-4-php|-|-|yes|yes|
|tree:tiger|-|yes|yes|yes|
|tree:tiger2|-|yes|yes|yes|
|vsh|-|-|yes|yes|
|whirlpool0|-|yes|yes|yes|
|whirlpool1|-|yes|yes|yes|
|whirlpool2|-|yes|yes|yes|
|xoodyak|-|-|yes|yes|
|xor8|-|yes|yes|yes|
|xxhash32|-|-|yes|yes|

## See also

- [Release notes of all Jacksum versions](https://github.com/jonelo/jacksum/blob/main/RELEASE-NOTES.txt)
- [https://loefflmann.blogspot.com/2021/05/jacksum-3-is-on-web.html](https://loefflmann.blogspot.com/2021/05/jacksum-3-is-on-web.html)
