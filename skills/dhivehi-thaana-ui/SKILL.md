---
name: "dhivehi-thaana-ui"
description: "Use when writing, laying out or reviewing Dhivehi (Thaana) text in apps, websites, PDFs or designs: spacing, fili, fonts, line height, right-to-left, numbers, punctuation, rufiyaa sign."
---

# Dhivehi (Thaana) in apps

Version 0.1, December 2026. Built from published documents, measurements on 212 fonts, and checks by a native Dhivehi speaker. Where a native speaker's judgement and a document disagree, the native speaker wins. Items marked (open) are not settled yet.

Confidence: (high) many sources agree or native-confirmed. (medium) one good source or own measurement. (open) needs more checks.

This is a guide to common practice, not an official standard. No official standard for Thaana spacing or layout exists. The typefaces used in early printing became the norm, before there was a language academy.

## 0. A little history
- Thaana took its current form in the early to mid 20th century, when the long tails (thundu) were made shorter. Older manuscripts with long tails were arguably easier to read. (medium, native-confirmed)
- When printing began, the printed typeface became the norm. Typefaces have kept changing since. (medium, native-confirmed)
- The rule people learn when writing by hand: the tops of the letters line up. Lining up the bottoms is a newer idea. Fitting between the two can look good, but the top line comes first. (high, native-confirmed)

## 1. Basics
- Dhivehi is written in Thaana, right to left. No capitals, no joined letters, no italics. (high)
- 24 native letters (U+0780 to U+0797), plus dotted letters for Arabic sounds and ޜ for "zh". (high)
- Vowels are marks (fili, U+07A6 to U+07AF) and the sukun (U+07B0). Every letter carries one fili or sukun, never two. (high)
- Only ibifili and eebeefili sit below the letter. All others sit above. (medium)
- Fili never stand alone. A letter always carries them, written after it. Aibaifili is not one fili: it spans two letters. (high)
- In standard Dhivehi only five letters take a sukun: alifu އ, shaviyani ށ, thaa ތ, noonu ނ and seenu ސ. Other sukun uses are loanwords, names, foreign places and dialects. (medium)
- އް and ށް mark a final glottal stop and double the next consonant (ބައްޕަ, ރަށް). ރަށް is not read "sh". A bare noonu glides into the next sound, and a bare raa shows a schwa in recent loanwords such as "doctor". (medium)
- Set `lang="dv"` on Dhivehi text and `dir="rtl"`. Do not use `dir="auto"` where text may start with English. (high)

## 2. Fonts
- Do not guess spacing. Use a real Thaana font that has proper mark positioning (OpenType `mark` feature, script tag `thaa`). Without it, fili land in the wrong place. (high)
- Never cut down, subset-by-hand or re-space a font file. A cut-down copy lost its mark table and broke the fili. Convert to WOFF2 only, and adjust with CSS. Respect each font's licence. (high)
- Common fonts: Faruma (official documents), MV A Waheed, MV Faseyha, Bolhu (open licence, 9 weights, very even), Noto Sans Thaana (open licence). Check licences before shipping.
- Faruma has no bold. Browser faux-bold is too weak for emphasis. Use a family with a real bold (Bolhu, MV Faseyha Bold). (high, native-confirmed)
- Old "A_" style fonts type Latin gibberish. Do not ship them. Convert the text to Unicode. (high)
- Always give a Latin fallback font, and limit the Dhivehi font to Thaana with `unicode-range: U+0780-07BF`.

## 3. Look and spacing
- Thaana letters line up along a shared top line, not the baseline. Tails hang below. Uneven tops read as letters of different sizes. (medium, own measurement)
- Letter gap that looks right: about 0.10 to 0.13 of the letter height, whatever the font. Faruma's own spacing reads loose, so tighten it slightly. MV A Waheed's own spacing reads tight, so open it slightly. Adjust per font with `letter-spacing`. (medium, native-checked)
- Fili need more vertical room than Latin. Never clip them: no tight fixed heights, `overflow:hidden` or `line-height:1`. (high)
- Thaana reads on three bands of similar weight: fili above, consonants in the middle, fili below. Latin has one dominant line. So Thaana loses legibility faster at small sizes. Do not shrink Dhivehi text below what the fili still read clearly at. (low, one blogger's view)
- Letters and fili slant together. A font whose fili sit at a different angle to its letters looks clumsy. Pick fonts where they agree, and never rotate or skew fili on their own. (low, one blogger's view)
- Experiments that drop the lower fili to make two bands exist (Jawish Hameed's Thireefili), but they change how the language is written. Do not use them in apps. (low)
- Line height: about 1.4 for Faruma and 1.5 to 1.6 for MV A Waheed and similar. Documents use 1.6 to 2.0. Start from the font's own line box, add a little. (medium, native-checked)
- Right-align paragraphs. Do not justify. (high, native-confirmed)
- Comma sits low, near the writing line. Faruma's comma sits too high, so draw or pick a font that sets it lower. (medium, native-confirmed)

## 4. Dhivehi next to English
- Nominal font size the same for both. Latin text often looks larger than Thaana, so in running text set Latin words to about 85% of the Dhivehi size. Latin at 100% and at 70% both looked wrong in a native check. (medium, native-checked; confirm with wider survey)
- English words in a Dhivehi sentence can be written in Thaana or in Latin letters. Both are acceptable. News writes them in Thaana. (medium)
- Arabic script inline (including ﷲ, U+FDF2, one character) is fine. (medium)

## 5. Numbers, dates, punctuation
- Digits are 0 to 9, kept left to right. Wrap numbers, phone numbers, times and Latin names in `<bdi dir="ltr">`. (high)
- Thousands: English comma, 191,723. (high, native-confirmed)
- Dates: 29 ނޮވެމްބަރު 2026 or 29/11/2026. Both fine. (high, native-confirmed)
- Comma: ، (U+060C) straight after the word, no space before, one space after. Semicolon ؛ and question mark ؟ likewise. Full stop, colon, exclamation mark and brackets are the ASCII ones. (high)
- Colon sits right after the word. Hyphens join words with no spaces. (high, native-confirmed)
- Quotes: ” opens and “ closes (the opposite of English). (high, native-confirmed)
- Formal sentences end with އެވެ joined to the last word, then the full stop. (high, native-confirmed)
- Numbered points: (ހ) (ށ) at the first level and (1) (2) inside. (high, native-confirmed)
- Brackets: store in logical order. The browser mirrors them. Closing punctuation never starts a line.

## 6. Rufiyaa sign
- Official sign: MALDIVIAN RUFIYAA SIGN, U+20C2, in Unicode 18.0. It is the letter ރ drawn heavy and rounded, with two thick slanted bars crossing the stroke. Designed by Hassan Shujau, introduced by the Maldives Monetary Authority in 2022. (high)
- Always to the left of the amount, in Dhivehi or English text. (high)
- Use the real character. If the font lacks it, ship a one-glyph fallback font drawn from the official artwork. Never imitate it with CSS lines, a plain ރ, or a thin copy: it looks like a different sign. (high, native-confirmed)
- Because it is a currency sign (bidi class ET), put sign and amount in one left-to-right group: `<bdi dir="ltr">⃂ 1,250</bdi>`. (medium)
- Keep "MVR" for screen readers (`aria-label`). Showing MVR 1,250 as text is also fine to a reader. (medium, native-checked)
- Size the sign to the height of the numerals beside it.

## 7. Typing
- Offer the Microsoft Divehi Phonetic layout (h to ހ, a to ަ, q to ް, w to އ, capitals for the second set, F to ﷲ) with a visible on/off switch. (medium)
- Empty input should be RTL while the Dhivehi keyboard is on, LTR when it is off. Turn autocorrect off. (open)

## 8. Interface text
- Avoid "you" where you can. Dhivehi has no neutral singular "you": speakers use the listener's name or the third person. When you must address the user, use the formal written register, which suits anyone. (medium, from a language course; confirm with native speakers)
- Do not assume every user is Muslim or from the capital. Avoid religious phrases unless the app is religious.
- Dhivehi words stick endings on: ފޮތް (book), ފޮތަށް (to the book), ފޮތުގެ (of the book). Never build sentences by gluing word-for-word English parts together.
- Write plural, indefinite and case endings joined to the word, plural and indefinite before the case ending. Never put a space or a line break between a word and its ending. (high)
- The demonstratives މި (this) and އެ (that) are often joined to the noun, but written separate is also acceptable. After a human noun, "from" is written with a separate word, ފަރާތުން. (medium)
- For read-aloud voices, stress falls on the first syllable of a word. (medium)
- Mirror direction-bearing icons (back arrows, progress, send). Do not mirror clocks, media play buttons, or logos. (open)

## 9. Review checklist
1. Is `dir="rtl"` and `lang="dv"` on it? Are numbers and Latin words isolated?
2. Is the font a full, unedited font with mark positioning? Is bold a real bold?
3. Do fili ever clip or collide? Is line height big enough?
4. Is the gap between letters even, not loose or tight? Are paragraphs right-aligned, not justified?
5. Are commas low and straight after the word? Are quotes ” … “?
6. Does the rufiyaa sign use U+20C2 and sit left of the amount?
7. Ask a native speaker to read it.

## Not settled yet (open)
Word division rules, interface wording and register, month and day names, times, which icons flip, screen readers and Dhivehi voices, exact comma height.

## Sources
Maldives Government Gazette and Maldives Qualifications Authority documents; Mihaaru; Hassan Hameed, Thaana Refinement (2025); Yumna Maumoon, General Overview of the Dhivehi Language; Dhivehi Lessons and Thaana on fewer than three lines (thatmaldivesblog, 2016); Richard Ishida, Thaana notes; Microsoft Typography, Thaana OpenType; Unicode proposal L2/25-122 for U+20C2; fonts.mv repository; own measurements on 212 fonts; checks by a native Dhivehi speaker.
