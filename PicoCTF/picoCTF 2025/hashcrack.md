# 'hashcrack'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Cryptography-crimson?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-5/5-aqua?style=for-the-badge)

## Description

A company stored a secret message on a server which got breached due to the admin using weakly hashed passwords. Can you gain access to the secret stored within the server? Access the server using 
`nc verbal-sleep.picoctf.net 52518`

## Files/ Setup

I used the picoCTF webshell for the connection and used a Kali-VM for the tools, since they were already installed on it.

## Analysis

Right off, i connected to the server. In there, it gave me a hash. I noticed that the hash didn't change if I reconnected.

Since no information about the hash was given, I first needed to find out which hashing- algorithm was used. For that, I used `hashid`:

```bash
hashid <hash>
```

This confirmed that we have a MD-5 hash. Since the description noticed that the passwords are weak, I used `hashcat` to crack it. Furthermore, for weak password, the "rockyou"- files are most of the times a great starting point, so I downloaded it and transferred the hash into a file called "hash.txt".

After that, I ran hashcat using the following command:

```bash
hashcat -m 0 -a 0 -o cracked3.txt hash3.txt rockyou.txt
```

Hereby, `-m 0` stands for the algorithm MD-5. For the following algorithms, I used `-m=100` for SHA-1 and `-m=1400` for SHA-256. This algorithm cracked the hash quite quickly and got me "password123". 

I typed it in, but there was a second hash. So I repeated the steps, this time it was a SHA-1 hash. It resulted in "letmein" as the password.

For the third and final hash, it was a SHA-256 hash that resulted in "qwery098". 

After entering the final password, it showed me the flag.

## Solution Steps

1. Connect to the server
2. Copy the give hash and find out which type it is
3. Use hashcat and "rockyou.txt" to find out what the password is
4. Repeat until you see the flag

## Flag

`picoCTF{UseStr0nG_h@shEs_&PaSswDs!_70ffa57c}`

## Key Insights

Hashing is a great option, but if the passwords are weak, it is easy to crack, no matter which hashing- algoithm you use.

This challange offered a great overview of how hash- cracking worked and also, helped to dive in more into the theoretical aspects behind hashes, e.g. what the hash- length says about the algorithm.

It was very fun and one of the most educational ones yet, since it implied learning about and using cruicial cybersecurity programs and frameworks. This is especially good if you learn by using them. For me, I never used hashcat, but could now use and expirience how powerful this tool actually is.

## Tools Used

- hashid: In order to find out which hashing- algorithm was used
- hashcat: A powerful tool that can crack hashes in seconds
- [rockyou.txt](https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt): A powerful list of commonly used password.