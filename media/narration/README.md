# Narration

Each lesson has a written narration script inside `index.html` (the `NARRATION`
object). By default the app reads it aloud using the device's own voice —
nothing to install, works offline, no files needed.

## Getting a natural voice on your phone

The app uses your phone's own speech engine. **The voice that ships turned on by
default is the low-quality "compact" one** — that's why it sounds robotic.

On iPhone, download a better one once and every lesson improves:

> Settings → Accessibility → Spoken Content → Voices → English →
> pick a voice (Karen is the Australian one) → download **Premium**, or Enhanced
> if Premium isn't offered.

Then open a lesson, tap **Voice**, and pick it from the list. Starred (★) entries
are the higher-quality ones. "Use best" resets to the app's automatic choice.

Premium voices are neural and sound close to a real person. Siri's own voice is
not available to web apps on iOS — Premium is as good as it gets in a browser.

On a desktop browser, Chrome's "Google …" voices are already decent and are
picked automatically.

## Replacing a lesson with your own recording

Record yourself reading the script and drop the file in here as:

| File | Lesson |
|---|---|
| `l1.mp3` | The job, start to finish |
| `l2.mp3` | Know your trolleys |
| `l3.mp3` | Read the box and the ticket |
| `l4.mp3` | The tractor ticket |
| `l5.mp3` | The box that doesn't fit |
| `l6.mp3` | Out the back |

The app checks for the mp3 first and only falls back to the device voice if the
file isn't there. So you can record them one at a time — each file you add
takes over that lesson, the rest keep using the synthetic voice.

The player shows "Recorded narration" when it's using your file, and
"Read aloud on this device" when it's using the synthetic voice.

**A real voice is much better than the synthetic one**, especially someone the
trainee will actually work with. The scripts are written to be spoken, so they
should read naturally straight off the page — roughly 45 to 70 seconds each.
