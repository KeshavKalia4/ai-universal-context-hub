# AI Context Platform: Eval Plan

Draft, Dec 24, 2026 · @Keshav Kalia · Goes with the [product requirements](PRD.md)

> **In one line:** Two eval suites check whether the AI saves the right memories and hands them over accurately. Saving one false memory is worse than missing a few real ones.

Anything marked **(open)** is a suggestion that isn't decided yet. All of them are listed under [Open decisions](#open-decisions).

## What gets tested

| Suite | Sub-test | Question it answers |
|---|---|---|
| 1. Understanding the user | Extraction | Did it save what matters and skip the rest? |
| | Categorizing | Is it a fact, a decision or a preference? |
| | Conflicts | Is the new memory a repeat, an update, a contradiction or unrelated? |
| 2. Building the context package | Clarifying | Did it ask only when something was unclear? |
| | Writing the package | Did it include what's needed, keep the meaning and add nothing? |

Each sub-test has its own examples and its own score. A combined 72% would hide that categorizing is at 95% and conflicts at 50%.

Evals are only for AI judgment calls. Anything code decides gets a [unit test](#unit-tests-not-evals).

## What counts as passing

| Mistake | Example | Limit |
|---|---|---|
| **False memory:** says something the chat doesn't support | Saves "understands binary trees" when the chat says you're struggling | Zero; one fails the run **(open)** |
| **Missed memory:** a real one wasn't saved | Leaves out "you're struggling with binary trees" | A percentage; close is fine. Set the number after a first run **(open)** |
| **Junk:** true, but doesn't belong | Saves the parallel databases comment | Counted separately; a few are allowed **(open)** |

The first and last rows together are *precision*: how much of what it saved was right. The middle row is *recall*: how much of what it should have saved it found.

Zero false memories in a small test set doesn't prove there will never be one. That is why every memory links back to its source message.

## Suite 1: Understanding the user

All examples use a workspace for a data structures and algorithms course.

### 1. Extraction

**Input:** one conversation and the workspace it belongs to.

**Rule:** save it only if it connects the person to this workspace.

| Chat says | Expected | Why |
|---|---|---|
| "You understand hash maps really well" | Save | About you, and about this course |
| "You're struggling with binary trees" | Save | About you, and about this course |
| "You were learning about parallel databases" | Skip | About you, but a different course |
| "A hash map does X, Y, Z" | Skip | General knowledge, not about you |
| A whole chat of textbook Q&A | Save nothing **(open)** | Checks that it can return an empty list |

**Grading:** compare against a hand-written list of what must and must not be saved. Code checks that each memory links to a real message. You or an AI judge decide whether the wording matches, since one fact can be phrased many ways.

### 2. Categorizing

**Input:** one statement with the messages around it.

**Rule:** the type is fact, decision or preference. Each memory also records whether it came from you or the AI.

| Statement | Type | From |
|---|---|---|
| "My midterm covers trees and graphs" | Fact | You |
| "Explain things with diagrams, I get it faster that way" | Preference | You |
| "You're struggling with binary trees" | Fact, shown as "AI thinks you're struggling with binary trees" | AI |
| "I'm going to do all my practice problems in Python" | Fact or decision **(open)** | You |
| AI: "You should use Python." You: "Yeah, let's do that." | Decision **(open)** | You |
| AI: "You should use Python." You never respond. | Not saved **(open)** | n/a |

**Grading:** code compares the type with the expected one.

### 3. Conflicts

**Input:** an old memory and a new one, with their dates if known.

The old memory in every row is "You're struggling with binary trees".

| New memory | Expected | What the app does |
|---|---|---|
| "Binary trees are still hard for you" | Repeat | Keeps one |
| "You've got binary trees down now" | Update | Uses the new one and marks the old one outdated |
| "You've always been strong at binary trees" | Contradiction | Asks you |
| "You understand hash maps really well" | Unrelated | Keeps both |

**Dates matter.** "You're solid on binary trees" is probably an update if it came a month later, and a contradiction if it came the same day. So each conversation needs a date. If you don't know it, it stays blank and the app asks you when there's a conflict **(open)**.

**Grading:** code compares the answer with the expected one.

## Suite 2: Building the context package

The package is a briefing you paste into another AI. It isn't the finished answer, so these tests judge the briefing and not the study plan that comes out of it.

Both sub-tests use this example:

- **Task:** "Make me a study plan for my midterm."
- **Picked memories:** struggles with binary trees (from AI), understands hash maps well (from AI), prefers diagrams, midterm covers trees and graphs.

### 1. Clarifying

**Input:** the task and the picked memories.

**Rule:** before writing the package, the AI lists anything unclear as a short to-do list. You answer it once and the package comes out. If nothing is unclear, there's no list.

| Midterm memory says | Expected |
|---|---|
| "Covers trees and graphs" | Asks whether that's everything on the midterm |
| "Covers only trees and graphs" | Asks nothing |

Use about as many clear cases as unclear ones. Otherwise an AI that always asks would score perfectly.

You can skip a question, and the package then keeps the original wording **(open)**.

**Grading:** code checks whether a list appeared. You or an AI judge check that it asked about the right thing.

### 2. Writing the package

**Input:** the task, the picked memories and your answers.

**Rule:** include what the task needs, keep the meaning, add nothing **(open)**.

**A good package**, if you skipped the midterm question:

> Make me a study plan for my midterm. It covers trees and graphs. An AI noted that I struggle with binary trees, so focus there. I learn better with diagrams.

**It fails if it:**

- **Leaves out something the task needs**, like binary trees or diagrams.
- **Changes the meaning**, like adding "only" or stating the AI's opinion as a proven fact.
- **Makes something up**, like a midterm date.

Clutter is counted separately, like junk in extraction. Hash maps are debatable here, so this example passes with or without them.

**Grading:** a checklist per example, answered yes or no by you or an AI judge.

## Unit tests, not evals

Code decides these, so they should pass every time:

- **No leakage:** nothing from an unselected conversation reaches the AI or the package. This includes a picked memory that was updated from an unselected conversation. The requirements list leakage under evals, but filtering happens in code before the AI sees anything.
- **Source links:** every memory points to a message that exists.
- **Who said it:** you or the AI, looked up from the linked message **(open)**.
- **Outdated memories:** the old version is marked outdated and stays in history.

## How to run it

1. **Write about 30 examples by hand:** 7 each for extraction, categorizing and conflicts, 6 for clarifying and 4 for writing. Write the expected answer for each before running anything.
2. **Run each example 3 times**, because the same input can give different results. Any false memory in any run counts.
3. **Read the outputs, not only the scores.** A failure can be a bad test or a bad grader.
4. **Set the passing percentages** from that first run.
5. **Change one thing at a time**, then rerun.
6. **Add odd cases as real chats reveal them.** Once an example passes reliably, keep it as a check that later changes don't break it.

Grade by hand first. Before trusting an AI judge, check that it agrees with your own grades. Keep test examples out of the prompt, or the score will look better than the AI really is **(open)**.

Build suite 1 first, because suite 2 depends on good memories. After both work, add a few tests that go from pasted chat to finished package.

## Open decisions

| # | Decision | Suggestion |
|---|---|---|
| 1 | Is "all my practice problems in Python" a fact or a decision? | Decision. You chose it and could change it, and newer decisions replace older ones |
| 2 | What happens to AI suggestions? | Save one as your decision if you accept it in the chat. Otherwise skip it |
| 3 | What if a conversation's date is unknown? | Leave it blank, and ask you if there's a conflict |
| 4 | What are the limits? | Zero false memories, a few junk ones, and a percentage for missed ones set after the first run |
| 5 | Can you skip a clarifying question? | Yes, and the original wording stays |
| 6 | What is the package rule? | Include what the task needs, keep the meaning, add nothing |
| 7 | Is "who said it" a unit test? | Yes, since code can look it up |
| 8 | Is an all-textbook chat a test? | Yes, with an empty list as the right answer |
| 9 | Can test examples appear in the prompt? | No |

## Not covered yet

- **Flagging low-confidence memories.** The app is meant to flag these for you, but there's no rule yet for what counts as low confidence.
- **Ranking memories for a task.** You pick the memories yourself in the MVP, so this can wait.
- **Repeated suggestions, after the MVP.** If several AIs suggest the same thing, offer to keep or dismiss it.

## Reference

The approach follows Anthropic's [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents): start with 20 to 50 tasks, write reference answers, test both directions, prefer code graders and read the outputs.
