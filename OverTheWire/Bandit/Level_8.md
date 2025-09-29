# Level 8 → Level 9

## Description

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

## Approach

We know that there is only one word in `data.txt` appears once. Because the file is very large, we need to filter it.

First we use sort to sort the words in the file. Using `uniq`, we can assign every word a number, which represents the amount of times it appears and make the lines of the file from a list into a set.

After that, it's simple to just filter it by the number "1", which will give out the answer.

## Solution Steps

```bash
sort data.txt | uniq -c | grep '^ *1'
```

## Review

It is interesting to order and filter all the words in a file in order to make it easier to filter. Otherwise, reading large word files would be stressful.

## Tools Used

- sort
- uniq
- grep
