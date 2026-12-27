# Cayla AI

| Field | Value |
| --- | --- |
| title | Cayla AI |
| image | ![](https://aedtpworld.com/icons/caylaai.png) |
| caption | The Cayla AI logo |
| screenshot | ![](https://raw.githubusercontent.com/aedtpworldawfl/images/main/Cayla_AI1.jpg) |
| screenshot | ![](https://raw.githubusercontent.com/aedtpworldawfl/images/main/Cayla_AI2.jpg) |
| screenshot | ![](https://raw.githubusercontent.com/aedtpworldawfl/images/main/Cayla_AI3.jpg) |
| Type | Educational AI chat assistant |
| Developer | [AEDTP WORLD](https://aedtpworld.com/wikiworld/index.php/AEDTP_WORLD) |
| Founding Date | 2nd December, 2026 (Wednesday) |
| Written in | PHP and JavaScript |
| Platform | Web, installable as an app (PWA) |
| Storage | JSON, with optional MySQL database |
| Availability | 24/7 |
| Website | [aedtpworld.com/ai/cayla](https://aedtpworld.com/ai/cayla) |
| API | [ai.php](https://aedtpworld.com/ai/cayla/ai.php) |
| Access | Free, no login for chat and API |



**Cayla AI** is a chat assistant made by [AEDTP WORLD](https://aedtpworld.com/wikiworld/index.php/AEDTP_WORLD). It is described as an educational AI for learners, professionals and creators, with personalized learning, research help and 24/7 support.[^1] Cayla can make mistakes, so answers should be checked.

## Overview

Cayla answers short text messages in a chat page. She does not remember earlier messages: each message is answered on its own, so a command and its data must be sent in one message.[^2] Chat history is kept only in the user's own browser, and the server never sees old messages.[^2]

She is *self-hosted*: she answers from question-and-answer pairs that an administrator teaches her, and from the administrator's own links, which she reads live. She can also ask the Brainx memory site. No outside AI service is needed.

## Key features

* Advanced natural language understanding
* Personalized learning and recommendations
* Research and academic assistance
* Creative writing and idea generation
* Business strategy and productivity support
* Language learning and fluency development
* 24/7 availability
* User-friendly and educational interface

## How Cayla answers

Cayla follows the same steps in the chat page and in the API:[^2]

1. The message is trimmed and trailing question marks are removed, so *hello* and *hello?* are the same.
2. Safety: a message that tries to teach Cayla (for example *remember that...* or *from now on...*) is refused. Users can never teach her.
3. Think: copy, count, odd-one-out, pattern and reverse questions are worked out by Cayla herself and are never searched.
4. Maths: messages that start with *solve*, *calculate* or *evaluate* are calculated. For example, *solve 2+2* gives 4.
5. Do you know: a question such as *Do you know Meta AI?* is checked in the memory (see Memory below) and answered Yes or No.
6. Training: an exact match in the taught question and answer list is returned first.
7. Memory: if the question matches a left-side pattern in *qatag.json*, it is sent to the memory site.
8. Live knowledge: if there is no answer yet, Cayla reads the knowledge base live. If it has no answer, she reads the ranked links (rank 1, 2 and 3).
9. Closest training match: used if the live read finds nothing.
10. Fallback: if there is still no answer, Cayla says she has not learned it yet.[^2]

### Memory

Cayla can ask a separate memory site, called Brainx, for answers. The address is set in one line of the configuration file, $MEMORY, and Cayla adds memory.php?q= and the plain question to it, with no encoding. For example, *ice cream* is sent as $MEMORY/memory.php?q=ice cream.[^2]

Cayla knows which questions Brainx can answer from storage/qatag.json. This file holds only the **left side** patterns, such as *what is $word*, *define $word* and *tell me about $word*. The full left and right list stays on the Brainx side, in its own data/qatags.json.



**How Cayla uses the memory**

| Situation | What Cayla does |
| --- | --- |
| The question matches a left-side pattern | She sends the plain question to the memory and shows its answer. |
| The question does not match, or the memory has no answer | She answers by herself. |
| • Do you know Meta AI?* and the memory finds it | • Yes, I Know Meta AI* |
| • Do you know Meta AI?* and the memory does not find it | • No, I don't Know Meta AI* |



### Search command

When a message starts with *search*, for example *Search Meta AI*, Cayla sends only the subject (*Meta AI*) to the knowledge base. The words *what is* are no longer added, because some systems already use them. *Search ... on Wikipedia* is not changed and still opens a Wikipedia summary.

### Dictionary card

For *define {word}*, *meaning of {word}* and *what does {word} mean*, the chat page shows a dictionary card with the word, its pronunciation text, part of speech, meaning, an example, and synonyms and antonyms when they exist. All text on the card is white.

### Live knowledge

Cayla does not crawl websites and does not store what she reads. At the moment of the chat she reads the knowledge base first, then up to three ranked links, answers, and forgets the page.[^2] Each link has a short time limit, and a link that is down is skipped.[^2] The source link of an answer is shown with it.

### Clean answers only

Cayla shows only the final answer. If a link or the knowledge base returns a web page, a security check page, raw JSON or a script instead of an answer, Cayla does not show it. She uses only the answer text, or says "Sorry, try again".[^2]

## Features

* **Chat**: simple chat page with Day and Night themes.
* **Voice typing**: speech is turned into text and sent like a typed message.
* **Personality**: the user chooses a personality. Cayla uses short lines taught by the admin for greeting, searching, found and no-result moments. Neutral uses her normal words.
* **Install as an app**: Cayla can be installed on a phone or computer, and the page shell works offline. An internet connection is still needed to answer.
* **Training**: admins teach questions and answers, add them in bulk, and manage links behind a login.
* **Memory**: Cayla can ask the Brainx memory site for answers, and can say whether she knows a word or name.
* **Dictionary card**: a clean card for word meanings.
* **Library**: a page for people to see the links, for display only. Cayla does not read the Library.
* **Submit a link**: visitors can send a link to the waiting room for the admin to review.

## Training

All training pages are behind an administrator login.



**Training pages**

| Page | Name | Purpose |
| --- | --- | --- |
| /training/ | Teach | Type an input and an output. A new pair starts at count 1; the same pair again adds 1. |
| /training/chat/ | Live Test | Type an input only. Press *Correct* to add 1, or *Wrong* to go and teach the right answer. |
| /training/data/ | Data | See, search, edit and delete entries, including multi-delete with select all. |
| /training/bulk/ | Bulk | Paste raw JSON, import a TXT or JSON file, and export JSON, TXT or SQL. |



### Exports

* **JSON** and **TXT** carry the same data. TXT is only a way to move data in and out; a .txt file is never saved on the server.
* **SQL** is MySQL-ready, utf8mb4, escaped, uses CREATE TABLE IF NOT EXISTS, and lists rows in ID order, not by count.

### Storage

Storage is always JSON until the administrator switches to the database by hand. There is no automatic switch.



**JSON size guide**

| Size | Meaning |
| --- | --- |
| Up to 500 KB | Use JSON. |
| 700 KB | Warning: start an SQL backup. |
| 900 KB | Must switch to the database manually. |
| 1 MB | Hard limit. Saves are refused so data is never damaged. |



To switch to the database:

1. Download the SQL export from the Bulk page.
2. Import it in phpMyAdmin.
3. Set *USE_DB* to *true* in Config.php.

## SHOW commands

SHOW commands run inside the chat page and never reach the server. Send the command and the data in one message.[^2] A link must start with https:// or http://.



**Some SHOW commands**

| Command | What it does |
| --- | --- |
| show image https://... | Shows the picture, 250px wide |
| show video https://... | Shows a video player |
| show youtube https://youtu.be/... | Shows a privacy-friendly YouTube embed |
| show map Eiffel Tower, Paris | Shows a map of the place |
| show raw your text | Shows only what you sent, as plain copyable text |
| show code your code | Shows code with a Copy button; it is never run |
| show json {"a":1} | Shows neat, formatted JSON |
| show table a,b,c | Turns lines into a table |
| show qr https://example.com | Makes a QR code |
| show countdown 2026-12-25 | Shows a live countdown in UTC |



Other commands include *show gif*, *show audio*, *show pdf*, *show link*, *show download*, *show color*, *show list*, *show markdown*, *show base64*, *show count*, *show time* and *show help*. Typing *export chat* downloads the chat history, and *clear chat* clears it.[^2]

## API

Cayla has a public JSON endpoint, ai.php. It needs no key and no login, and any website may call it.[^3]



| Item | Details |
| --- | --- |
| Method | GET or POST |
| Parameter | chat (the message; the first 2000 characters are read) |
| Response | JSON with question, answer, title, description, url and found |
| No answer | found is false and answer holds the fallback text |
| Empty message | found is false with an error (HTTP 400) |
| Caching | Not cached; every call is answered fresh |



Example request:


```
https://aedtpworld.com/ai/cayla/ai.php?chat=solve 2+2
```


Example response:


```
{"question":"solve 2+2","answer":"4","title":"Solved","description":"4","url":"","found":true}
```


The API guide also provides a small script, *CaylaAI.ask()*, with timeout, retry and cache options, and a ready-made chat box.[^3] Answers should be shown as plain text and never inserted as HTML.[^3]

## Privacy and storage

* Chat history stays in the user's browser (IndexedDB, with localStorage as a backup).[^2]
* Each user's theme and personality are stored under a hashed value of the IP address, not the raw address.[^2]
* Cayla does not store the pages she reads live.[^2]

## Security

* Change the default administrator password before going live.
* Admin forms use CSRF tokens, and the session cookie is HttpOnly and SameSite.
* Chat text is always shown as plain text, never as HTML.
* The storage folder, Config.php and lib.php are blocked from direct web access.

----

==Cayla can make mistakes.== Teach her, test her, and correct her until she is right.

## See also

* [AEDTP WORLD](https://aedtpworld.com/wikiworld/index.php/AEDTP_WORLD)
* [AWFLWIKIWORLD](https://aedtpworld.com/wikiworld/index.php/AWFLWIKIWORLD)
* [How To Use AWFLWIKITEXT](https://aedtpworld.com/wikiworld/index.php/How_To_Use_AWFLWIKITEXT)

## External links

* [Cayla AI](https://aedtpworld.com/ai/cayla)
* [About Cayla AI](https://aedtpworld.com/ai/cayla/about)
* [Cayla AI API](https://aedtpworld.com/ai/cayla/api.php)

## References


[Q18](https://aedtpworld.com/wikidata/Q18)
[D:18](https://aedtpworld.com/wikiworld/index.php/D%3A18)

[Category:Technology](https://aedtpworld.com/wikiworld/index.php/Category%3ATechnology)

[^1]: Cayla AI site description, [Cayla AI](https://aedtpworld.com/ai/cayla).
[^2]: Cayla AI documentation, [About Cayla AI](https://aedtpworld.com/ai/cayla/about).
[^3]: Cayla AI API guide, [Cayla AI API](https://aedtpworld.com/ai/cayla/api.php).
