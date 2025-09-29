# Level 4 → Level 5

## Description

The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.

## Solution Steps

```bash
for file in *; do
        cat < "$file"
        echo
done
```

## Tools Used

- cat
- (loop)

> *(This challenge was very basic, so only key steps and tools are listed.)*
