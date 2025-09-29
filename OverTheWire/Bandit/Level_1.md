# Level 1 → Level 2

## Description

The password for the next level is stored in a file called - located in the home directory

## Approach

This solution wasn't as straight forward. 
This is because `-` isn't a usual file name. Therefore, I couldn't just use `cat -` and had to use `cat < -`.

## Solution Steps

```bash
cat < -
```

## Tools Used

- cat