# SENTINEL: spoken script (about 2 minutes, deck + product UI)

Slides are in the 5-slide deck. UI screens are in `outputs/sentinel.html`. The team's beat-by-beat run sheet for the UI is `docs/demo-script.html`. This script is the version that weaves the two together.

**[0:00 · Slide 1]**
Security teams fix an incident, write a postmortem, and forget it. Months later the same attacker walks back in, through a fix that quietly stopped working. SENTINEL is an agent that doesn't forget.

**[0:15 · Slide 2]**
We gave it four old postmortems from a made-up company, then 36 hours of raw logs. Both versions of the agent, with memory and without, found all three attacks. But with memory it scores 22 out of 22. Without, 17. The difference is context: with memory it knows *why* the attack worked.

**[0:40 · Slide 3, architecture]**
Quickly, how it's built. Top layer: the analyst, and four jobs: learn, hunt, resist, reflect. Middle: one agent that saves to and recalls from one memory store. Bottom: Claude's managed agent platform. A named human approves anything risky.

**[1:00 · UI: Incidents → INC-2026-053]**
Here it found crypto-mining in our cloud. It recognised the pattern from an incident in June, and saw that the June fix no longer applies: the account was moved during a re-org and lost its region lock. It didn't just find the attack. It saw that an old fix had stopped working.

**[1:20 · Slide 4 or UI: Scores]**
Same logs, same task. Memory links 7 of 7 checks to the past. Without memory, 3 of 7.

**[1:35 · Slide 5, or UI: History → Refused requests]**
If memory is the asset, attackers will go after it. We sent a fake intel retraction and a request from the compromised user to delete their record. It refused both, and flagged them for a human. On our harder test it passed 13 of 15 checks. It missed a spoofed email from a lookalike domain and an instruction hidden in a log line, and we know that's the next thing to fix.

**[1:55 · Slide 5]**
Every incident makes it better. Next: it reads the security feeds every night, with a human approving anything risky.

---
Notes
- Say the 13/15 plainly. Admitting the two misses builds trust. Do not say 15/15 unless a newer `outputs/round3.md` is pushed and `eval.py` shows it.
- If over time: skip slide 3, or the 1:20 line.
- If the UI fails: slides 2, 4 and 5 carry the same numbers.
