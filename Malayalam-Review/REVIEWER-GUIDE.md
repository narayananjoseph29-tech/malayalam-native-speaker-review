# Malayalam course &mdash; native-speaker review brief

## Who should do this

A fluent Malayalam speaker from Kerala. Ideally one who also reads Hindi &mdash; one of the
eight checks compares the Malayalam against its Hindi meaning, and a reviewer without Hindi
should simply skip that one and tell us so. Everything else needs only Malayalam.

## What is being reviewed

Days 7&ndash;30 of a 30-day spoken-Malayalam course for Hindi speakers. **1978 items**, of which
**1354 carry a recording**. Days 1&ndash;6 are out of scope &mdash; they were written earlier.

Every sentence here will be memorised and said aloud to people in Kerala. The course was
written by an AI model. It reads plausibly. That is exactly the problem: plausible and wrong
is harder to catch than obviously wrong.

## How long it takes

| scope | items | rough time |
|---|---|---|
| Priority 1 only (rule boxes + right/wrong pairs) | ~120 | 2&ndash;3 hours |
| Priority 1&ndash;2 (adds every sentence and expression) | ~700 | 6&ndash;8 hours |
| Everything | 1978 | 12&ndash;16 hours |

Partial review is genuinely useful. Priority 1 alone removes the worst risk.

## How to open it

Open `index.html` in Chrome. Nothing needs the internet and nothing is installed. The
recordings are inside the pages themselves.

## How to send it back

Each day has a **Save my notes for this day** button, which saves
`review-day-NN.json` to Downloads. Send those files back. If that is awkward, press
**Show as text** instead and paste the text into WhatsApp or email &mdash; it carries the
same information.

If you would rather work in a spreadsheet, `review-items.csv` has every item in one sheet
with empty columns for the verdict and the correction.

## The eight things to check

| # | check | what it means |
|---|---|---|
| natural | **Not natural spoken Malayalam** / സ്വാഭാവികമല്ല | Correct on paper but nobody speaks like that &mdash; bookish, literary, or translated from Hindi. |
| grammar | **Grammar is wrong** / വ്യാകരണപ്പിശക് | Wrong case, tense, verb ending or agreement. |
| word | **Wrong word choice** / വാക്ക് ചേരുന്നില്ല | A real word, but the wrong one here; or Sanskrit/English where Malayalam is normal. |
| register | **Politeness / register is off** / ബഹുമാനം ശരിയല്ല | Too familiar for a stranger, too formal for a friend, wrong for an elder or a shopkeeper. |
| kerala | **Not how it is said in Kerala** / കേരളത്തിൽ ഇങ്ങനെ പറയില്ല | Not how it is said in Kerala, or regional to one district. |
| hindi | **Hindi meaning does not match** / ഹിന്ദി അർത്ഥം ചേരുന്നില്ല | The Malayalam is fine but the Hindi gloss means something else, so it gets used wrongly. |
| audio | **Audio does not match the text** / ശബ്ദം എഴുത്തുമായി ചേരുന്നില്ല | The machine voice mispronounces it or reads a different word. |
| risky | **A learner would misuse this** / പഠിതാവ് തെറ്റായി ഉപയോഗിക്കും | Not wrong, but a beginner who memorises it will deploy it in the wrong situation. |

The last one, **a learner would misuse this**, is the one automated checking can never do
and the one most worth your attention. Flag it even when nothing is incorrect.

## Please also tell us

- If a whole day's topic is built on a wrong assumption about how Malayalam works.
- If something is fine in Malayalam but would be odd coming from a visible outsider.
- If a politeness form is right for one listener and wrong for another &mdash; the course
  teaches one form and does not warn the student.

## What happens to your corrections

They go back into the source files the course is generated from, and the whole course,
audio included, is rebuilt. Nothing is patched by hand, so nothing you fix will quietly
reappear later.
