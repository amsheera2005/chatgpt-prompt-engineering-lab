
# Prompt Engineering Experiments

**Model used:** ChatGPT  
**Date:** 13 December 2026

---

# Experiment 1 — Zero-shot Prompting

## Objective
Understand how a simple prompt and a more specific prompt affect the quality and detail of an AI-generated explanation.

## Input
Explain the concept of overfitting in machine learning.

## Before Prompt
Overfitting?

## Before Response

What is Overfitting in Machine Learning?

Overfitting occurs when a machine learning model learns the training data too well, including noise and unnecessary details, instead of learning the actual patterns.

As a result:
- It performs very well on training data.
- It performs poorly on new, unseen data.

**Example:**

Imagine a student preparing for an exam. The student memorizes 100 practice questions but cannot answer slightly different questions in the actual exam.

Similarly, an overfitted model memorizes training examples instead of learning general patterns.

**Example in machine learning:**

| Dataset | Accuracy |
|---|---:|
| Training data | 99% |
| Testing data | 65% |

This difference indicates possible overfitting.

**Common causes:**
1. Model is too complex.
2. Training dataset is too small.
3. Too many unnecessary features.
4. Training for too many epochs.
5. Learning noise instead of meaningful patterns.

**Prevention techniques:**
- Regularization (L1/L2)
- Dropout
- Early stopping
- Cross-validation
- Data augmentation
- Pruning

## Improved Prompt

Explain overfitting in machine learning in simple language. Include one everyday analogy and one short example.

## After Response

What is Overfitting in Machine Learning?

Overfitting happens when a machine learning model memorizes the training data instead of learning the actual patterns.

Because of this, the model performs very well on training data but poorly on new, unseen data.

**Everyday analogy:**

Imagine a student preparing for an exam:
- The student memorizes all the textbook answers.
- But when the teacher changes the questions slightly, the student cannot answer them.

The student memorized the answers but did not understand the concepts.

This is called overfitting in machine learning.

**Short example:**

Suppose we train a model to predict house prices.

- Training accuracy: 99%
- Testing accuracy: 60%

The model performs very well on houses it has already seen but struggles to predict prices of new houses.

This indicates overfitting.

**Prevention techniques:**
- Use more training data.
- Apply regularization.
- Use dropout.
- Stop training early using early stopping.

**In one sentence:** Overfitting means the model memorizes training data rather than learning patterns that help it make accurate predictions on new data.

## Comparison

The first prompt was very short and did not specify the expected explanation or format. ChatGPT still provided a detailed answer, including the definition, causes, prevention methods, and an example.

The improved prompt clearly specified that the explanation should use simple language and include an everyday analogy and a short example.

The improved response was more focused and easier to understand. It directly explained the concept using a student preparing for an exam and included a house-price prediction example.

However, the first response contained additional information, such as different types of model fit and several prevention techniques, which were not included in the second response.

Therefore, the improved prompt produced a more focused explanation rather than necessarily a more complete one.

## Learning

Zero-shot prompting means asking an AI model to perform a task without providing example input-output pairs. Adding clear instructions about the expected audience, explanation style, and content can make the response more relevant and focused.

---

# Experiment 2 — Role Prompting

## Objective
Understand how assigning a specific professional role to ChatGPT changes the quality and relevance of its response.

## Input
I am a computer science student. I know Python and machine learning. I am looking for an internship.

## Before Prompt
Improve this resume summary.

## Before Response

Here’s a more professional and concise resume summary:

Computer Science undergraduate with a strong foundation in Python, machine learning, and problem-solving. Interested in developing practical AI/ML solutions and applying technical skills to real-world challenges. Seeking an internship to gain industry experience, contribute to meaningful projects, and further strengthen technical skills.

## Improved Prompt

Act as a senior technical recruiter.

Review this student resume summary for clarity, relevance, and evidence.

Suggest a revised version without inventing experience:

I am a computer science student. I know Python and machine learning. I am looking for an internship.

## After Response

### Recruiter Review

The AI reviewed the summary using five criteria:

1. Clarity — Good.
2. Relevance — Moderate.
3. Evidence — Weak.
4. Professionalism — Needs improvement.
5. Internship focus — Good.

It identified that the original summary was understandable but generic and lacked specific evidence of technical abilities.

### Key Improvements Suggested

- Replace informal wording with professional language.
- Mention Python and machine learning as technical skills.
- Explain the internship objective clearly.
- Avoid unsupported claims about experience or achievements.

### Revised Resume Summary

Computer Science undergraduate with knowledge of Python programming and machine learning. Interested in developing AI/ML solutions and applying problem-solving skills to real-world challenges. Seeking an internship to gain practical industry experience, contribute to technical projects, and strengthen software development skills.

## Comparison

The first prompt generated a professional resume summary directly.

The improved prompt asked ChatGPT to act as a senior technical recruiter. As a result, the response included a structured evaluation, identified weaknesses, suggested specific improvements, and provided a revised summary.

The second response was more detailed and explained why certain changes were necessary. It also emphasised avoiding unsupported claims.

## Learning

Role prompting helps guide an AI model to respond from a particular professional perspective. Assigning a role can make feedback more targeted, structured, and relevant to the task.

---

# Overall Progress

| Experiment | Technique | Status |
|---|---|---|
| 1 | Zero-shot Prompting | Completed |
| 2 | Role Prompting | Completed |
| 3 | Few-shot Prompting | Completed |
| 4 | Structured Output (JSON) | Completed |
| 5 | Step-by-Step Prompting | Completed |
| 6 | Context-Based Prompting | Completed |
| 7 | Stepwise Task Instructions | Completed |
| 8 | Context Prompting | Completed |
| 9 | Persona Plus Constraints | Completed |
| 10 | Delimiter Use | Completed |
| 11 | Extraction with Missing Values | Completed |
| 12 | Idea Generation | Completed |
| 13 | Evaluation Rubric | Completed |
| 14 | Counterexample Request | Completed |
| 15 | Iterative Refinement | Completed |
---

# Experiment 3 — Few-shot Prompting

## Objective
Understand how providing examples in a prompt helps ChatGPT follow a particular pattern when performing a classification task.

## Input
The app is useful but takes too long to load.

## Before Prompt
Classify the sentiment of this feedback:

"The app is useful but takes too long to load."

## Before Response
Sentiment: Mixed (Neutral)

Positive: "The app is useful."

Negative: "Takes too long to load."

Explanation: The user appreciates the app's usefulness but is dissatisfied with its loading speed.

## Improved Prompt
Classify customer feedback into one of these categories: Positive, Negative, or Mixed.

Follow these examples:

"Easy to use!" -> Positive

"It crashes often." -> Negative

"Good features, poor speed." -> Mixed

Now classify this feedback:

"The app is useful but takes too long to load."

Return only the category and one short explanation.

## After Response
Mixed — The app is useful (positive), but it takes too long to load (negative).

## Comparison
The first prompt produced a correct classification but included an additional breakdown of the positive and negative aspects of the feedback.

The improved prompt provided three examples showing how different types of feedback should be classified. It produced a shorter and more structured response that followed the requested format.

Both responses identified the correct sentiment. However, the improved prompt was more concise and followed the output instructions more closely.

## Learning
Few-shot prompting means providing examples within a prompt to demonstrate the expected input-output pattern. These examples help guide the AI model when handling new inputs.

---
---

# Experiment 4 — Structured Output (JSON)

## Objective
Understand how specifying a structured output format helps ChatGPT return information in a predictable and organised way.

## Input
The workshop is on 18 August at 2 PM in Lab 3.

## Before Prompt
What are the workshop details?

The workshop is on 18 August at 2 PM in Lab 3.

## Before Response
Date: 18 August

Time: 2:00 PM

Venue: Lab 3

## Improved Prompt
Extract the event details and return valid JSON with exactly these keys:

date, time, venue

Use null for missing values.

Text:
"The workshop is on 18 August at 2 PM in Lab 3."

Return only valid JSON without any additional explanation.

## After Response
```json
{
  "date": "18 August",
  "time": "2:00 PM",
  "venue": "Lab 3"
}
```

## Comparison
Both prompts successfully extracted the correct event details. However, the first response presented the information as ordinary text, while the improved prompt returned valid JSON with exactly the three requested keys and no additional explanation.

## Learning
Structured output prompting helps control the format of an AI response. Specifying JSON keys and output restrictions makes the response more predictable and easier for programs to process.

------

# Experiment 5 — Step-by-Step Prompting

## Objective
Understand how asking ChatGPT to solve a problem step by step produces a clear and organised explanation.

## Input
A shop sells a notebook for ₹40. A student buys 5 notebooks and pays ₹250. How much money should the student get back?

## Before Prompt
A shop sells a notebook for ₹40. A student buys 5 notebooks and pays ₹250. How much money should the student get back?

## Before Response
Cost of 1 notebook = ₹40

Cost of 5 notebooks = 40 × 5 = ₹200

Amount paid = ₹250

Change = 250 − 200 = ₹50

Answer: ₹50

## Improved Prompt
Solve this problem step by step.

A shop sells a notebook for ₹40. A student buys 5 notebooks and pays ₹250.

Show:
1. The cost of 5 notebooks.
2. The total amount paid.
3. The change received.

Include the calculation for each step and clearly state the final answer.

## After Response
**Step 1: Calculate the cost of 5 notebooks**

Cost of 1 notebook = ₹40

Number of notebooks = 5

Total cost = 40 × 5 = ₹200

**Step 2: Total amount paid**

The student pays = ₹250

**Step 3: Calculate the change received**

Change = Amount paid − Total cost

= 250 − 200 = ₹50

**Final Answer**

The student should receive ₹50 as change.

## Comparison
Both responses calculated the correct change of ₹50. The first response gave a short calculation, while the improved prompt organised the explanation into three clearly labelled steps and showed the calculation for each step.

## Learning
Step-by-step prompting helps break a problem into smaller parts. It makes calculations easier to follow and helps ensure that important steps are included in the answer.

---

---

# Experiment 6 — Context-Based Prompting

## Objective
Understand how providing background information and personal goals helps ChatGPT generate more relevant and useful responses.

## Input
Suggest 5 ways to improve my Python programming skills.

## Before Prompt
Suggest 5 ways to improve my Python programming skills.

## Before Response
Here are 5 effective ways to improve your Python programming skills:

1. Practice coding daily using platforms like LeetCode, HackerRank, and CodeChef.
2. Build real-world projects such as a chatbot, expense tracker, web scraper, or machine learning application.
3. Learn Python fundamentals deeply, including loops, functions, lists, dictionaries, OOP, exception handling, and file handling.
4. Study data structures and algorithms such as arrays, strings, stacks, queues, trees, sorting, and searching.
5. Read and improve existing code by exploring GitHub projects and learning to write clean, efficient, reusable programs.

The response also recommended spending 30 minutes solving coding problems and 30 minutes building projects every day.

## Improved Prompt
I am a computer science undergraduate who knows Python basics. I want to improve my Python programming skills for software engineering internships. I can spend 1 hour every day practising.

Suggest 5 practical ways to improve my Python skills. For each suggestion, include a short explanation and one specific activity I can practise. Keep the suggestions suitable for a beginner-to-intermediate learner.

## After Response
The response suggested five areas:

1. **Practice Python coding problems:** Solve two LeetCode problems daily, starting with arrays, strings, dictionaries, and loops.
2. **Learn Data Structures and Algorithms:** Implement lists, linked lists, stacks, queues, hash maps, trees, sorting, and searching algorithms.
3. **Build Small Python Projects:** Create projects such as an expense tracker, student management system, or file organizer.
4. **Learn Object-Oriented Programming:** Practise classes, objects, constructors, inheritance, encapsulation, and methods.
5. **Learn Debugging, Testing, and Clean Code:** Practise debugging, pytest, exception handling, and Git/GitHub.

It also provided a daily one-hour study schedule and recommended learning resources.

## Comparison
The first response provided general advice that could apply to anyone learning Python. The improved prompt produced more targeted suggestions related to software engineering internships. It also included specific practice activities, project examples, and a daily study schedule.

## Learning
Context-based prompting improves the relevance of AI responses by providing background information, goals, skill level, and available time. More useful context helps ChatGPT generate recommendations that better match the user's situation.

---
---

# Experiment 7 — Stepwise Task Instructions

## Objective
Understand how breaking a debugging request into specific steps helps ChatGPT provide a clearer diagnosis and solution.

## Input
A Python function that should calculate the average of a list but returns the total instead.

## Before Prompt
Fix this code:

```python
def calculate_average(numbers):
    total = sum(numbers)
    return total

print(calculate_average([10, 20, 30]))
```

## Before Response
The function currently returns the sum of the numbers instead of their average.

To fix it, divide the total by the number of elements.

```python
def calculate_average(numbers):
    total = sum(numbers)
    return total / len(numbers)

print(calculate_average([10, 20, 30]))
```

Output:
```text
20.0
```

## Improved Prompt
Review this Python code. First identify the likely bug, then explain why it occurs, then provide the smallest corrected version, and finally show one test case:

```python
def calculate_average(numbers):
    total = sum(numbers)
    return total

print(calculate_average([10, 20, 30]))
```

## After Response
**1. Identify the bug**

The function returns the sum instead of the average.

**2. Explain why it occurs**

The function calculates the total using `sum(numbers)` but does not divide it by the number of elements.

**3. Corrected code**

```python
def calculate_average(numbers):
    total = sum(numbers)
    return total / len(numbers)

print(calculate_average([10, 20, 30]))
```

**4. Test case**

Input:
```python
[10, 20, 30]
```

Calculation:
```text
(10 + 20 + 30) / 3 = 20
```

Output:
```text
20.0
```

## Comparison
Both prompts identified the problem and provided corrected code. The improved prompt organised the debugging process into four requested stages: bug identification, explanation, correction, and testing. This made the response easier to follow.

## Learning
Stepwise task instructions help organise complex tasks into smaller steps. In debugging, this makes it easier to understand the cause of an error before applying a correction.

---

# Experiment 8 — Context Prompting

## Objective
Understand how adding practical constraints and background information helps ChatGPT create a more useful study plan.

## Input
A student has two hours to revise one exam chapter.

## Before Prompt
Make a study plan.

## Before Response
Here is a simple two-hour study plan:

1. First 30 minutes: Read the chapter and understand the main concepts.
2. Next 30 minutes: Review important definitions and formulas.
3. Next 30 minutes: Practise questions and examples.
4. Last 30 minutes: Revise important points and test your understanding.

## Improved Prompt
I have two hours to revise one exam chapter. Create a realistic plan with focused study blocks, short breaks, and a final recall session. Avoid adding resources I have not mentioned.

## After Response
Here is a realistic two-hour revision plan:

| Time | Activity |
|---|---|
| 0–25 minutes | Read the chapter and identify important concepts. |
| 25–30 minutes | Take a short break. |
| 30–55 minutes | Study definitions, formulas, and key points. |
| 55–60 minutes | Take a short break. |
| 60–85 minutes | Solve practice questions and examples. |
| 85–90 minutes | Take a short break. |
| 90–110 minutes | Revise difficult topics and important results. |
| 110–120 minutes | Close the notes and recall the main concepts from memory. |

The final 10 minutes are reserved for active recall to check how much you remember.

## Comparison
The first prompt produced a basic study schedule with four equal time blocks. The improved prompt included focused study sessions, short breaks, and a final recall session. It also divided the available two hours into a more detailed timetable.

## Learning
Context prompting helps ChatGPT understand the conditions of a task. Providing the available time and specific requirements makes the response more practical and relevant.

---

# Experiment 9 — Persona Plus Constraints

## Objective
Understand how combining a professional role with specific output constraints improves email writing.

## Input
Ask a professor for a 15-minute meeting.

## Before Prompt
Write an email to my professor.

## Before Response
**Subject: Request for a Meeting**

Dear Professor,

I hope you are doing well.

I would like to request a meeting with you to discuss a few academic matters. Please let me know when you would be available.

Thank you for your time.

Best regards,  
[Your Name]

## Improved Prompt
Act as a professional communication coach. Draft a polite email asking a professor for a 15-minute meeting. Keep it under 120 words and leave placeholders for the professor's name and my availability.

## After Response
**Subject: Request for a 15-Minute Meeting**

Dear Professor [Professor's Name],

I hope you are doing well.

I would like to request a 15-minute meeting with you to discuss an academic matter. I am available on [mention your available dates and times], but I would be happy to adjust according to your schedule.

Please let me know if any of these times would be convenient for you.

Thank you for your time and consideration.

Best regards,  
[Your Name]

## Comparison
The first response provided a general meeting request. The improved prompt produced a more specific email by mentioning the 15-minute duration, including placeholders for missing details, and maintaining a polite professional tone.

## Learning
Persona prompting gives ChatGPT a particular professional perspective, while output constraints control details such as tone, word count, and required information. Combining both techniques can produce more suitable writing.

---

# Experiment 10 — Delimiter Use

## Objective
Understand how delimiters help ChatGPT identify the exact text that needs to be rewritten.

## Input
A rough paragraph supplied between delimiters.

## Before Prompt
Rewrite this:

Our college fest was good and many students came. There were many activities and the events were nice. Everyone enjoyed it and it was a good experience.

## Before Response
Our college fest was a wonderful experience, with many students participating enthusiastically. A variety of activities and exciting events made the celebration enjoyable for everyone.

## Improved Prompt
Rewrite only the text between `<text>` tags in a clear, natural style. Preserve its meaning and do not add new facts.

<text>
Our college fest was good and many students came. There were many activities and the events were nice. Everyone enjoyed it and it was a good experience.
</text>

## After Response
Our college fest was an enjoyable experience, with many students attending and participating. The variety of activities and events made the celebration memorable for everyone.

## Comparison
Both prompts produced clearer versions of the original paragraph. However, the improved prompt explicitly identified the text to rewrite using delimiters and instructed ChatGPT to preserve the original meaning without adding new facts.

## Learning
Delimiters such as XML-style tags help separate the input text from the instructions. This makes it easier for ChatGPT to identify which content it should process.

---

# Experiment 11 — Extraction with Missing Values

## Objective
Understand how instructions for handling missing information can reduce unsupported assumptions during data extraction.

## Input
A short professional bio that does not include a phone number or location.

## Before Prompt
Extract the person's details.

## Before Response
- Name: Ananya Rao
- Role: Software Engineering Intern
- Organisation: TechNova Solutions
- Email: ananya.rao@example.com
- Phone: Not mentioned
- Location: Not mentioned

## Improved Prompt
Extract name, role, organisation, email, and phone from this text. Return a table. Write 'Not provided' for missing fields. Do not guess:

"Ananya Rao is a Software Engineering Intern at TechNova Solutions. She can be contacted at ananya.rao@example.com."

## After Response
| Field | Extracted Information |
|---|---|
| Name | Ananya Rao |
| Role | Software Engineering Intern |
| Organisation | TechNova Solutions |
| Email | ananya.rao@example.com |
| Phone | Not provided |

## Comparison
Both prompts extracted the available details and did not invent a phone number. The improved prompt returned the information in a table and used the exact phrase "Not provided" for missing information.

## Learning
Explicit missing-value instructions help prevent guessing during information extraction. Specifying a table also makes the extracted information easier to read and organise.

---

# Experiment 12 — Idea Generation

## Objective
Understand how adding requirements to an idea-generation prompt produces more practical and actionable suggestions.

## Input
Beginner Python project ideas.

## Before Prompt
Give me project ideas.

## Before Response
Here are some beginner-friendly Python project ideas:

1. Calculator
2. To-do list application
3. Number guessing game
4. Expense tracker
5. Password generator
6. Weather application
7. Student management system
8. Quiz application

## Improved Prompt
Suggest 8 beginner Python project ideas. For each, include the problem solved, core features, and one skill practised. Avoid projects requiring paid APIs.

## After Response
### 1. Calculator
- **Problem solved:** Performs basic mathematical calculations.
- **Core features:** Addition, subtraction, multiplication, and division.
- **Skill practised:** Functions and conditional statements.

### 2. To-Do List
- **Problem solved:** Helps users organise daily tasks.
- **Core features:** Add, view, complete, and delete tasks.
- **Skill practised:** Lists and file handling.

### 3. Number Guessing Game
- **Problem solved:** Provides a simple number-guessing game.
- **Core features:** Random number generation, hints, and attempt counting.
- **Skill practised:** Loops and conditional statements.

### 4. Expense Tracker
- **Problem solved:** Helps users track their spending.
- **Core features:** Add expenses, calculate totals, and display spending categories.
- **Skill practised:** Dictionaries and file handling.

### 5. Password Generator
- **Problem solved:** Generates random passwords.
- **Core features:** Select password length and include different character types.
- **Skill practised:** Strings and random module.

### 6. Student Management System
- **Problem solved:** Stores and manages student information.
- **Core features:** Add students, search records, and update marks.
- **Skill practised:** Object-oriented programming and dictionaries.

### 7. Quiz Application
- **Problem solved:** Allows users to test their knowledge.
- **Core features:** Multiple-choice questions, score calculation, and final results.
- **Skill practised:** Lists, dictionaries, and conditional statements.

### 8. File Organizer
- **Problem solved:** Organises files into folders based on their extensions.
- **Core features:** Identify file types and move files into appropriate folders.
- **Skill practised:** File handling and the `os` module.

These projects can be developed using Python's built-in features without requiring paid APIs.

## Comparison
The first prompt generated a simple list of project names. The improved prompt provided additional information about the problem solved, core features, and programming skills practised for every idea. It also followed the requirement to avoid paid APIs.

## Learning
Idea-generation prompts become more useful when they specify the number of ideas, target difficulty, required details, and restrictions. These instructions turn general suggestions into actionable project plans.

---

# Experiment 13 — Evaluation Rubric

## Objective
Understand how using a predefined evaluation rubric helps ChatGPT provide structured and specific feedback.

## Input
A draft answer to the question: What is an API?

Draft answer:

"An API is something that allows two software applications to communicate with each other. It helps applications share information and use features provided by other applications."

## Before Prompt
Is this answer good?

## Before Response
Yes, this is a good answer. It correctly explains that an API allows different software applications to communicate and share information.

To improve it, you could include a simple example, such as how a weather application uses an API to get weather information from a server.

## Improved Prompt
Evaluate this answer on accuracy, clarity, completeness, and relevance. Score each from 1 to 5, explain each score briefly, and suggest the three most important improvements:

"An API is something that allows two software applications to communicate with each other. It helps applications share information and use features provided by other applications."

## After Response
### Evaluation

| Criterion | Score | Explanation |
|---|---:|---|
| Accuracy | 5/5 | Correctly describes the purpose of an API. |
| Clarity | 4/5 | Uses simple and understandable language. |
| Completeness | 3/5 | Does not explain how APIs work or provide an example. |
| Relevance | 5/5 | Directly answers the question. |

### Three Most Important Improvements

1. Explain that an API defines how software systems request and exchange information.
2. Include a practical example, such as a weather application retrieving information from a weather service.
3. Mention that APIs allow applications to use functionality provided by other software systems.

### Suggested Improved Answer

An API (Application Programming Interface) allows two software applications to communicate and exchange information. It defines how one application can request data or services from another. For example, a weather application can use a weather API to retrieve current weather information.

## Comparison
The first prompt gave general positive feedback and one improvement suggestion. The improved prompt evaluated the answer using four specific criteria, assigned scores, explained each score, and suggested three important improvements.

## Learning
Evaluation rubrics make feedback more structured and measurable. Defining criteria and scoring requirements helps ChatGPT identify specific strengths and weaknesses instead of giving only a general opinion.

---

# Experiment 14 — Counterexample Request

## Objective
Understand how requesting both examples and counterexamples helps explain the limitations of a programming rule.

## Input
A Python programming rule: Dictionary keys must be strings.

## Before Prompt
Explain this rule.

## Before Response
In Python, dictionaries store information using key-value pairs. A key is used to access its corresponding value.

For example:

```python
student = {
    "name": "Ananya",
    "age": 20
}
```

Here, `"name"` and `"age"` are dictionary keys.

## Improved Prompt
Explain this rule with one example where it works and one counterexample where it does not apply. Explain the difference:

"A dictionary key must be a string."

## After Response
The statement "A dictionary key must be a string" is incorrect.

Python dictionaries can use different immutable types as keys, not just strings.

### Example where the rule appears to work

```python
student = {
    "name": "Ananya",
    "age": 20
}

print(student["name"])
```

Output:

```text
Ananya
```

Here, both keys are strings.

### Counterexample

```python
data = {
    1: "One",
    2: "Two"
}

print(data[1])
```

Output:

```text
One
```

Here, the dictionary uses integers as keys.

### Difference

Python dictionary keys do not have to be strings. They can be immutable and hashable objects, such as strings, integers, and tuples containing hashable elements.

## Comparison
The first prompt explained how dictionary keys work using only a string-key example. The improved prompt tested the stated rule and showed that it was not universally true by providing an integer-key counterexample.

## Learning
Counterexamples help identify incorrect assumptions and understand the limitations of a rule. Asking for both a valid example and a counterexample gives a more complete explanation.

---

# Experiment 15 — Iterative Refinement

## Objective
Understand how dividing the editing process into multiple passes helps improve a draft while preserving its original meaning.

## Input
A first draft of a short description.

Draft:

"Our college coding club is a club for students who like coding. We conduct coding events and activities. Students can learn coding and improve their skills. It is a good place for students interested in programming."

## Before Prompt
Make this better:

"Our college coding club is a club for students who like coding. We conduct coding events and activities. Students can learn coding and improve their skills. It is a good place for students interested in programming."

## Before Response
Our college coding club provides a platform for students interested in programming to develop their coding skills. Through coding events and activities, members can learn, practise, and improve their programming abilities.

## Improved Prompt
Improve this draft in two passes.

Pass 1: Identify unclear or repetitive parts.

Pass 2: Rewrite it while preserving the original meaning and tone.

Show the final version separately:

"Our college coding club is a club for students who like coding. We conduct coding events and activities. Students can learn coding and improve their skills. It is a good place for students interested in programming."

## After Response
### Pass 1: Identify unclear or repetitive parts

1. The phrase "club for students who like coding" is repetitive.
2. "Coding events and activities" could be expressed more naturally.
3. The ideas of learning coding and improving programming skills overlap.
4. The final sentence repeats the purpose of the first sentence.

### Pass 2: Revised Version

Our college coding club provides a welcoming space for students interested in programming. Through coding events and practical activities, members can learn new concepts, practise their skills, and improve their programming abilities.

## Comparison
The first prompt directly rewrote the paragraph into a clearer version. The improved prompt first identified repetitive and unclear sentences and then provided a revised version. This made the editing process easier to understand and inspect.

## Learning
Iterative refinement improves writing through multiple stages. Reviewing problems before rewriting helps make the changes more deliberate while preserving the original meaning.

---