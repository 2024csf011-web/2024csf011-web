# Amanullah Mukhtiar

**Full-stack developer · Node.js, Express, MySQL & JavaScript**

I build web portals where people submit requests, staff manage cases and both sides can track progress. I also build multilingual assistants that help people turn a question into a draft they can review.

[**Discuss a project on LinkedIn**](https://www.linkedin.com/in/amanullah-surbana-488597322/) · [Explore my code](https://github.com/2024csf011-web/SLRAIMS) · [Published tools](https://www.agensi.io/creators/amanullah-mukhtiar)

## Featured work · SLRAIMS

**A student support portal with three dashboards and guidance in English, Urdu and Roman Urdu.**

A student notices an incorrect attendance record. They can ask for help in Roman Urdu, turn the same conversation into an editable correction request and decide whether to submit it. Once submitted, the student can follow the case while officers and administrators work from their own dashboards.

[**Open the demo**](https://slraims-production.up.railway.app) · [View screenshots without signing in](https://github.com/2024csf011-web/SLRAIMS#try-the-assistant) · [Read the setup guide](https://github.com/2024csf011-web/SLRAIMS#run-locally)

### Engineering decisions

| Design question | Implementation |
| --- | --- |
| How can students see only their own records? | The [complaint lookup](https://github.com/2024csf011-web/SLRAIMS/blob/main/routes/complaints.js#L315-L356) checks both the case ID and the authenticated student's ID. |
| What happens when the AI service is unavailable? | The [assistant](https://github.com/2024csf011-web/SLRAIMS/blob/main/routes/slr-guide.cjs) can fall back to predefined guidance. The student controls submission. |
| How can users keep a record of a request? | [Express routes](https://github.com/2024csf011-web/SLRAIMS/blob/main/routes/advanced.js) serve case history, notifications and downloadable PDF receipts. |

## Published tools

- [**Student Rights Assistant**](https://www.agensi.io/skills/slraims-student-rights-assistant) turns an academic issue into a draft and a checklist of supporting evidence.
- [**Semester Planner**](https://www.agensi.io/skills/slraims-semester-planner-attendance-exam-calculator) calculates attendance and exam targets. An optional Python checker uses exact fractions to avoid rounding too early.

<details>
<summary>Why the planner gives two answers to one attendance question</summary>

A student has attended 17 of 24 classes, with eight left. Four consecutive classes bring them to 21/28, or 75%. But the term ends at 32 classes. To finish at 75%, they need 24 attendances in total, so they must attend **seven of the remaining eight**. The planner separates the first day they reach their goal from the result at the end of term.

</details>

## Working together

I’m a Computer Science student at Multan University of Science and Technology, Pakistan. I’m interested in remote development projects and opportunities with software teams, particularly work on customer portals, REST APIs and multilingual interfaces.

[**Message me on LinkedIn**](https://www.linkedin.com/in/amanullah-surbana-488597322/) with the workflow you want to improve, who uses it and where they get stuck.
