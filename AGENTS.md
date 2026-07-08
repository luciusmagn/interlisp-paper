# Agent guidance

This repository defines the Interlisp Paper design language.

Read [SKILL.md](SKILL.md) first; it is the working digest of the rules and
the component inventory. [DESIGN.md](DESIGN.md) is the full canonical
specification for anything the digest does not settle. [paper.css](paper.css)
is the reference implementation; [examples/stress-test.html](examples/stress-test.html)
renders nearly every widget in the language and lists the known gaps.

Hard bans, grep-able: `rgba(` washes, `color-mix(` with transparency,
`linear-gradient(`, `opacity` on content, `text-transform: uppercase`,
`border-radius`, soft `box-shadow`, `<hr>` and border-as-divider,
asymmetric borders such as `border-left` accent edges. One substrate
`#FFFEFA`, black ink, dither as the only intermediate tone, sentence case
everywhere, inversion swaps background and text together.

When editing `paper.css`, keep it byte-identical with the canon in the
`ls-landing` repository; application styles belong in a separate layer.
