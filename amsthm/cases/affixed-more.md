---
amsthm:
  plain: [Theorem*, Lemma]
---

::: {#u .Theorem}
Unnumbered.
:::

::: {#a .Lemma}
Numbered.
:::

[see @u] has a prefix and names an unnumbered environment: one warning.
[-@a, p. 2] is the number with its suffix; @A [p. 3] is no environment;
[see @knuth] is not ours; \ref{a} and [-@a] are as before.

In the sentence: @a [@a; -@a], @a [see -@a] and @a [p. 3; @a].
Without names: [see -@a; cf. -@a, p. 1], and in the sentence -@a.
A bare -@a keeps no space before its locator: -@a [p. 3] and -@a [p. 3; @a].
Mixed: @knuth [@a] and [see @a; also @knuth].

::: Lemma
In an italic body, @a [p. 3] and [@a, p. 3].
:::
