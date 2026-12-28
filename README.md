# Vibe-Learning

**Turn any physical book into an interactive study session.**

Point a document camera at your book, link it to your favorite AI (ChatGPT, Claude, Grok, Gemini, etc.), grab a pen and paper, and fill in the knowledge you're missing as you go.

## The Story

While I was a student at Harvard, I spent significant time in the Harry Elkins Widener Memorial Library, commonly referred to as the [Widener Library](https://library.harvard.edu/libraries/widener/about).

![Widener Library reading room with long wooden study tables, brass banker's lamps, bookshelves, and a coffered teal-and-cream vaulted ceiling](images/widener-library-reading-room.jpg)

Every now and then a book would catch my eye, and I would attempt to read it at a later date. Unfortunately, there were times when I was missing knowledge the book expected me to have before I could adequately learn the material.

This led me to **Vibe Learning**.

## How It Works

1. **Connect a document camera.** Attach it to your computer and link it to your favorite AI.
2. **Scan the cover.** Show the AI the cover of the book or textbook you want to learn from. Most books I have come across have already made their way into the model's training data. In some cases, print copies were [bought, cut apart, scanned, and thrown away](https://arstechnica.com/ai/2025/06/anthropic-destroyed-millions-of-print-books-to-build-its-ai-models/) to get them there.
3. **Grab paper and a pen or pencil.** Work through the material by hand, under the camera.
4. **Have the AI correct your work.** Ask it to show you what you did wrong and teach you how to fix it.
5. **Repeat.** Eventually, you will have learned a new skill.

> **Tip:** Recognizing a cover doesn't mean the AI knows every page. Scan the page you're working on too, and check anything that looks off against the book.

## Recommended Hardware

You need a computer, paper, a pen or pencil, and a USB document camera. I recommend either of these:

| Camera | Sensor | Max resolution | Connection |
| --- | --- | --- | --- |
| [IPEVO V4K Ultra High Definition](https://www.amazon.com/IPEVO-Definition-Document-Camera-5-880-4-01-00/dp/B079DLTG9F) | 8 MP | 3264 x 2448 | USB |
| AVer AVerVision M5 | 8 MP | 3264 x 2448 | USB |

The AVerVision M5 may be harder to find new.

## Starter Prompts

Copy and paste these into your AI as you go.

### 1. Scan the cover

```text
I am studying from the book shown in the camera feed. Identify the title, edition, and intended audience. Tell me honestly how well you know this book, and ask me to scan the table of contents if you are unsure. Then list what I should already know before starting, and give me 3 quick questions to check my baseline.
```

### 2. Start a page or chapter

```text
Look at this open page. Explain the main idea in plain language, point out any notation or background the author expects me to already know, and give me one small practice problem to do on paper before we move on.
```

### 3. Check my work

```text
Check my handwritten work under the camera step by step. Do not just give me the final answer. Point to the exact line where I went wrong, explain the concept I am missing, and ask me to redo that step on paper.
```

### 4. Teach me what I missed

```text
Based on the mistake you just caught, give me a 2-minute lesson on that specific gap, then two short exercises of increasing difficulty.
```

## License

© 2026 Connor. Licensed under [CC BY 4.0](LICENSE). You can share and adapt this as long as you give credit.
