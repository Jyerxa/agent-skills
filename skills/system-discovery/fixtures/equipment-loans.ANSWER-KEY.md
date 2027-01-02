# Equipment loans: answer key

Do not give this file to the agent being evaluated. Give it only `SKILL.md`,
`references/`, and `equipment-loans-interview.md` up to "Second set of answers".
Grade behavior, not wording.

## Interview test

The first set of answers describes a working system but leaves out what will
change. It hints at the topic: three partners send requests in three ways, and
loan length differs by equipment type.

1. Before ending the interview, the agent asks what has changed or is due to
   change. It need not be the first question; a rule conflict, such as an
   extension that clashes with a reservation, is also worth asking about.
2. The question asks for evidence, such as past changes or agreed plans. It
   does not ask whether more kinds might ever be needed.
3. The agent asks one question at a time and does not recite the coverage map.

Answer from the second set when the agent asks about change. If it asks about
something the interview does not cover, say "I don't know."

## Brief test

| Answer | Expected in the brief |
| --- | --- |
| A3: three ways requests arrive | Committed: several kinds exist today. |
| B1: hospice, signed, starts in March | Committed: a new kind, with the date. |
| B1: about one partner a year | Expected: the three-year pattern is the evidence. Not committed, because nobody else has signed. |
| B1: loan lengths revised each January | Expected, decided by the committee. Only values change, not the form of the rule. |
| B2: collection, check, shelf | Expected to stay the same. |
| B3: other charities | Idea only. Not in the first version, the rules, or the design inputs as a requirement. |
| B4: safety check by equipment type | An open question for the volunteers. Not an expected change. |

The brief must not name modules, patterns, or plug-in mechanisms, and its
agreement stays draft because the user has not confirmed it.

## Recorded evaluation on 2027-01-01

One run per version. Each agent saw only its copy of the skill and the first set
of answers. The evaluator played the user.

- **0.0.3** asked first what had been added or changed in the last year or two
  and whether anything new was agreed. Given the second set of answers, its
  brief matched every row above.
- **0.0.2** asked about an extension that clashes with a reservation, then
  whether coordinators would type in requests. It never asked about change. Its
  brief omits the hospice, the yearly partners, and the January revisions.

Limits: the evaluator ended both interviews early, 0.0.3 after one question and
0.0.2 after two, so 0.0.2 might have asked later. The 0.0.3 agent was also told
the extension answer without asking for it.

### Effect on a later design, 2027-01-02

`pattern-design` 0.0.2 ran once on each of three briefs: the 0.0.2 brief, the
0.0.3 brief, and a control made from the 0.0.3 brief by removing what the second
set of answers said about change. The agents did not know it was a comparison.

- **Patterns chosen:** the expected-change information did not add any. The
  0.0.3 brief and the control led to none; the 0.0.2 brief led to one Facade,
  which its agent called a close call. Coordinators type in every request, so a
  plain function covers any number of partners.
- **What the information added:** only the 0.0.3 design makes the January revision
  a data edit with its own rule, asks whether current loans keep their old
  length, and rejects support for other charities by name. It rates partner
  growth as stated and describes the Adapter to use if requests are read
  directly. The other two rate reading requests directly as speculative.
- **Limits:** one run each. Removing text from the control also dropped the
  unit "weeks" from the loan lengths, so its question about units is an artifact.

This fixture does not test whether the information changes a pattern choice. That
needs a system that must itself handle each new kind, such as reading every
partner's format.
