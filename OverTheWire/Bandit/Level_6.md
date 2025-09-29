# Level 6 → Level 7

## Description

The password for the next level is stored somewhere on the server and has all of the following properties:

- owned by user bandit7
- owned by group bandit6
- 33 bytes in size


## Solution Steps

```bash
find / -type f -size 33c -user bandit7 -group bandit6
```

Then just print out the solution form the solution file.

```bash
cat /var/lib/dpkg/info/bandit7.password
```

## Tools Used

- find
- cat

> *(This challenge was very basic, so only key steps and tools are listed.)*