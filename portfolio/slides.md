<!--
  Karla's Dec 8 deck: 7 slides for 5 minutes. Press S for speaker notes and a timer.
-->

# Westgate Teams

Production & payroll automation for housekeeping teams

Karla · Rollins College DTAC · Data Analytics with AI

Note:
20 seconds: Hi, I'm Karla. I built an agent that checks each day's housekeeping production and prepares payroll, with a person deciding anything unusual.

---

## The problem

- 24 years of handwritten production sheets
- Payroll added up by hand, every week
- Hard-to-read names and mistakes that reach payroll

Note:
40 seconds: Our supervisors write each team's work on paper. Names are hard to read, and errors end up in payroll. It takes hours every week.

---

## What I built

[[pipeline]]

Rules do the routine work. **A person** reviews anything unusual.

Note:
45 seconds: Walk the boxes left to right. Batches arrive, get logged and stored as they came, names are masked, entries are checked and loaded, and the z-score decides whether a person needs to look.

---

## Live demo

TODO the app's address

Note:
75 seconds: Open the app. Show a batch arriving, one held, and me releasing it.

---

## The statistic decides

$$z = \frac{x - \bar{x}}{s}$$

TODO the real values: "x = …, mean …, s …, so z = … > 3: held for review"

Note:
40 seconds: z says how far today is from this team's normal. Above 3, a person looks before payroll.

---

## Results

<div class="metrics">
  <div><strong>TODO</strong><span>batches processed</span></div>
  <div><strong>TODO</strong><span>held for review</span></div>
  <div><strong>TODO</strong><span>gold-set score</span></div>
</div>

Note:
40 seconds: the three numbers and where each comes from.

---

## What I learned

- Build the essential features first, one stage at a time
- TODO lesson two

github.com/Rollins-College-DTAC/Karla-Project

Note:
20 seconds: Thank you. Happy to take questions.
