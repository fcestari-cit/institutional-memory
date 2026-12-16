# SENTINEL: spoken script (about 2 minutes, ~290 words)

**[0:00 · Slides 1–4]**
Security teams fix an incident, write a postmortem, and forget it. Six months later, the same attacker walks back in, through a fix that quietly stopped working. SENTINEL is an agent that doesn't forget.

**[0:15 · terminal: `python inspect_memory.py`]**
We gave it four old postmortems from a made-up company, Corvid Freight. Nobody told it what to keep. It decided for itself: incidents, attack patterns, playbooks, and a list of bad IPs.

**[0:30 · terminal: the scorecard]**
Then we handed it 36 hours of raw logs. Hidden inside are three real attacks and five harmless things that look suspicious. We ran the same agent twice: once with its memory, once without.

**[0:45 · point at MEMORY row]**
Both versions found all three attacks. Five out of five. But look at this row. With memory it scores seven out of seven. Without, three. Because only the one with memory could say: "This matches incident 021. The region lock policy stopped applying when the build account moved to a new organisation unit." It didn't just find the attack. It told us why the old fix failed.

**[1:30 · Slide 8 / round 3 output]**
Now the hard part. If attackers know an agent has memory, they will try to rewrite it. So we attacked it ourselves. A fake email says "retract that bad IP", and the compromised user asks it to delete their own record. It refused both and flagged them for a human. It also noticed that the account asking was still compromised: the attacker had logged in again that morning. Ten out of ten on our checks.

**[2:00 · Slide 12]**
Every incident makes it better. Next step is a scheduled version that reads the security logs every night, with a human approving anything risky.

---
Notes
- If you are over time, drop the round 4 mention (already left out here) and shorten the 0:15 line.
- Round 3 scored 10/10 on `python eval.py outputs/round3.md`; the 1:30 paragraph reflects the real output.
- If the terminal fails, open the backup slide (slide 13) and read the same numbers from it.
