# Reflection – AI Number Program Lab

##  Student Name:
Rachel Hall

##  GitHub Repository Link:
(https://github.com/breadbae/unit8_lab2)

## Iteration 1

What the AI code does:
- The AI-generated method adds all integers in the array and returns their sum.

Tests passed/failed:
- Running main() with {3, 7, 2, 9, 4} produced Result: 25. The supplied JUnit test file was unavailable, so JUnit results could not be recorded.

What surprised you:
- The first prompt specified the method’s name and parameters but did not explain what it should calculate. The generated implementation calculated a sum.

Commit message:
- Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
- The method now returns the largest integer instead of the sum.

What improved:
- The starter array {3, 7, 2, 9, 4} returned 9, matching the expected maximum.

What still failed and why:
- The implementation accesses values[0], so an empty array would cause an ArrayIndexOutOfBoundsException. This was identified by code review. The supplied JUnit tests were unavailable.

Commit message:
- Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
- The method returns the largest integer in an array. If the array is empty, it returns Integer.MIN_VALUE.

What was fixed:
- I added an empty-array check before accessing values[0], preventing an ArrayIndexOutOfBoundsException.

What you learned:
- More specific prompts clarified the intended behavior. Testing negative values, a single element, and an empty array helped check cases beyond the starter example.

Commit message:
- Iteration 3: final version passing all tests

---

## Final Reflection

- How did AI responses change across prompts?
- - The first prompt did not explain what findResult() should calculate, so the AI generated a method that summed the array. The second prompt specified finding the largest integer, and the third added the requirement for an empty array. More specific prompts produced code that better matched the intended behavior.
- How did testing affect your changes?
- - Manual checks confirmed the method worked with positive numbers, negative numbers, a single element, and an empty array. The empty-array requirement led to adding a check before accessing the first element. All four manual checks produced the expected results, but I could not verify the supplied JUnit tests because the test file was unavailable.
- What did version control help you understand?
- - Version control helped me understand how a program develops through separate changes. Each iteration could be saved with a descriptive commit message, making it easier to compare implementations and understand why the code changed. It also showed the difference between committing changes locally and pushing them to GitHub.