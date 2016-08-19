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

#### * From the like of encrypted text (the length and the characters) i think the encryption method is AES 256 *
#### But we haven't the key :)

Yeah ! Of course ! There is a Relation between url and code ! But i don't know what is the relation between those.
Maybe they use salt to make this hash code. Maybe this isn't a hash and this is a encrypted text. What is the key ?
Yes ! We can break this encrypted text but we have not enough time. 
So i use second method to read CAPTCHA.

### 2. Read CAPTCHA using machine learning

For start this method go to next page.