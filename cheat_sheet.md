# Top 10 Prompt Templates

A collection of reusable prompt templates for common tasks. Replace the square-bracket placeholders with your own information before using each template.

## 1. Summarise

`Summarise [text] for [audience] in [number] bullet points. Keep the key facts and omit repetition.`

## 2. Rewrite

`Rewrite [text] in a [tone] tone for [audience]. Preserve the meaning and do not add facts.`

## 3. Extract Data

`Extract [fields] from the text below. Return a [table/JSON] and use "Not provided" for missing values. Do not guess: [text].`

## 4. Generate Ideas

`Generate [number] ideas for [goal]. For each, include [criteria]. Respect these constraints: [constraints].`

## 5. Explain Simply

`Explain [concept] to a [audience] using a familiar analogy and one practical example. Avoid unexplained jargon.`

## 6. Act as an Expert

`Act as a [role]. Help me with [task]. Consider [criteria] and return [desired output].`

## 7. Few-Shot Classification

`Classify the input as [labels]. Examples: [example 1] -> [label]; [example 2] -> [label]. Now classify: [input].`

## 8. Structured JSON

`Return valid JSON with exactly these keys: [keys]. Use null for missing values. Do not include text outside the JSON.`

## 9. Debug Code

`Review this [language] code. Identify the bug, explain the cause, provide a minimal fix, and give one test case: [code].`

## 10. Evaluate with a Rubric

`Evaluate [work] against [criteria]. Score each criterion from 1 to 5, explain the scores, and suggest the three highest-impact improvements.`

---

## Tips for Better Prompting

1. Give clear and specific instructions.
2. Include relevant context about the task.
3. Specify the expected output format.
4. Provide examples when the task requires a particular pattern.
5. Mention constraints such as word limits or tone.
6. When comparing prompts, keep the model and input the same.

