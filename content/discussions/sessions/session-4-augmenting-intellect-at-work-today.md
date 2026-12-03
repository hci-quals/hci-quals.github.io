---
session: 4
theme: Augmenting intellect at work today
date: 2026-12-03
idea: augmentation
readings:
  ideas: [engelbart-1962, endsley-1995]
  instantiationsDiscussed: [yao-2023, jones-2026, carter-2017, meng-2025]
  instantiationsInYamlNotDiscussed: [tankelevitch-2024, satyanarayan-2024]
sources:
  - granola-raw-transcript-not_djvysln2sslyf5
  - granola-summary
  - shared-google-doc-session-4
---

# Session 4: Augmenting intellect at work today

The meeting kept the established format: the two idea papers first, then the implementation readings. It opened with Engelbart (1962), then Endsley (1995), then moved through ReAct (Yao et al., 2023), Co-DSL (Jones, Wu, and Agrawala, 2026), Carter and Nielsen (2017), and Meng and Jackson (2025). Tankelevitch et al. (2024) is listed among this session's instantiations on the site and in the shared doc, but was skipped unread. Satyanarayan and Jones (2024), listed as an optional implementation reading in the doc and as a session instantiation on the site, was not discussed. Meng and Jackson was discussed as a sibling of Co-DSL but was not previously a session instantiation (or a reading) on the site.

This session was treated as the close of the first stretch of the series: the history of augmentation (Bush through Engelbart) through modern instantiations. The format was judged a good one. The next meeting turns to Models of Behavior, with Marr to be assigned as a reading for its influence; Sensemaking follows. The next meeting is also the last of the calendar year, with the series resuming in the new year.

## Cross-reading synthesis

Engelbart supplies the session's constructive picture of augmentation: small changes to primitive operations compound into large gains in intellect; humans are already augmented; tools and the capabilities people bring have to be designed together; tools for thought can be used to build better tools for thought; and a personalized language — macros, new words — is part of how new thoughts become possible. The design advice is to revisit primitives rather than only build flashy things on the ones already in use, and, in a related methodological view, to start from a very expressive system, watch the abstractions users actually form, and only then simplify.

Endsley supplies a three-level descriptive account of situation awareness — perception, comprehension, projection — aimed at high-stakes, rapidly changing environments. It is the session's sharper encounter with the limits of framework-building: vague, cheap as theory, and not very actionable. It is most informative when the decision procedure is simple but the information is fast and overwhelming, a situation increasingly handled by machines, at which point the interesting residue is creativity and decision-making, which the framework leaves out. An unresolved gap is how reflection or simulated action trajectories feed back into decisions.

The implementation readings are used to recast augmentation as *finding a shared language* between human and machine, rather than as removing the human from the loop. ReAct's contribution to that recasting is modest: models do better when they both reason and act, and chain-of-thought traces can be a common ground a person can edit, even if that status is no longer taken for granted. Co-DSL and Meng and Jackson make the shared-language claim concrete as an explicit concept library — a DSL of named, well-defined concepts ("circular table layout," "double sofa with TV") that both parties can use without knowing the implementation. In Engelbart the corresponding language was a programming language; here an LLM makes the language more flexible. The cost is a narrower, less freely creative space; the gain is predictability, verifiability, and a concept one is not merely guessing is shared. Carter and Nielsen supply the same idea in a semantic space: operationalize a concept so it does something visible, stay close to human intent, let the machine travel the long way, and use interpolation between known examples as a precise, checkable vocabulary (whether that check is prediction or recognition of a midpoint).

Verification is the thread that distinguishes the two concept-library papers. Scene generation can rely on a visual check; application scaffolding has to validate that action sequences reach the right states. In both cases the point of the library is to have confirmed that human and machine are on the same page for a particular concept, especially when that concept was specified in natural language rather than in a precise program.

A further continuity is drawn back to Bush and Engelbart: naming a pattern so that it can be reused, now extended into generation.

## Open questions carried forward

- Where in a situation-awareness framework does reflection, or the simulation of action trajectories, feed back into the decisions people make?
- When machines take over fast, high-volume information management, what remains for a theory of situation awareness to say about creativity and complex decision-making?
- How should a shared concept be verified — especially a naturally specified one — so that human and machine are actually on the same page? How does that verification differ when the check is visual (a scene) versus a validated action sequence (an application)?
- What is the right order of work on primitives: design them carefully in advance, or start from a highly expressive system and simplify after seeing the abstractions users invent?
- Does interpolating in a semantic space give a predictive vocabulary, or mainly a way to recognize whether a midpoint belongs?
