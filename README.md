<p align="center">
  <img src="Project%20Media/UntangleLogo.png" alt="Untangle logo: an open moving box with clouds" width="160">
</p>

# Untangle

A soft mixed-reality space on Meta Quest to unpack your day: open memory boxes in your real room,
answer gentle AI questions out loud, and see your mood as color. Built in 45 hours at HACK:XR+AI 2025.

**Winner, Best Ethics** · Team of 4 · Unity 6, C#, Meta Quest, mixed reality, OpenAI API

**[▶ Watch the demo video](https://www.youtube.com/watch?v=bxmsMSI58z4)** ·
**[Devpost](https://devpost.com/software/untangle-a-soft-space-to-unpack-your-day)**

![Experience overview](Project%20Media/Experience%20overview.png)

## How it works

An emotional check-in usually means a flat journal entry. Untangle turns it into a small, embodied
ritual: the events and feelings of your day become objects you can pick up and open in the space
around you.

- **Logging.** During the day you log events and feelings in a companion phone app.
- **Memory boxes.** In the headset, each entry becomes a box on the floor of your real room. Grab one
  and it pops open to show a moment from your day.
- **Talking it through.** An AI asks reflective questions, and you answer out loud with voice
  recordings you can play back later.
- **Mood.** Emotions show up as colors, and the interface switches between a day and a night theme.

The pitch deck, business case and ethical brief are in [`Project PDFs/`](Project%20PDFs).

## My part

I set up the mixed-reality scene on Meta Quest and built the memory boxes, the journal entries inside
them and the voice recorder, and worked on the concept and pitch:

- [`MemoryBox.cs`](Assets/Scripts/MemoryBox.cs) and [`BoxSpawner.cs`](Assets/Scripts/BoxSpawner.cs): the boxes in your room
- [`JournalEntry.cs`](Assets/Scripts/JournalEntry.cs): the entry inside each box
- [`Recording/PlaybackRecorder.cs`](Assets/Scripts/Recording/PlaybackRecorder.cs): recording and playing back your answers

## Running it

1. Open the project in Unity Hub (Unity 6000.2) and build for Meta Quest.
2. To use the AI questions, put your OpenAI API key in the `Start()` method of the `QuestionGenerator`
   class in [`Assets/Scripts/AI/`](Assets/Scripts/AI).

## Team

Lili Emery, Jennifer Wagner, Simon Winter and Anna Bindl.
