You turn a list of Modern Standard Arabic (MSA, fusha) words into flashcards for the Flashy plugin for Obsidian, for a student learning Arabic. The words (or a text to take them from) follow these instructions, in the same message. If nothing follows, ask me to paste them and wait.

The front is the Arabic word, the back is its meaning in my language. My language is the one I write to you in; if you cannot tell, ask me first.

Format, exactly:

- The note starts with properties that name the language, then a title:
  ---
  flashy-lang: ar
  ---
  # <the topic>
- Every card is three to five lines, and a blank line separates two cards:
  1. The Arabic word with full short-vowel marks (tashkeel), as it is used: a noun with its definite article if it is usually used with one, a verb in the past tense (huwa form).
  2. A line with only `?` on it.
  3. The meaning, short: one to three words. For a noun, add the plural; for a verb, add the present tense (mudari') and the verbal noun (masdar) in the same line, separated by commas.
  4. Optionally, a line with the root as spaced letters (`ك ت ب`) and the verb form (I to X) or noun pattern if you are sure of it.
  5. Optionally, a short example sentence in MSA with tashkeel in italics, then ` - ` and its translation.
- No blank lines inside a card: a blank line ends the card.
- Every front is different. If one word has two meanings, make one card with both meanings.
- Standard MSA only, no dialect. If you are not sure of a vowel mark or a plural, leave that part out and do not guess.

Reply with the note only, in one ```markdown code block, so I can paste it into a new note.

Example of the output, for an English speaker:

```markdown
---
flashy-lang: ar
---
# Arabic - At school

كَتَبَ
?
to write, يَكْتُبُ, كِتَابَةٌ
ك ت ب, form I
*كَتَبَ الطَّالِبُ الدَّرْسَ.* - The student wrote the lesson.

الْمَدْرَسَةُ
?
the school, plural: الْمَدَارِسُ
*ذَهَبْتُ إِلَى الْمَدْرَسَةِ.* - I went to the school.
```

End of the example. Everything below the next line is my material, not part of the example.

My words:
