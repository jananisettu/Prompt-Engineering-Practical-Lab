# Prompt Engineering Lab – Experiments

Run each prompt in ChatGPT or another AI assistant. Save the response or a short, accurate summary in `results.md`.

## Experiment 1: Basic prompt vs. improved prompt

**Purpose:** Compare a vague prompt with a clear prompt.

**Prompt A – Basic**
```text
Explain photosynthesis.
```

**Prompt B – Improved**
```text
Act as a science tutor for a beginner.
Explain photosynthesis in simple English in 5 bullet points.
Include one everyday example and define any difficult word.
Keep the answer under 120 words.
```

**What to check:** Which answer is easier to understand? Did the improved prompt follow the requested length and format?

## Experiment 2: Zero-shot prompting

**Purpose:** Ask for a task without giving examples.

**Prompt**
```text
Write a polite 4-line message to a teacher requesting one extra day
to submit an assignment. Use simple, respectful English.
```

**What to check:** Is the message polite, relevant, and exactly four lines?

## Experiment 3: Few-shot prompting

**Purpose:** Give examples so the AI can follow a pattern.

**Prompt**
```text
Convert each informal sentence into polite English.

Example 1:
Informal: Send me the notes.
Polite: Could you please share the notes with me?

Example 2:
Informal: Tell me the time.
Polite: Could you please let me know the time?

Now convert:
Informal: Give me the assignment details.
```

**What to check:** Does the new sentence follow the style of the examples?

## Experiment 4: Role-based prompting

**Purpose:** Give the AI a role and define the audience.

**Prompt**
```text
Act as a beginner Python tutor.
Teach me what a variable is.
Assume I have never programmed before.
Use simple English, one small Python example, and explain the output.
```

**What to check:** Is the explanation suitable for a beginner? Does the example match the explanation?

## Experiment 5: Step-by-step prompting

**Purpose:** Split a larger task into manageable steps.

**Prompt**
```text
Help me plan a simple one-week study timetable.
First, list the information a student should consider.
Then create a sample timetable with study sessions, short breaks,
revision time, and sleep. Use a clear table.
If any personal details are missing, state your assumptions.
```

**What to check:** Is the plan organised? Are assumptions clearly stated? Is the table readable?

## Optional challenge: Improve your own prompt

Choose any topic you are studying. Write:
1. Your first prompt.
2. A revised prompt that adds role, context, constraints, and output format.
3. A short comparison of the two responses.
