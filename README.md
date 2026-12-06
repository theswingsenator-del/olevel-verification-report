# Automated O'Level Results Verification System: Report and Presentation

Final-year project documents for the **Design and Implementation of an Automated O'Level Results Verification System for University Admissions: A Case Study of the University of Ibadan Admissions Office**.

Author: Oladele Emmanuel Biodun, Department of Computer Science, University of Ibadan.

## Contents

| File | What it is |
| --- | --- |
| [Final Year Project Report.docx](Final%20Year%20Project%20Report.docx) | The full project report: five chapters, references and appendices |
| [Final Year Presentation.pptx](Final%20Year%20Presentation.pptx) | The defense presentation |

## What the project does

At the University of Ibadan, O'Level (WAEC/NECO) result verification during admissions screening is done by hand, one candidate at a time. The system replaces that with a web platform that:

- verifies a candidate's exam token once, with a database-level guard against redeeming the same token twice
- checks the verified subjects and grades against the O'Level requirements of the candidate's chosen course
- gives officers and supervisors role-based dashboards, flagging and decisions, with an audit trail

## Report structure

1. **Introduction**: background, problem statement, aim and objectives, scope, definition of terms
2. **Literature Review**: credential fraud, role-based access control, token authentication, concurrency, related systems
3. **Methodology**: iterative development, requirements, system design (architecture, ER, use case and sequence diagrams), implementation phases, testing
4. **System Implementation and Results**: candidate, officer and supervisor screens, results against the objectives, limitations
5. **Summary, Conclusion and Recommendations**

## Related

- Source code: [verify_olevel](https://github.com/theswingsenator-del/verify_olevel)
- Live demo: [verify-olevel.vercel.app](https://verify-olevel.vercel.app)
