---
amsthm:
  plain: [Theorem, Bare]
  name_to_text: {Bare: "\\ "}
  styles:
    loud:
      bodyfont: [bold, smallcaps]
      environments: [Shout]
    all:
      bodyfont: [italic, bold]
      environments: [Both]
---

::: {#a .Theorem}
[see *really* **very** [so]{.smallcaps} @a, *p.* **3** and \ref{a}] and @a [*x **y** z*].
:::

::: {#s .Shout}
[see *really* **very** [so]{.smallcaps} @a, *p.* **3**], [-@a], \ref{a}, \eqref{a}
and [see **bold *both* bold** @s], or [also *this* @knuth].
:::

::: {#b .Both}
**Bold *and [see *this* @a]* here**, *[-@s, **p.** 2]*, @s [*q*].
:::

::: {#e .Bare}
An environment named by a space.
:::

See @e, [@e] and [-@e].

::: proof
[Of [see *the* **first** @a, p. *2*], after @s [*ibid.*]]{.info} Obvious.
:::
