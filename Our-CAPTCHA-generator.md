I use a CAPTCHA generator from my university login page.
There is two method that i understand to break my university CAPTCHA.

### 1. Decode url of source image...
### 2. Read CAPTCHA using machine learning...

Let's see what IAUN CAPTCHA works...

***

### 1. Decode url of source image

In this table you can see source url of images

|SOURCE (url encoded) |CODE|
|------|-----|
|d%2fDWOiT5WYDgKxsoYLNQ%2fUn9GzUNz0ydr2QAI4EPVHM%3d|36471|
|VioZpgyWs7VVzUqMtjBWZ3b0l2%2fb42LRXcoSCiorXas%3d|32561|
|KKU84FcVkQ%2fSBtKk%2b6yMNfnI31tZZCbWwB%2fLdVP0OsQ%3d|65821|
|5D%2fyoyJi0eUpAK5cQkopcmBZZmSjEiueo2C3F3IWQCw%3d|35472|
|5c%2fhxPrr2HINN0Sx8XgEjAPOxbYUlJD05HvGIP2Tw5I%3d|72835|

After i decode urls :

|SOURCE (url decoded) |CODE|
|------|-----|
|d/DWOiT5WYDgKxsoYLNQ/Un9GzUNz0ydr2QAI4EPVHM=|36471|
|VioZpgyWs7VVzUqMtjBWZ3b0l2/b42LRXcoSCiorXas=|32561|
|KKU84FcVkQ/SBtKk+6yMNfnI31tZZCbWwB/LdVP0OsQ=|65821|
|5D/yoyJi0eUpAK5cQkopcmBZZmSjEiueo2C3F3IWQCw=|35472|
|5c/hxPrr2HINN0Sx8XgEjAPOxbYUlJD05HvGIP2Tw5I=|72835|

#### *From the like of encrypted text (the length and the characters) i think the encryption method is AES 256*
#### But we haven't the key :)
#### **Note** : The codes again encrypted with base64 method. ( because the last character `=` and the length)

Yeah ! Of course ! There is a Relation between url and code ! But i don't know what is the relation between those.
Maybe they use salt to make this hash code. Maybe this isn't a hash and this is a encrypted text. What is the key ?
Yes ! We can break this encrypted text but we have not enough time. 
So i use second method to read CAPTCHA.

From eetimes : 
>
Faster supercomputer (as per Wikipedia): 10.51 Pentaflops = 10.51 x 1015 Flops [Flops = Floating point operations per second]
No. of Flops required per combination check: 1000 (very optimistic but just assume for now)
No. of combination checks per second = (10.51 x 1015) / 1000 = 10.51 x 1012
No. of seconds in one Year = 365 x 24 x 60 x 60 = 31536000
No. of Years to crack AES with 128-bit Key = (3.4 x 1038) / [(10.51 x 1012) x 31536000]
                = (0.323 x 1026)/31536000
                = 1.02 x 1018
                = 1 billion billion years

<img src="http://m.eet.com/media/1158621/aes_security_fig4.jpg"/>
>
Time to crack Cryptographic Key versus Key size
As shown above, even with a supercomputer, it would take 1 billion billion years to crack the 128-bit AES key using brute force attack. This is more than the age of the universe (13.75 billion years). If one were to assume that a computing system existed that could recover a DES key in a second, it would still take that same machine approximately 149 trillion years to crack a 128-bit AES key.
There are more interesting examples. The following snippet is a snapshot of one the technical papers from Seagate titled "128-bit versus 256-bit AES encryption" to explain why 128-bit AES is sufficient to meet future needs.



So Nevermind :)



### 2. Read CAPTCHA using machine learning

For start this method go to next page.