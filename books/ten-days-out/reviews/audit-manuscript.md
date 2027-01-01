# Audit — . (chapters 01–16, 38,954 words)

Source: `docs/ai-fiction-tells.md` Parts 2, 3, 5 and `docs/postmortem-boring.md` C. Counts are regex and approximate; judge flagged items by function. FLAG means over cap.

## 1. Repetition

### Motif list (bible caps, whole book)

| Motif | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | Total | Cap | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| "Dollar says" (Dane's bet; Ch 06, Ch 17 on the page) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 4 |  |
| "I don't bet" (Beth's answer; Ch 06 on the page) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |  |
| "Different ocean" (Ch 01) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "The right boots" (Ch 17) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |  |
| Fudge (the boot store) | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 4 | 1 | 0 | 11 | 10 | FLAG |
| "The government" as a person (Ch 01's exchange is one use with three hits) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 6 |  |
| "Keeping count" | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 3 |  |
| "Forty-one" | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 3 |  |
| "Ice cube with opinions" | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "I jumped" | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 |  |
| "Fell toward the boat" | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "Disappointing kit" | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 |  |
| "Good till next August" | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 |  |
| "Four seventy-nine" | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| Receipt | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "Load-bearing" | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "This is medical" | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |  |
| "Best medical" | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |  |
| The ham (tin, town office, Thanksgiving) | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 4 | 9 |  |
| "Ask me in five days" | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "Ask me again in ten days" (Ch 01) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "Who'd I tell" (Russ) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |  |
| "Ask for ID" (Tess) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |  |
| "Hold the light" (Ch 12, Ch 14) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |  |
| "Good shirt" (Ch 14) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 3 |  |
| "Marshal price" (Ch 17) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 3 |  |
| "Till then you bail" (Ch 17) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |  |
| "Here's how this goes" (Dane) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 3 |  |
| "Talk to me" (Beth's one ask, Ch 11) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 3 | 3 |  |
| "Ms. Calloway" (Dane, angry) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 7 | 8 |  |
| "Okay" (once in the book, Ch 01; never Dane's habit, never Beth's pivot) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |  |
| "I'm asking" (Ch 14, Ch 16) | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 3 | 3 |  |
| "Bethie" (Ned only) | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 1 | 1 | 1 | 2 | 2 | 0 | 0 | 12 | 10 | FLAG |
| "Your marshal" (Ned, Tess) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |  |
| Ned looks back | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 7 | 8 |  |
| Gloves off | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 4 | 5 |  |
| Bare-handed | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 6 |  |
| The boy she taught to row | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 5 |  |
| Split lip (the kid) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 4 |  |
| Good coat (the lawyer) | 0 | 0 | 2 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 8 | 8 |  |
| Gold tooth (Mercer) | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 4 |  |
| Reading glasses | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 3 |  |
| "Somebody told him" | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |  |
| "You left the wheel" (Ch 15 payoff) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |  |
| "You stopped talking" (Ch 15 payoff) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |  |
| "Ten days" (title phrase) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 3 | 6 |  |
| "Her eyes are the case" | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |  |
| "Good blanket" | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 |  |
| "Cancel it" (Ch 12–14) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 |  |
| "Emergency protection" | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |  |

### Frequent 3–5 word n-grams (4+ uses, whole book)

- 12× “the harbor road”
- 9× “the island's radio”
- 8× “i'm going to”
- 8× “let go of”
- 8× “had told him”
- 7× “do you want”
- 7× “the other side”
- 6× “she had never”
- 6× “the whole way”
- 6× “in both hands”
- 6× “dane looked at”
- 6× “looked at beth”
- 6× “the whole road”
- 6× “his other hand”
- 6× “after a while”
- 6× “the kid said”
- 6× “the coast guard's”
- 5× “had never once”
- 5× “she thought about”
- 5× “the line went”
- 5× “both hands and”
- 5× “his free hand”
- 5× “a long time”
- 5× “he had never”
- 5× “against his chest”
- 5× “took her hand”
- 5× “beth said i”
- 5× “the coast guard”
- 5× “said i know”
- 5× “road could see”
- 5× “a good coat”
- 5× “i can't see”
- 5× “he could see”
- 5× “the front door”
- 5× “i'd like to”
- 5× “said i can't”
- 5× “somebody on cutter”
- 5× “the wind took”
- 5× “she could have”
- 5× “the big boat”

### Body-reaction words per 1,000 (tells 4.3; cluster matters, not any one)

- jaw: 4 (0.1/1k)
- knuckles?: 2 (0.1/1k)
- throat: 8 (0.2/1k)
- reath: 23 (0.6/1k)
- pulse: 4 (0.1/1k)
- chest: 21 (0.5/1k)
- hands? (stopped|stilled|went still|flat): 10 (0.3/1k)
- shoulders?: 34 (0.9/1k)
- gaze: 0 (0.0/1k)
- tightened: 1 (0.0/1k)
- swallowed: 0 (0.0/1k)

## 2. Ear (read-aloud check)

| Ch | Words | Mean sent. | SD | ≤5-word share | Codes/1k | Numerals/1k | ALLCAPS/1k | Max opener run | Flags |
|---|---|---|---|---|---|---|---|---|---|
| 01 | 2,553 | 12.0 | 9.5 | 33% | 0.0 | 0.4 | 0.0 | 3 | mean short |
| 02 | 2,195 | 11.4 | 7.7 | 25% | 0.0 | 0.0 | 0.0 | 3 | mean short |
| 03 | 2,160 | 12.8 | 9.9 | 25% | 0.0 | 0.0 | 0.0 | 2 | mean short |
| 04 | 2,569 | 11.2 | 7.6 | 27% | 0.0 | 0.0 | 0.0 | 2 | mean short |
| 05 | 2,405 | 14.2 | 9.4 | 17% | 0.0 | 0.0 | 0.0 | 3 | short |
| 06 | 2,802 | 13.0 | 9.6 | 22% | 0.0 | 0.0 | 0.0 | 3 | mean short |
| 07 | 2,513 | 12.8 | 8.2 | 19% | 0.0 | 0.0 | 0.0 | 3 | mean short |
| 08 | 2,271 | 13.1 | 9.4 | 16% | 0.0 | 0.0 | 0.0 | 2 | short |
| 09 | 2,731 | 12.0 | 8.6 | 17% | 0.0 | 0.4 | 0.0 | 5 | mean short openers |
| 10 | 2,697 | 12.6 | 8.5 | 21% | 0.0 | 0.4 | 0.0 | 3 | mean short |
| 11 | 2,271 | 11.8 | 8.8 | 20% | 0.0 | 0.0 | 0.0 | 3 | mean short |
| 12 | 2,062 | 12.2 | 7.3 | 12% | 0.0 | 0.0 | 0.0 | 5 | mean openers |
| 13 | 1,941 | 12.4 | 9.2 | 24% | 0.0 | 0.0 | 0.0 | 4 | mean short openers |
| 14 | 2,712 | 11.0 | 8.3 | 27% | 0.0 | 0.4 | 0.0 | 4 | mean short openers |
| 15 | 2,818 | 13.2 | 10.2 | 21% | 0.0 | 0.0 | 0.0 | 3 | short |
| 16 | 2,254 | 13.2 | 9.6 | 21% | 0.0 | 0.0 | 0.0 | 2 | short |

Targets: mean 13–18 with real spread; ≤5-word sentences under 15%; codes under 2/1k; numerals under 12/1k; all-caps under 6/1k; no four sentences in a row with the same opener.

## 3. AI-fiction tells

### Hard bans (remove outright)

- none

### Mood words per 1,000 (count; flag a cluster, not a word)

- quiet: 23 (0.6/1k)
- humm?(ing|ed)?: 2 (0.1/1k)
- softly?: 0 (0.0/1k)
- still(ness)?: 95 (2.4/1k)
- ghost(ly)?: 0 (0.0/1k)
- echo(ed|es)?: 0 (0.0/1k)
- shadow: 2 (0.1/1k)
- whisper: 1 (0.0/1k)
- shimmer: 0 (0.0/1k)
- flicker: 0 (0.0/1k)
- glint: 0 (0.0/1k)
- spectral: 0 (0.0/1k)
- fragile: 0 (0.0/1k)

### Phrases (count, whole book; any 3+ is worth a look)

- 2× for the first time

### Constructions against Part 3 caps

| Construction | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | Total | /1k | Cap | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| as if / as though | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 1 | 2 | 0 | 1 | 0 | 0 | 0 | 1 | 10 | 0.3 | 1.0/1k |  |
| the way (a|the|people|someone) ... | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0.1 | 1/ch |  |
| the kind of ... that | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0 | 2/ch |  |
| with the (precision|care...) of someone who | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0 | 1/ch |  |
| not because ... but because | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0 | 1/ch |  |
| contrast construction (not X but Y / wasn't X. It was Y) | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0.1 | 0.0/1k | FLAG |
| sentence-initial And/But/And yet | 5 | 2 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 2 | 3 | 1 | 2 | 3 | 2 | 2 | 29 | 0.7 | 3.0/1k |  |
| em dashes | 2 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 6 | 0.2 | 2.0/1k |  |
| semicolons | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0 | 2.0/1k |  |
| perception filter (she noticed / could hear) | 0 | 0 | 1 | 3 | 1 | 1 | 1 | 0 | 1 | 0 | 2 | 2 | 0 | 1 | 2 | 1 | 16 | 0.4 | 1.0/1k |  |
| one-sentence paragraph | 16 | 28 | 36 | 35 | 21 | 38 | 42 | 39 | 52 | 36 | 37 | 27 | 20 | 45 | 36 | 33 | 541 | 13.9 | report |  |

### Scene cluster check (3+ tell groups in one scene → rewrite the scene, not the sentence)


## 4. Jargon (words a reader with no boat, court, police or trade experience won't know)

Caps: at most 2 distinct terms in the book's first 1,000 words; at most 6 distinct terms and 3 uses per 1,000 words in any chapter. A term the page explains in plain words the first time can be removed in the book's `jargon.txt` with a leading `-`. The plot-critical facts (what was found, who is in danger, what happens if they fail) must be in plain words whatever this count says.

- First 1,000 words: 1 distinct (wheelhouse 2) 

| Ch | Distinct | Uses | /1k | Top terms | |
|---|---|---|---|---|---|
| 01 | 2 | 3 | 1.2 | wheelhouse 2, grand jury 1 |  |
| 02 | 3 | 5 | 2.3 | skiff 3, wheelhouse 1, grand jury 1 |  |
| 03 | 1 | 2 | 0.9 | choke 2 |  |
| 04 | 0 | 0 | 0.0 |  |  |
| 05 | 0 | 0 | 0.0 |  |  |
| 06 | 2 | 2 | 0.7 | skiff 1, grand jury 1 |  |
| 07 | 1 | 7 | 2.8 | skiff 7 |  |
| 08 | 1 | 1 | 0.4 | skiff 1 |  |
| 09 | 2 | 2 | 0.7 | skiff 1, slip 1 |  |
| 10 | 1 | 3 | 1.1 | skiff 3 |  |
| 11 | 2 | 6 | 2.6 | hatch 5, skiff 1 |  |
| 12 | 1 | 3 | 1.5 | wheelhouse 3 |  |
| 13 | 1 | 1 | 0.5 | wheelhouse 1 |  |
| 14 | 3 | 4 | 1.5 | ledges? 2, wheelhouse 1, grand jury 1 |  |
| 15 | 0 | 0 | 0.0 |  |  |
| 16 | 0 | 0 | 0.0 |  |  |
