# Level 9 → Level 10

## Description

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

## Solution Steps

```bash
grep -a '==' data.txt
```

## Tools Used

- grep

> *(This challenge was very basic, so only key steps and tools are listed.)*