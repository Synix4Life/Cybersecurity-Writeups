# Level 5 → Level 6

## Description

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

- human-readable
- 1033 bytes in size
- not executable

## Approach

## Solution Steps

```bash
find inhere/ -type f -size 1033c ! -executable
```

## Tools Used

- find
