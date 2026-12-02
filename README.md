# Samuel Kim | Inside a math tutoring session

When a student gets a problem right, I want to know which part they can do again on their own. At College Bound Academy, that question shaped how I taught math through AP Calculus. It also shapes NJStudents, an iPad workspace for handwritten math, and the practice banks I design for tutors.

**[Open the Real Numbers bank used on the iPad · 327 problems (PDF)](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@4a2fafc/assets/real-numbers.pdf)**

**[Open the expanded Mathematical Induction bank · Section 9.4, 124 problems (PDF)](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@4a2fafc/assets/mathematical-induction.pdf)**

## What a student does on the iPad

![Exercise 33 in NJStudents. The writing canvas shows two circles with their overlap shaded. A sample hint beside it asks the student to check a point in both circles.](assets/ipad-workspace.png)

*Real Numbers, exercise 33(a). The student’s page stays visible beside the feedback. This simulator screenshot uses a staged drawing and the built-in sample hint.*

**Choose the problem.** I start with #33(a) when I want to see what “both” means to a student. They tap the exercise number in the PDF and sketch on its own Apple Pencil canvas. If they shade two entire circles, I can point to a spot outside the overlap and ask, “Which groups does someone standing here belong to?” Their explanation tells me whether to revisit the word *both* or move on to counting.

**Ask about a step.** A student can underline a question three times or tap **Ask AI**. In live mode, the tutor can ask for clarification, identify where the work first goes wrong, or offer a worked explanation. The student can return to the same exercise later with the drawing and feedback intact.

**Check what transfers.** After coaching, the app can offer a fresh question on its own writing page. A correct independent check can mark the exercise solved. I can review the original work, the help shown, and the follow-up attempt together. For the next lesson, I might choose #45, which turns an overlap into a headcount, or #49, which asks why subtracting the overlap counts everyone exactly once.

| Choose an exercise in the bank | Try a fresh question on a separate page |
| --- | --- |
| [![The assignment PDF showing tappable problem numbers and the diagrams for exercise 33.](assets/ipad-assignment.png)](assets/ipad-assignment.png) | [![The independent check asks the student to place two people in a Venn diagram and explain their reasoning.](assets/ipad-independent-check.png)](assets/ipad-independent-check.png) |

*Two more views from the iPad simulator. The independent-check screen uses a staged question. Select either image to enlarge it.*

## How I choose the next problem

The second PDF is a separate, printable bank for **mathematical induction**. A student can do every line of algebra in a proof and still assume the very thing they need to prove. While planning the section, I set aside the algebra and asked, *Given one true case and a rule for moving forward, which other cases can the student actually guarantee?* That led to the arrow drawing on the first page. [Browse the full Section 9.4 bank (PDF)](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@4a2fafc/assets/mathematical-induction.pdf)

![Printed exercise 4. Node 1 is filled. Arrows join 1 to 2 to 3 and, separately, 4 to 5 to 6. The student is asked which nodes must be true and how to connect the chains.](assets/induction-problem-4.png)

| What I’d assign | What the student gets to decide | What I’d listen for |
| --- | --- | --- |
| **#4 · Read and repair a diagram** ([p. 1](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@4a2fafc/assets/mathematical-induction.pdf#page=1)) | Starting at the filled dot, trace what follows and add one arrow that guarantees all six cases. | “I can reach 1, 2, and 3. If I connect 3 to 4, I can continue to 6.” I’d also accept 1 → 4. That answer shows the student understands why the connection works. |
| **#5 · Retry without the picture** ([p. 1](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@4a2fafc/assets/mathematical-induction.pdf#page=1)) | Start at 7 and move one place at a time. Explain how to reach any later integer, then remove the link out of 10. | The chain still reaches 10. If a student says “11 is false,” I ask, “Could 11 be true for some other reason?” Recognizing that 11 is *undecided* is the distinction I want before moving on. |
| **#101 · Change the rule in mixed practice** ([p. 4](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@4a2fafc/assets/mathematical-induction.pdf#page=4)) | A report certifies 5 and permits jumps of two. Identify every guaranteed case and the smallest extra start needed. The student chooses how to justify the answer. | Starting at 5 reaches 5, 7, 9, … . Adding 6 starts the even chain. “The next number is 7” alone tells me too little. Explaining why a start at 8 leaves 6 uncovered shows why the chosen start matters. |
| **#120 ★ · Let the student investigate** ([p. 5](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@4a2fafc/assets/mathematical-induction.pdf#page=5)) | Choose a jump length of at least two, draw the chains, then prove which starts suffice for any jump length. | I leave the choice of jump and representation to the student. For jumps of three, they might discover three chains. The general argument must explain why each of the first *h* positions needs its own start and how repeated jumps of *h* reach the rest. |

I would reserve #101 for a later session and give it without the earlier diagrams in view. That way the student has to decide how to represent the new rule. If they are still working out where a chain stops, #5 is a better use of the next five minutes. The starred investigation is there for the student who starts asking what happens with bigger jumps.

### How an exercise earns its place

The section plan separates reading a diagram, repairing an argument, and designing a rule. Those are decisions a student can learn at different times. Practice is useful when I can name the decision I want to see again. A change of starting number gives the student a fresh attempt. A change in jump size asks them to recognize a different set of reachable numbers.

The design process includes an independent solve and a review from the printed student pages. One question for the reviewer is, “Could a student give the expected answer and still hold the misconception?” In #4 a student could fill the visible gap by eye. Their explanation in #5 and their choice of a second start in #101 give me better evidence. The 124 problems and six pages reflect the needs of this induction section. I’d assign a few at a time.

<details>
<summary>A printable starting point for a younger student</summary>

A club has 30 students. Eighteen play chess, 13 play tennis, and five do both. When a student says “31,” I ask them to pick one person who does both and show where that person appears in the sum. Placing five in the overlap leaves 13 in chess only and eight in tennis only. Now the student can count 26 club members who play at least one and four who play neither. [Open the one-page student practice sheet (PDF)](https://cdn.jsdelivr.net/gh/sqkim25/math-teaching-portfolio@main/assets/counting-once.pdf)

**Teacher key for the sheet.** In #1, shade the overlap. In #2, the three inside regions hold 12, five, and six students, so 23 chose at least one and five chose neither. In #3, the workshops recorded 36 attendances among 28 people, so eight attended both.

</details>

The NJStudents iPad workspace builds on Adam Probolsky’s open-source handwriting app. [Scrbbl](https://github.com/AdamProbolsky/scrbbl)
