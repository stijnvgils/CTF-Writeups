Tryhackme - corridor

- Write-Up Author: stijn.vgils

## Challenge Description:

> Beginner-friendly TryHackMe room focused on hash cracking and IDOR.

<small>note for other beginners: it can take a while to get to the right steps in these challenges. This writeup is meant as a guide for when youre stuck, don't get demotivated just because trial and error wasn't documented; there was definitely a lot of trial and error in most of the challenges I do.</small>

---

# Writeup

## Enumeration

#### nmap (port enumeration)

`nmap -p- -T4 <ip>`

![nmap scan](images/nmap-scan.png)

- 80: This is the website, it looks like a hallway...

#### GoBuster (webpage enumeration)

`gobuster dir -u http://<ip>/ -w /usr/share/wordlists/dirb/big.txt -x php,txt,js`

This found nothing, let's take a look at the website itself.
![webpage](images/webpage.png)

## Gathering information
#### usemap
I inspected the page's source code, and saw an option in the HTML img tag I had never seen before: `usemap=#image-map`.
On [w3schools.com](https://www.w3schools.com/tags/att_usemap.asp), I saw "The `usemap` attribute specifies an image (or an object) as an image map (an image map is an image with clickable areas)." I went back to the homepage and found out that the doors were actually clickable!

#### Collecting hashes
Each door redirected me to a URL with a value that I'm quite sure are hashes (in combination with the challenge description, "they look an awful lot like a hash, don't they?"). After pressing all doors, I had 13 hashes.
```
c4ca4238a0b923820dcc509a6f75849b
c81e728d9d4c2f636f067f89cc14862c
eccbc87e4b5ce2fe28308fd9f2a7baf3
a87ff679a2f3e71d9181a67b7542122c
e4da3b7fbbce2345d7772b0674a318d5
1679091c5a880faf6fb5e6087eb1b2dc
8f14e45fceea167a5a36dedd4bea2543
c51ce410c124a10e0db5e4b97fc2af39
c20ad4d76fe97759aa27a0c99bff6710
6512bd43d9caa6e02c990b0a82652dca
d3d9446802a44259755d38e6d163e820
45c48cce2e2d7fbdea1afc51c7c6ad26
c9f0f895fb98ab9159f51fd0297e236d
```

### Cracking hashes
I put the hashes in a file called hashes.txt, and used John the ripper to crack hashes. John the Ripper is an open-source password security auditing and offline password-cracking tool, it tests password strength by taking stored password hashes, generating candidate passwords, and checking for matches. I asked an AI to check what hash algorithm is used, and found it uses MD5.
Cracking with John (`john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt`)

![John Scan](images/john.png)

The hashes represent the numbers 1 through 13!
```
c4ca4238a0b923820dcc509a6f75849b -> 1
c81e728d9d4c2f636f067f89cc14862c -> 2
eccbc87e4b5ce2fe28308fd9f2a7baf3 -> 3
a87ff679a2f3e71d9181a67b7542122c -> 4
e4da3b7fbbce2345d7772b0674a318d5 -> 5
1679091c5a880faf6fb5e6087eb1b2dc -> 6
8f14e45fceea167a5a36dedd4bea2543 -> 7
c9f0f895fb98ab9159f51fd0297e236d -> 8
45c48cce2e2d7fbdea1afc51c7c6ad26 -> 9
d3d9446802a44259755d38e6d163e820 -> 10
6512bd43d9caa6e02c990b0a82652dca -> 11
c20ad4d76fe97759aa27a0c99bff6710 -> 12
c51ce410c124a10e0db5e4b97fc2af39 -> 13
```

### Finding the flag
The challenge description mentions IDOR (Insecure direct object references). IDOR vulnerabilities are a type of access control vulnerability that arises when an application uses user-supplied input to access objects directly. I suspected the flag would be in room number 14 or 0, as this fits into the existing sequence properly, so I hashed these with MD5 to try this in a URL.

![Hashes](images/hashing.png)

I tried `aab3238922bcc25a6f606eb525ffdc56` (14) first, the page wasn't found. So I tried `cfcd208495d565ef66e7dff9f98764da` (0), this revealed a secret page! The flag was displayed on this page: flag{2477ef02448ad9156661ac40a6b8862e} 🥳

![flag](images/flag.png)