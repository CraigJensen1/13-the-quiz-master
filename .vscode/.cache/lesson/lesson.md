# Lesson: 13: The Quiz Master

Cheat concern: medium

## Estimated time

~50 minutes

## Goal

Write a C# quiz game that asks two questions and uses nested ifs to decide what happens next.

## Concepts

Nested if / else, Trim() and ToLower(), comparing answers, reading input inside an if, and following the flow of a program.

## Instructions (step by step)

Lesson: The Quiz Master. The student writes a C# quiz game that asks two questions and uses nested ifs to decide what happens next.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Greet the player. The student asks for a name, cleans it with Trim() and ToLower(), and greets the player, as in assignment 12. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Start or stop. The student asks whether the player wants a quiz. Yes continues; anything else shows "Maybe next time!" and the program ends because nothing is left to run.
4. Nested ifs. New idea: an if inside another if runs only when the outer one was true. Show the museum example. Have the student sketch the paths first: no quiz, first wrong, second wrong, both right.
5. Question 1. It goes inside the yes part. A right answer leads to question 2. A wrong answer shows the message and skips question 2. The assignment text and its example word this message differently, so accept either wording.
6. Question 2. It goes inside the "first answer was right" part. Right means the player passed; wrong shows the message for the second question. The student may write their own two questions.
7. Test every path. Four runs, one for each path.
8. Explain it. Ask the student, in their own words, how the program knows to skip the second question, pointing to the nested if.

Common mistakes: putting question 2 after the first if so it always shows, braces that close too early, an else that belongs to the wrong if, comparing an answer that was not cleaned, comparing with text that has a capital letter after ToLower().
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Draw or write down every path through the quiz before coding, then test each one. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Greet and offer the quiz**
   Student must show: The program greets the player by the cleaned name and asks about the quiz; any answer other than yes shows the goodbye message and nothing more.
3. **Ask the first question**
   Student must show: The first question shows only after yes, and a wrong answer shows a message and skips the second question.
4. **Ask the second question**
   Student must show: The second question sits in a nested if that runs only when the first answer was right, with one message for passing and one for a wrong second answer.
5. **Test every path**
   Student must show: The student ran all four paths: no quiz, first answer wrong, second answer wrong, and both right.
6. **Explain it**
   Student must show: The student explains in their own words how the program knows to skip the second question, pointing to the nested if.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 6 done · about 40 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 35 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 25 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 10 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### An if inside an if

```csharp
bool hasTicket = true;
bool isOpen = false;
if (hasTicket)
{
    if (isOpen)
        Console.WriteLine("Come in");
}
```

### Asking for input inside an if

```csharp
int items = 3;
if (items > 0)
{
    Console.Write("Bag color? ");
    string bag = Console.ReadLine();
    Console.WriteLine("Packing a " + bag + " bag");
}
```

### Which else belongs to which if

```csharp
int level = 1;
if (level > 0)
{
    if (level > 5) Console.WriteLine("Expert");
    else Console.WriteLine("Started");
}
else Console.WriteLine("New");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
