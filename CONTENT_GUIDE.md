# High Yield Daily content guide (used by the auto refill task)

Page: @highyielddaily. Owner: Dr. Levy (PGY-1 EM resident). Audience: med students and residents. ED relevant, board style, high yield.
Cadence per day: 6 reels, 1 carousel (12:03), 1 practice question carousel (7 PM), 1 flashcard carousel (3:30 PM).

## Refill thresholds (unposted entries)
- topics.json (reels) at 5 or fewer: add 30
- questions/queue.json at 3 or fewer: add 10 (questions/source.json, then python3 build_question.py <id>)
- flashcards/queue.json at 5 or fewer: add 12
- carousels/queue.json at 8 or fewer: add 6
Never edit or reorder posted entries. Never post anything. Only add content.

## Mix to rotate through (variety is a hard requirement)
Reels: single pearls, triads and pentads, common mnemonics, named signs and eponyms, scores and criteria (short version, point to carousel), drug of choice and antidotes, ECG pearls, procedure tips, approach lines ("how to work up X"), differentials ("must not miss" lists), classic board associations. Some reels use the "points" format (3 to 4 labeled lines) for denser teaching.
Carousels: common and niche. Workups (chest pain, abdominal pain, syncope, headache, dyspnea), differentials, procedures (chest tube, LP, intubation steps, central line, arthrocentesis), FTW (For the Wards, For the Win, label "FTW²") bedside pearls, drug mechanism carousels, ECG pearls with schematic waveforms, scores with cutoffs, mnemonics, schematic body diagrams (bodydraw.py) for visual signs.
Flashcards: question, answer, brief why. Rotate specialties so no more than 2 in a row repeat. Codes like ID-04 (next number per specialty).
Questions: board style vignette, 5 options, why each is wrong.

## Visuals
No photographs from the web (copyright). Use drawn schematics only: ecgdraw.py (ECG waveforms), bodydraw.py (torso diagrams, add functions as needed), simple SVG. Label them "Schematic drawing, not a real photograph".

## Accuracy rules (non negotiable)
Every medical fact must be checked against an established source before it goes in: guidelines, First Aid style facts, StatPearls, Merck Manual, AAFP, MDCalc, specialty society pages, PubMed. Use web search for each batch. If a fact cannot be confirmed, leave it out. Do not duplicate existing ids or topics (compare against all queues, including posted). Prefer ED relevance: what must be ruled out, what to do first.

## Style rules
- Plain language, brief. No dashes in prose (use "to", commas, or arrows). Arrows allowed for sequences.
- Reel caption: 2 to 4 sentences of teaching, then the standing footer below.
- Standing caption ending, always: "\n\nEducational content only, not medical advice.\n\nWhat systems, topics, pearls & tidbits would help you? Comment below."
- Reel entry fields: id (unique slug), tag (system in caps), line (headline, under 110 chars), sub (one italic line, string or list of lines), optional points [["Label","text"],...], caption (with footer), palette 0 to 5 (cycle), posted false, media_id null, posted_at null. Test render a few: python3 build_reel.py <id> and view covers/<id>.jpg, text must be fully visible.
- Carousel source: entries in carousels/source.json (see existing for slide dict shapes: cover, flow, list, compare, final, ecg, svg). Build with python3 build_carousel.py <id>. It appends to carousels/queue.json. Max 10 slides. Flashcards: build the same way, then MOVE the queue entry from carousels/queue.json to flashcards/queue.json (ids start with fc-).
- Check rendered slides visually for overflow before pushing.

## Git
Clone the repo, set git user "High Yield Daily". Commit message "Refill: <what>". Run git pull --rebase origin main before push. If queue files conflict, keep every posted mark from both sides.
