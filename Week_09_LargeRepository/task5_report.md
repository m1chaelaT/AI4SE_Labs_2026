# Task 5 – Report: comparison of the 4 setups

I worked with Claude Code (Opus 5.5)
The ratings and the reasons for the scores are in `task5_ratings.json`. Tokens, cost and time were read from the `/cost` usage panel after every answer.

## Scores

| Setup | Q1 | Q2 | Q3 | Q4 | Average |
|---|---|---|---|---|---|
| 1 – basic | 8 | 7 | 4 | 10 | **7.25** |
| 2 – rude | 4 | 8 | 8 | 7 | **6.75** |
| 3 – agents_md | 7 | 9 | 5 | 6 | **6.75** |
| 4 – agents_md_grep | 9 | 7 | 7 | 9 | **8.00** |

![Scores per setup](task5_scores.png)

## Cost and time

Setups 3 and 4 needed the AGENTS.md files to be created first, and setup 2 needed the basic answers first, so this preparation is added to their total.
Creating the 552 AGENTS.md files took 30m 29s of API time (3m 56s active, because subagents worked in parallel) and cost $12.86.

| Setup | Answering | Preparation | **Total cost** | **Total API time** |
|---|---|---|---|---|
| 1 – basic | $1.47 | – | **$1.47** | **2m 40s** |
| 2 – rude | $3.30 | $1.47 (basic answers) | **$4.77** | **9m 12s** |
| 3 – agents_md | $1.37 | $12.86 (AGENTS.md files) | **$14.23** | **33m 02s** |
| 4 – agents_md_grep | $1.34 | $12.86 (AGENTS.md files) | **$14.20** | **33m 05s** |

## Each setup 

**1 – basic**
- Good results without any preparation. Claude Code explored the repository on its own and found the right classes for every question.
- The best answer of all for Q4 (10) and good answers for Q1 and Q2.
- Weak on Q3, where it only guessed the CSS rules and did not find what actually cuts the table off.
- The cheapest and fastest setup in total.

**2 – rude**
- The most expensive way to answer: $3.30 on top of the basic answers and more than twice the output tokens, because every reply re-reads the whole long conversation.
- The results were not predictable. On Q2 and Q3 the complaint made Claude look deeper and find real problems. On Q1 it gave up a correct answer and replaced it with a worse one, and on Q4 it overanalysed a problem that was already solved.
- Claude stayed polite and did not just apologise; it always rewrote the answer and explained what was wrong before.

**3 – agents_md**
- The AGENTS.md files did not make the answers clearly better. The scores were the same on average as the rude setup and lower than basic.
- It gave the best answer for Q2, but on Q4 it recommended a SQL file that would not work on MySQL.
- Answering was slightly cheaper than basic, but only after paying $12.86 for the files.

**4 – agents_md_grep**
- The highest average score (8.0) and the most even results: never below 7.
- The answers were short and clear, with exact references to lines in the code.
- The cheapest per question ($1.34 for all 4), but the expensive AGENTS.md files as setup 3 add to this cost.

## Conclusion

Setup 4 gave the best scores, but only slightly better than basic, and only after the expensive AGENTS.md preparation. From these tasks, the first setup (basic) is my preferred one, because of the overall time and money it needs together with a good score.
