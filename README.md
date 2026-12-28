# Vibe-Learning

**Turn any physical book into an interactive study session.**

Point a document camera or your phone at your book, show it to your favorite AI (Claude, ChatGPT, Grok or Gemini), grab a pen and paper, and fill in the knowledge you're missing as you go.

## The Story

While I was a student at Harvard, I spent significant time in the Harry Elkins Widener Memorial Library, commonly referred to as the [Widener Library](https://library.harvard.edu/libraries/widener/about).

![Widener Library reading room with long wooden study tables, brass banker's lamps, bookshelves, and a coffered teal-and-cream vaulted ceiling](images/widener-library-reading-room.jpg)

*I found this photo on Google. It is not mine and is [not covered by this repo's license](#license).*

Every now and then a textbook would catch my eye, and I would attempt to read it at a later date. Unfortunately, there were times when I was missing knowledge the textbook expected me to have before I could adequately learn the material.

This led me to **Vibe Learning**.

## How It Works

1. **Open your camera.** A document camera is best, but your phone works too. See [Setup](#setup).
2. **Scan the book.** Take a photo of the cover so the AI knows what you're studying.
3. **Read the chapter.** If something doesn't make sense, take a photo of the page and ask about it.
4. **Try the questions in the book.** Work them out by hand, with pen and paper.
5. **Take a photo of your work.** Include the question, so the AI can see what was asked.
6. **Let the AI grade it.** It tells you what you did wrong and explains what you missed.
7. **Try it again.** Redo the question, take another photo, and repeat until you get it right. Then move on to the next chapter.

Most books I have come across have already made their way into the model's training data. In some cases, print copies were [bought, cut apart, scanned, and thrown away](https://arstechnica.com/ai/2025/06/anthropic-destroyed-millions-of-print-books-to-build-its-ai-models/) to get them there.

> **Tip:** Recognizing a cover doesn't mean the AI knows every page. Scan the page you're working on too, and check anything that looks off against the book.

## Setup

**I recommend a document camera.** You don't need one, but it helps a lot: your hands stay free, and every photo is lined up and easy to read. If you don't have one yet, start with your phone.

### With a document camera (recommended)

1. Plug the camera into your computer and open your camera app. On Windows, that's **Camera**. If you see your webcam instead, select **Change camera** at the top right.
2. Take a photo of the cover, the page or your work. Save it as a JPEG or PNG.
3. Add the photo to your AI, as shown below.
4. Paste in the matching [starter prompt](#starter-prompts) and send it.

| AI | How to add the photo on a computer |
| --- | --- |
| [Claude](https://claude.ai) | Select **+**, then **Add files or photos**, or drag the photo into the chat |
| [ChatGPT](https://chatgpt.com) | Select **+**, then **Add photos & files**, or drag the photo into the chat |
| [Grok](https://grok.com) | Select **+**, or drag the photo into the chat |
| [Gemini](https://gemini.google.com) | Select **Add files**, then **Upload Files** |

### With your phone

| AI | How to add a photo in the app |
| --- | --- |
| Claude | Tap **+**, then **Camera** |
| ChatGPT | Tap **+**, then choose the camera or photo option |
| Grok | Tap **+**, then choose your photo |
| Gemini | Tap **Add files**, then **Camera** |

If you don't see a camera option, take the photo with your phone's camera first, then add it. Paste in the matching starter prompt and send it.

These steps are from December 2026. Apps change often, so a button may have moved.

### Getting good results

- Fill the frame with one page, in even light, with no glare.
- Write clearly and number your steps, so the AI can point to the exact line.
- If it misreads your writing, tell it what you wrote before you trust the correction.
- Start a new chat for each chapter. Tell the AI the book and what you've covered so far.
- Free plans limit how much you can upload. ChatGPT's free plan allows [3 file uploads a day](https://help.openai.com/en/articles/8555545-file-uploads-faq), so fit more than one question in each photo.

## Recommended Hardware

I recommend either of these USB document cameras:

| Camera | Sensor | Max resolution | Connection |
| --- | --- | --- | --- |
| [IPEVO V4K Ultra High Definition](https://www.amazon.com/IPEVO-Definition-Document-Camera-5-880-4-01-00/dp/B079DLTG9F) | 8 MP | 3264 x 2448 | USB |
| AVer AVerVision M5 | 8 MP | 3264 x 2448 | USB |

The AVerVision M5 may be harder to find new.

## Starter Prompts

Copy and paste these into your AI as you go.

### 1. Scan the cover

```text
I am studying from the book shown in this photo. Identify the title, edition, and intended audience. Tell me honestly how well you know this book, and ask me to scan the table of contents if you are unsure. Then list what I should already know before starting, and give me 3 quick questions to check my baseline.
```

### 2. Read the chapter

```text
Look at the page in this photo. Explain the main idea in plain language, point out any notation or background the author expects me to already know, and tell me what to watch for as I read. Do not answer the book's questions for me.
```

### 3. Grade my work

```text
Grade the handwritten work in this photo against the question, step by step. Do not just give me the final answer. Point to the exact line where I went wrong, explain the concept I am missing, and ask me to redo that step on paper.
```

### 4. Teach me what I missed

```text
Based on the mistake you just caught, give me a 2-minute lesson on that specific gap, then two short exercises of increasing difficulty.
```

## License

© 2026 Connor. Licensed under [CC BY 4.0](LICENSE). You can share and adapt this as long as you give credit.

**The library photo is not included in this license.** I found `images/widener-library-reading-room.jpg` on Google, and its rights belong to its owner. If it's yours and you want it removed or credited, please [open an issue](https://github.com/connor-sec/Vibe-Learning/issues) and I'll take care of it.
