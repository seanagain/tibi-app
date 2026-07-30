# Design brief — Chinese handwriting practice app (unnamed)

## The product in one line

A mobile app that teaches Chinese handwriting by having you write real sentences from the first week, instead of drilling isolated characters on flashcards forever.

## The core mechanic

The learner sees a natural Chinese sentence with its pinyin and English meaning. Most of the characters are printed for them. One or two are blank — those are the ones they're practising. They tap a blank, write the character with their finger, and it fills in.

As they learn more characters, more of each sentence goes blank, until eventually they're writing whole sentences unaided, then paragraphs, then a full letter.

The point of this design is that the learner is always writing *inside real language* rather than writing 好 forty times in a vacuum.

## Who it's for

Adult self-directed Mandarin learners, beginner through intermediate. Most of them already use something else for vocabulary and reading — handwriting is the part they skipped and feel vaguely guilty about. They're writing with a **finger on a phone**, usually in short sessions of five to ten minutes, on a couch or a commute, often daily.

## Constraints that should shape the design

**The hand covers the screen.** This is the single most important physical constraint. While writing, the user's hand blocks the lower portion of the display. Anything they need to *read while writing* — the pinyin, the stroke tip, the sentence for context — must sit above the writing surface. Never below it. This also means a left-handed mirror mode isn't a nice-to-have.

**The writing box wants to be big.** Finger writing is imprecise. Assume the box needs a large share of screen width, and design everything else around what's left.

**Offline-first.** No network in the core loop, so no loading spinners, no skeleton states while practising.

**Free, ad-supported, with a paid ad removal.** Ads are a first-class component here, not something bolted on at the end. They belong between sentences or at session boundaries — never adjacent to or overlapping the writing surface, and never interrupting a stroke. Please design the ad slot deliberately so it doesn't feel like a tumour later.

**Short repeated sessions.** Getting in and writing should take one tap from launch.

## Screens and flows to work through

1. **First run.** How do we learn what characters they already know without a forty-question placement test? Is there a graceful "I'm a total beginner" path and an "I can already read some" path?
2. **The core practice screen** — this is the hero. Sentence with blanks, pinyin, English gloss, tap-to-write.
3. **The writing pad** — the grid, the stroke tip, what correct feels like, what wrong feels like, and what happens after repeated failure.
4. **Session complete** — progress, streak, what got learned.
5. **Character library** — the growing set of characters they can write. This is their trophy cabinet.
6. **Long-form writing** — the later-stage screen where they write a whole letter. Different rhythm from the drill screen.
7. **Empty states and error states.**

## The progression is the story

Characters → cloze sentences → full sentences → paragraphs → letters. A learner should be able to *feel* the blanks multiplying over weeks. How do you visualise a known-character set that grows from 5 to 500 to 2,000, in a way that stays motivating at every scale? Solving this well is probably the difference between an app people keep and one they delete in March.

## Aesthetic direction — this is a starting point, argue with it

Ground the visual language in the material world of Chinese writing practice: the 田字格 practice grid, manuscript paper, ink, the red correction pen, seal stamps. There's a real vernacular here and almost nobody uses it.

What to avoid: the generic gamified language-app look — cartoon mascot, confetti bursts, bright rounded everything, aggressive streak anxiety. This should feel closer to a good notebook than to a slot machine. Calm, tactile, a bit serious, warm rather than cold.

That said, this is a starting position rather than a requirement. If you think a different direction serves the product better, make the case and show it.

Dark mode is required — people practise in bed.

## Explicitly not designing yet

A later phase will let advanced users handwrite letters to other users, pen-pal style. Don't design it now. Just don't paint us into a corner that makes it impossible to add.

## What I'd like back

- A palette as named hex values
- A type scale, including the CJK typeface choice — the characters get displayed very large, so this matters more than usual
- The core practice screen at high fidelity, light and dark
- The writing pad in its various states: empty, mid-stroke, correct, wrong, hint shown, complete
- A user flow diagram for a first session and for a returning session
- A component inventory
- Name and wordmark ideas are welcome — the app doesn't have one yet

## Questions I actually want your opinion on

- Should pinyin always be visible, or revealed on demand? Always-on is kinder but might become a crutch.
- What should happen when someone genuinely cannot write a character? Reveal it, animate the strokes, let them trace it, skip it?
- How much celebration is right? I lean minimal, but I might be wrong about what keeps people coming back.
