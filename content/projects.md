---
title: "Projects"
date: 2026-12-04
ShowReadingTime: false
ShowToc: false
---

I mostly build stuff that I like, just wishing it worked a little differently.
Training Max started when I was typing weight values into spreadsheets and
wondered why the computer wasn't handling it for me. Miles Left came from not
wanting to pay for someone else's mileage tracker and never remembering the
three-menus-deep path in Strava to assign and check shoe mileage. MuxChat exists
because I paste my workouts into five different AIs for analysis, and it felt
like I should be able to send them once without all the copying and pasting. My
Photo Puzzles is for my daughter, who loves puzzles; I wanted to make her
puzzles out of her favorite pictures (_A Great Day in Harlem_ and pictures of
the San Francisco Bay Bridge). MyPomo happened because I already had a perfectly
good Pomodoro app I paid for to track my reading, and it had several quirks I
wanted to fix. I mainly charge for the iOS apps because it's the norm there and
I have a yearly developer fee to recoup.

`mdp` is just a Markdown previewer with themes I like, features I actually use
(Mermaid diagrams and LaTeX), PDF and EPUB export without having to remember all
the Pandoc flags, and live preview like `grip`. It isn't particularly clever,
and a good Markdown library does the heavy lifting, but it pulls together a
specific set of features I hadn't found bundled in a usable form. Plus it's
written in Rust, since I needed something to build in Rust.

More projects may show up as I get ideas, and maybe I'll remember to update this
rationale, but it explains well enough why I build stuff.

## Mobile

Currently built for Apple platforms, with Android ports planned.

- **[Training Max](https://training-max.cawthorne.dev/)**: Percentage-based
  strength cycles, plate loading, and Apple Watch lifting and heart-rate-zone
  running, synced privately via iCloud.
- **[Miles Left](https://miles-left.cawthorne.dev/)**: Mileage tracker for
  running, walking, and hiking shoes with Apple Health auto-sync, rotation
  rules, shoe PRs, Home Screen widgets, and an Apple Watch companion.
- **[MuxChat](https://muxchat.cawthorne.dev/)**: Send one prompt to Claude, GPT,
  Gemini, DeepSeek, Grok, and local Ollama models at once, using your own API
  keys across Mac, iPad, iPhone, and Apple Watch.
- **[My Photo Puzzles](https://my-photo-puzzles.cawthorne.dev/)**: Turn your
  photos into jigsaw puzzles on iPad and iPhone with five cut styles, 16 to 200
  pieces, and no ads, timers, or accounts.
- **[MyPomo](https://mypomo.cawthorne.dev/)**: Pomodoro timer for Mac, iPhone,
  and Apple Watch with uncapped overrun, custom focus tags, Apple Calendar sync,
  and iCloud sync.

## Multiplatform

- **[mdp](https://github.com/llcawthorne/mdp)**: Markdown preview CLI written in
  Rust that renders GitHub-flavored Markdown to self-contained HTML, PDF, or
  EPUB, with a live-reloading watch server.

## Notes

- **[Book Notes](https://github.com/llcawthorne/book-notes/)**: Working notes
  from the programming, architecture, and philosophy books behind many of the
  reviews on this site.
