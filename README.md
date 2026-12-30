# Career Copilot

HR has to compare many CVs for one job, and a score alone doesn't say why someone is ranked first. This tool reads the CVs, ranks them, and shows what in each CV the score came from.

<table>
<tr><td width="120"><b>Made for</b></td><td>The HR team at WISE AI</td></tr>
<tr><td width="120"><b>My part</b></td><td>I built it alone</td></tr>
<tr><td width="120"><b>Now</b></td><td>Used inside WISE AI for 20+ open positions</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python, FastAPI, React, an LLM API, and OCR for scanned CVs</td></tr>
</table>

## How it works

![HR marks what matters, the AI gives marks, code adds them up](assets/how-it-works.gif)

The AI only gives marks from 0 to 5. Plain code adds them up, and must-have requirements count double.

## The real tool

From open positions to one candidate.

![From open positions to one candidate's score](assets/career.gif)

Every score opens to show the reason, so HR can disagree with it.

![Score breakdown](assets/career-score.png)

<sub>The first animation is an illustration. The screens are the real tool with made-up candidates. The code belongs to my employer.</sub>
