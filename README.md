# Career Copilot

## What is it?

When a job opens, HR may have to compare many CVs. A score alone does not help much, because it does not say why one person is ranked above another.

This tool reads the CVs, ranks them for the role, and shows the reason behind every mark. HR makes the decision. It is made for the HR team at WISE AI, and has been used for 20+ open positions.

## What I built

I built it alone. The picture shows the steps in order.

![Nine steps, from the role to HR deciding who to talk to](assets/overview.png)

| Part | What I did |
|:--|:--|
| **Describing the role** | Built a short form where HR marks what matters most |
| **Reading and marking the CV** | Built the step where AI reads a CV and marks each point from 0 to 5 |
| **Adding up the score** | Moved the scoring out of the AI and into plain code |
| **Comparing the candidates** | Built the ranked list, where every score opens to show its reason |

This is the real tool, with made-up candidates:

![From open positions to one candidate's score](assets/career.gif)

## Describing the role

A free-text job ad is hard to score against, so HR fills in a short form instead.

<table>
<tr><td width="120"><b>What I did</b></td><td>Designed and built the form.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>React, FastAPI</td></tr>
<tr><td width="120"><b>Result</b></td><td>HR says what matters in words, not in percentages</td></tr>
</table>

### How I did it

HR lists the qualifications and the work to be done, and marks which ones are a must have.

<p><img src="assets/role.gif" width="720" alt="HR marks two points as must have"></p>

## Reading and marking the CV

CVs come in every layout, and some are only scans.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the reading, the marking and the instructions for the AI.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python, an LLM API, OCR</td></tr>
<tr><td width="120"><b>Result</b></td><td>Every mark comes with the proof found in the CV</td></tr>
</table>

### How I did it

A normal PDF is read directly, and a scanned page goes through OCR. The AI then reads the whole CV, looks for proof of each point, and gives it a mark from 0 to 5. It has to write down the proof before it gives the mark.

<p><img src="assets/marks.gif" width="720" alt="Proof is found in the CV and each point gets a mark"></p>

## Adding up the score

An AI model can give a different total each time, so it does not do the sum.

<table>
<tr><td width="120"><b>What I did</b></td><td>Wrote the scoring in code.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python</td></tr>
<tr><td width="120"><b>Result</b></td><td>30% qualifications, 30% responsibilities, 40% what HR said matters most</td></tr>
</table>

### How I did it

Must-haves count double, and extras can add up to 5 points. The same marks always give the same score.

<p><img src="assets/add-up.gif" width="720" alt="Marks are added up to a score of 91"></p>

## Comparing the candidates

The list is a starting point, and HR can disagree with it.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the ranked list and the page for each candidate.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>React</td></tr>
<tr><td width="120"><b>Result</b></td><td>HR can open any score and see why it was given</td></tr>
</table>

### How I did it

**1. Rank.** The candidates for a role are listed by score, with one line on what stands out.

<p><img src="assets/rank.gif" width="720" alt="Three candidates in order of score"></p>

**2. Show the reason.** Each part of the score opens to show the mark and the proof. This is the real tool:

<p><img src="assets/career-score.png" width="720" alt="Score breakdown in the real tool"></p>

## How it runs

![HR opens the tool from the portal, CVs wait in a queue, AI marks them and code adds up the score](assets/how-it-runs.png)

<sub>The animations are illustrations, and the screens are the real tool with made-up candidates. The code belongs to my employer.</sub>
