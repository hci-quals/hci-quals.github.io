---
id: jones-2026
citation: "Jones, Wu and Agrawala, “Co-DSL: Human-LLM Co-design of Reusable Spatial Concepts for Layout Generation,” 2026"
authors: "Jones, Wu and Agrawala"
title: "Co-DSL: Human-LLM Co-design of Reusable Spatial Concepts for Layout Generation"
venue: "arXiv"
year: 2026
tag: Modern
url: "https://arxiv.org/abs/2610.15290"
urlKind: arxiv
doi: null
articleId: delegation-versus-control-agents-and-mixed-initiative
session: 4
sessionTheme: Augmenting intellect at work today
sessionDate: 2026-12-03
kind: instantiation
ideaIds: [augmentation]
sources:
  - granola-raw-transcript-not_djvysln2sslyf5
  - granola-summary
  - shared-google-doc-session-4-human-notes
---

## Main idea

A person and an LLM co-define a library of shared concepts — a DSL of common primitives — before generating a scene (or otherwise asking the model to produce what is wanted). The library is a scaffold for the model: it narrows the space of possibilities and supplies common ground.

## What is the paper trying to do?

Give human and model an explicit, shared vocabulary for layout or scene generation, so generation proceeds in terms of concepts both parties have already agreed on, rather than from an unconstrained natural-language request alone.

## What kind of contribution is it?

A recent system paper in a larger line of work on DSL and concept-library co-design, not yet published and expected as a SIGGRAPH submission from Agrawala's group. The underlying idea is described as simple, even if the paper is dated 2026.

## Why does it matter?

In open-ended tasks such as making a 3D scene, a request can be descriptive but not visually checkable in advance; it may not be verifiable, and one may not know what the final product will be. Building common ground — a shared library — is one way to help the model improve or guess at what is wanted. The cost is expressivity: one does not get the full range of the training data, and the scenes may be less creative.

The move is also a recasting of augmentation: finding a shared language between human and machine, rather than automation in which humans do not participate in the language at all. The human communicates in a language the machine can understand and then can do things with. In Engelbart the language was a programming language; here it is more flexible, because the LLM helps with parsing. Concept names are semantic — "double sofa with TV," "circular table layout" — so neither party needs to know the implementation, only that the concept exists. The important part is that it exists as a well-defined concept for the language model as well. Language models and humans already share concepts in some sense, but often one can only guess at what is shared. Building a scene or a program together yields an explicit representation: this *is* circular table layout; the model has that specific concept, and can then use it as it will.

## Hot takes / discussion

The pattern is compared to Bush and Engelbart demos in which a researcher finds a pattern, gives it a name, and then uses that name to filter or act; this work takes the same move into generation. Verification, taken up more fully with the related application-scaffolding paper, is in this case largely a visual check — the concept library is "table with eight chairs."
