---
title: "crackmes.one: cracknkeygen"
date: 2026-12-01
draft: false
tags: ["rev", "crackme", "keygen", "ida", "python"]
---

A tiny crackme that rejects the one word it seems to want. Instead of patching it, I wrote a small keygen that builds a different string with the same magic sum.

<!--more-->

**Challenge:** cracknkeygen by [0xdecaf](https://crackmes.one/user/0xdecaf)\
**Platform:** crackmes.one\
**Difficulty:** 2.2\
**Category:** Reverse Engineering\
**Tools:** Detect It Easy, IDA, Python

We get a binary, and I started with a bit of analysis. First I loaded the file in Detect It Easy to look for packing or weird entropy. It was clean, so nothing was hiding. Then I looked at the strings and found `strlen`, `strcmp`, and two interesting words: "secret" and "you did it!".

![Strings found with Detect It Easy](/img/posts/cracknkeygen/1.png)

Next I ran the program without any argument. It tells me the format: it expects a string as an argument.

![Running the crackme without an argument](/img/posts/cracknkeygen/2.png)

I confirmed that with a second run, this time giving it a random word. It just answers "sorry...".

![Running the crackme with a random word](/img/posts/cracknkeygen/3.png)

So the goal is to find the right string to give as an argument.

## Reading the code

I loaded the binary in IDA and jumped to the "you did it!" string, which led me to the main function:

![The main function in IDA](/img/posts/cracknkeygen/4.png)

The structure is simple. If I pass an argument, the program runs a test, and if I don't, it prints the format message.

But what really happens when I pass an argument? First, the program computes a sum called `v7`. For each letter of a hidden string, it XORs the letter with its position (0, 1, 2...) and adds the result to the sum:

![The loop that computes v7](/img/posts/cracknkeygen/5.png)

That hidden string, `aSecret`, is just the word "secret" we saw earlier in the strings:

![aSecret in memory](/img/posts/cracknkeygen/6.png)

Then comes this test:

![The strcmp test](/img/posts/cracknkeygen/7.png)

It checks whether I typed "secret", and if I did, it says sorry and I fail. Weird, right? Why would the most obvious word be forbidden? Let's look at the next part.

![The second loop and the final comparison](/img/posts/cracknkeygen/8.png)

Here the program does the same math on *my* string, stores the sum in `v5`, and compares it with `v7`.

So typing "secret" would give `v5 == v7`, of course, since it's the same word. But the `strcmp` stops us right before that. We could patch the program to let "secret" through and get the "you did it!" message, but that's not how the challenge is meant to be solved. The real goal is to find a **different** string that gives the same sum as "secret".

## Building the keygen

`v7` never changes, because "secret" is a constant, so I only had to compute it once. I did it in Python and got **635**.

Now I need a string whose letters, XORed with their positions, add up to 635. The easy way is to pick numbers that add up to 635 and turn them into letters. I split 635 into 80 + 80 + 80 + 72 + 95 + 95 + 95 + 38. You can split it any way you like, as long as two things stay true: the total is always 635, and the characters you get are readable. If they are not, just add a bit to one number and take the same amount from another.

To get the letters, I XOR each number with its position. XOR undoes itself, so that gives the character that the program will turn back into the number I wanted.

Here is my keygen:

```python
secret = "secret"
v7 = 0
for i in range(len(secret)):
    v7 += i ^ ord(secret[i])
print(v7)

f = [80, 80, 80, 72, 95, 95, 95, 38]
flag = []
for j in range(8):
    flag.append(chr(f[j] ^ j))
print("".join(flag))
```

It prints the sum and then a key:

```
635
PQRK[ZY!
```

I gave that key to the crackme, with single quotes so the shell doesn't mess with the `[` and the `!`:

```
./crackme 'PQRK[ZY!'
you did it!
```

**One valid key:** `PQRK[ZY!`
