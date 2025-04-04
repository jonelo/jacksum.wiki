# Hashcat vs. Jacksum

> [!NOTE]
> **Hashcat is one of the best tools for password cracking. Jacksum covers all other use cases :-)**

Jacksum and Hashcat are both hash tools. However, there is a significant difference in the use cases they support and for which they are designed. The following table should help you to understand these differences.

  | Use Case 1 | Use Case 2 | Use Case 3 | Use Case 4
-- | -- | -- | -- | --
  | Calc Hash Values | Find Files by their Hash Value | Find Hash Functions/CRC definitions | Crack Passwords
  |   |   |   |  
**File/Data** | available | *wanted* | available | *wanted*
**Algorithm** | available | available | *wanted* | available
**Hash** | *wanted* | available | available | available
  |   |   |   |  
**Jacksum** | supported | supported | supported | limited *)
**Hashcat** | - | - | - | supported

*) Jacksum does not support dedicated password hash functions that only accept character strings that must not exceed a certain length of a few bytes. If that is not an issue, it can be done by Jacksum, but is requires a two step approach using a primitive rainbow table:

```
> jacksum -a md5 --string-list rockyou.txt > rainbow.txt
> grep $md5hash rainbow.txt
```


