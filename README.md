# Real-Time Conversational Realistic Avatar

Talk live with **Danit**, a realistic 3D avatar, in the browser:
**https://shir-openu.github.io/real-time-conversational-realistic-avatar/**

- Press the blue button once and then just talk. The button goes away: only Danit is on the screen, and a small circle
  under her: blue when it is quiet, red when she hears you, green when she speaks. She stops when you start to speak.
- A press on her brings the buttons, another press hides them. "Show text" keeps two text boxes on the screen, your words
  and hers; there you can also type. "Save conversation" writes the whole talk into a text file on your computer. And
  "Press to talk" is for those who like a press before each question better.
- Your speech becomes text in your own browser.
- The question goes to a small server, which asks the Claude API for a short spoken answer.
- Danit says the answer in her own voice, generated in the browser, and her face moves with the words.
- You can turn her with the mouse.

Best on a desktop Chrome or Edge with WebGPU. The first visit downloads about 280 MB (her 3D model, her voice and the
speech recogniser); later visits use the browser's cache. On a strong computer (a graphics card that can count with
16 bits, 16 GB of memory) a second, more careful speech recogniser follows in the background after her first answer:
about 370 MB more, also only once. It understands visitors who speak English with an accent better.

What happens to what a visitor says: [privacy](https://shir-openu.github.io/real-time-conversational-realistic-avatar/privacy.html).

Danit - her figure, her program, her voice and the way she listens and answers - is the work of Shir Sivroni; all rights reserved,
see [RIGHTS.md](RIGHTS.md). This repository holds only the files that a browser needs. Parts of others keep their own licences:
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
