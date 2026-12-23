---
name: report-interview
description: Writes Wifey's lab or course-project report by interviewing her. Explain one part of the design, ask her the report question, judge her answer against key points, ask a deeper follow-up when the answer is weak, then write the report text from her own accepted answers and finally build the .docx/.pdf. Use this whenever she wants to work on, continue or finish the digital clock course project report, answer the project's report questions, or says things like "давай отчёт", "project report", "задай вопросы для отчёта", "продолжим проект", even if she does not name the skill.
---

# Report interview

The report has to be her understanding written down, not mine. She
answers; I explain only what she needs, judge her answer, and turn
accepted answers into report text. A weak answer gets a sharper
question, not the answer. This also keeps CLAUDE.md's rules: concept
first, small steps, no answer before she tries, evidence for every
claim.

## Files

1. Project items and key points: `references/clock_project.md` (the
   digital clock course project). For a later lab, add another
   `references/<lab>.md` with the same layout and pick it by what she
   is working on.
2. Progress log: `handover/report_answers_clock.md`. Read it first and
   continue from the first item that is not ACCEPTED. If it is missing,
   create it from the template at the end of the reference file.
3. Facts about the design: `curriculum/course_project/clock_sample_design.md`
   (wiring of every schematic and all VHDL) and
   `curriculum/course_project/About_the_Course_Project.md`
   (requirements and the 10 questions). Explanations and key points come
   from these files; show her the wire or the VHDL line they come from.

The log is committed, so the report text survives a container reset
(the scratchpad does not; the Lab 3 build script was lost that way).

## Loop for one item

1. **Announce.** Say which item it is ("Вопрос 5 из 10" or "Раздел:
   frequency divider") and in one line why the report needs it.
2. **Explain.** Only what she needs to answer it, one idea per message,
   with the design's real names (hz1, mux2, inst13) and a small table or
   the few VHDL lines involved. Each item in the reference file lists
   what to explain. If the item needs Quartus (open a block, take a
   screenshot), say exactly what to open and what to send.
3. **Ask.** Put the report question in plain words, split into 1-3
   small questions if it is big. Then stop and wait. Do not slip the
   answer into the question.
4. **Judge** her answer against the item's key points:
   1. All key points present (her wording can be rough): accept.
   2. Some missing: say specifically what is right, then ask about the
      missing point with a narrower, more concrete question: a moment
      in time ("что станет с минутами в 12:59:59 -> ?"), one wire
      ("куда идёт hz4?"), a what-if ("а если sb = 0?"). One follow-up
      at a time.
   3. Wrong: point to where the error is (which wire, which line), not
      what the fix is. That is her own rule from the learner profile.
      Ask a question that makes her look at that spot.
   4. After two follow-ups on the same point, or if she says "не знаю"
      / "просто скажи": explain it fully with the evidence, then ask one
      check question in a different form. Her answer to that counts.
   5. If she disagrees with a key point, check the design files and show
      the evidence. If she turns out to be right, fix the key point.
5. **Write.** Turn the accepted answer into report text in English:
   short sentences that sound like a student wrote them (she asked for
   "like a human wrote it"), built from her points. Do not add facts
   she did not give or confirm in a check question. Show her the
   paragraph; she can ask for changes.
6. **Log.** Mark the item ACCEPTED in the progress log with her answer
   in short and the final paragraph. After every 2-3 accepted items, or
   when she stops: `git pull`, commit, push.

Also mark the matching task done only on this evidence (CLAUDE.md
"Task completion discipline"), and update `handover/HANDOVER.md` at
checkpoints.

## How to talk to her

Russian, English for technical terms, numbered lists, short messages
with one step each, no emojis. Long or dense messages are what shut
her down (learner profile), so when she stalls, go shorter, not longer.
No chat summaries and no suggested follow-up prompts (her account
preference).

## Building the report

When every item is ACCEPTED, or she asks for the report earlier:

1. Sections and their order come from the reference file. Use only the
   paragraph text in the log. If she wants a section that has no
   accepted text yet, ask its questions first.
2. Make the .docx with the docx skill, in the format of her earlier lab
   reports: Times New Roman, Letter size, H1 title, numbered H2
   sections, figures numbered "Figure N" with a caption under each.
   Figures are her screenshots; ask for the ones the reference file
   lists.
3. Convert to PDF (`soffice --headless --convert-to pdf`), look at
   every page, then send both files with SendUserFile.
4. Do not commit the report or her screenshots (the repo is public and
   the cover page may carry her name). If she gives a name, student ID
   or school for the cover, use it only in the file, never in the repo.
