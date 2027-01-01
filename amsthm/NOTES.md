# amsthm

ickc/pandoc-amsthm's `amsthm.lua`, the largest filter of round 1 (1,389
lines at v4.0.0): amsthm's theorem and proof environments, declared in
the metadata by style (`plain`, `definition`, `remark`, and styles of
one's own), with counters shared (`Theorem: [Lemma]`) or within LaTeX's
sectioning units (`parent_counter`), written as divs of their class. In
LaTeX and beamer, amsthm's own: `\newtheorem`s and `\newtheoremstyle`s in
`header-includes`, `\begin{...}...\end{...}` around the div's blocks, and
`\ref` for the number in a citation of an environment. In any other
format the filter numbers as amsthm would (sections counted as LaTeX
counts them, which needs the writer's options), sets the heading
(`Theorem 1 (note).`) and the body in the style's fonts, holding nested
environments out of them, ends a proof with a symbol (or puts it at
`\qedhere`), and makes the numbers in citations links; HTML gets a little
CSS. Two top-down passes, sharing their state as Lua's upvalues. The
owner's own filter: its behaviour questions are answered from its README,
its design notes, and its own tests, which are among the cases here.

**The version mirrored** is the release v4.0.0 (`upstream/ORIGIN`). The
filter, and every port, is pure: it calls no reader and reads no file or
variable but the writer's options.

## References

A citation whose keys are all environments' identifiers is written as
text, each part with the meaning it has for a paper (`cite_text`):

| written | prints | LaTeX gets |
|---|---|---|
| `@a` | Theorem 1 | `Theorem~\ref{a}` |
| `[@a]` | (Theorem 1) | `(Theorem~\ref{a})` |
| `[-@a]` | 1 | `\ref{a}` |
| `[see @a, p. 2]` | (see Theorem 1, p. 2) | |
| `[@a; @b]` | (Theorem 1; Theorem 2) | |
| `[-@a; -@b]` | 1, 2 | |
| `@a [p. 3]` | Theorem 1 (p. 3) | |

The name is the environment's (none: the number alone); outside LaTeX the
number is a link. `\ref{a}` and `\eqref{a}` in raw TeX stay in LaTeX and
are the number, in parentheses for `\eqref`, elsewhere. Warnings, once per
id: a reference to an unnumbered environment (left unresolved outside
LaTeX), and `@A` where only `a` is an environment (v3's way to ask for the
name); and one for each citation that mixes environments with other keys,
which is left to citeproc.

In a body set in a font, every citation and `\ref` is put in that font
whole (`\eqref` only in bold, being upright): what the walk that sets the
font did to a citation's prefix and suffix is undone first, by toggling
again for emphasis, by unwrapping for bold and small capitals (whose
unwrapping takes the author's own of that kind too).

## The note

- **A span with class `info` that is the first inline of the div's first
  block, a `Para` or `Plain`** (`[Lagrange]{.info} The order of...`), as
  pandoc has read it with the document: its content is the note, the span
  goes with one `Space` or `SoftBreak` after it, and the paragraph too if
  nothing is left (a note in a paragraph of its own before a list or a
  display: the heading then takes a paragraph of its own). The span's
  identifier, other classes and attributes are dropped (`.smallcaps` shows
  because pandoc's reader makes a `SmallCaps` inside the span). A span with
  class `info` anywhere else, or first in a heading, is an ordinary span.
  A blank span (empty, or only spaces and line breaks: `[ ]{.info}`) is
  no note, and goes all the same (cases `note-span`, `note-edges`).
- **Else, or after a blank span, the `info` attribute, as plain text**,
  the spaces at its ends dropped (Lua's `%s`), then `pandoc.Inlines`: its
  words, single `Space`s, a `SoftBreak` for a newline; none when nothing
  is left. Markup in it is shown as typed, with one warning a
  document (the first such note, and the porting guide), where "markup" is
  any character but ASCII letters and digits, Lua's spaces, anything not
  ASCII, and `,.;:!?()/-` (`note-attribute`, `note-text`).
- **Both**: the span, with a warning naming the attribute; the markup
  test is then not made. A blank span and the attribute: the attribute,
  with no warning (`note-both`, `note-attribute`).
- Where the note goes is v3's: in parentheses in a theorem's heading, in
  the note font; a proof's whole heading, in italics but its references;
  LaTeX's `\begin{Theorem}[note]`, braced where it holds math, a
  citation, an image or raw TeX. The note is taken before the body is set
  in its font, and in LaTeX in the second pass (each pass takes it where
  the original does, so the one warning names the same note).

## The writer's options

The original reads `PANDOC_WRITER_OPTIONS`: `number_sections` (-N),
`top_level_division`, `number_offset`, and the variable `secnumdepth`;
without -N it numbers theorems within sections as LaTeX does then, from
0. pandoc gives a Lua filter these, and a JSON filter none (checked:
pandoc 3.14 passes `PANDOC_READER_OPTIONS` and `PANDOC_VERSION` only).
libpandoc (1.10 and later) gives them to every filter it runs, as
`$PANDOC_WRITER_OPTIONS` for a JSON filter and a script and the
conversion's `writer_options` for one in process: Lua's values under
pandoc's JSON keys (`number-sections`, `top-level-division` as
`top-level-chapter`, `number-offset`, `variables.secnumdepth`). The ports
read the conversion's `options` (defaults-file keys, where a host running
them in process knows them) and else its `writer_options`, the prefix
`top-level-` dropped as the original drops it: so the same in every host
and as a JSON filter run by libpandoc, Rust's included.

The original's tests run with them, so `run.py` has a case's options
(`NAME.opts`, `GAPS.md` 38): the original runs with them (`pandoc -d`);
`run.py test` runs every port with `$PANDOC_WRITER_OPTIONS` as libpandoc
sets it for those options, and the Python, TypeScript and Julia ports in
process with them in `ctx.conversion.options` too; `run.py host` runs
them through the hosts themselves, with the options as a defaults file.
All the same; the `cargo test` in the Rust port runs the cases with the
conversion's `options` in process.

## The original's behaviour, kept

- **Metadata, as Lua reads it**: `amsthm` not a map (empty, a list)
  defines only the proof (`config-empty`, `config-list`); a style's
  entries one value or a list, an entry a name or a map of a name to the
  names sharing its counter, its keys in order (`map-order`), a value a
  list of names or one value's text (a map's text, `Prop: {a: b}` sharing
  with `b`: `theorems`); a key of that map, of `name_to_text` and of
  `parent_counter` drops a backslash before ASCII punctuation, as markdown
  does in a value (`Claim\*` as a key is `Claim*`: `escaped-keys`,
  `escaped-more`, `theorems`); `name_to_text` a map, anything else
  ignored, with a warning unless its text is empty (`name_to_text:`, null,
  `""`, and so `[]` too: `name-to-text-*`, `meta-shapes`, `config-lists`,
  whose list warns);
  `parent_counter` a map, or any value's text (`[chapter]` is `chapter`,
  `true` unsupported: `config-lists`, `config-text`); `counter_depth`
  Lua's `tonumber` of its text (`"1.5"`, `"0"`, `abc`, `false`:
  `counter-depth*`); `css` off for the text `false` only (`css: no`
  keeps it); `swapnumbers` on for the text `true`; `qed_symbol`, when it
  is inlines or text, the text of its math, raw TeX and words, joined by
  spaces (`qed-symbol*`), anything else (a map, a list, a boolean,
  blocks) ignored with a warning, keeping `\Box`.
- **Styles**: a user's style named as an option or `proof` is warned
  about and left out, as is one not a map; one named `plain` replaces the
  built-in one (and is a `\newtheoremstyle{plain}` in LaTeX); an unknown
  font is warned about; `headpunct: ""` is an empty `Str`
  (`styles-more`, the repository's `styles`, `styles-bad`).
- **Environments**: a trailing `*` unnumbered; a name with spaces a class
  with underscores (`A B` and `A_B` are both `A_B`: the later wins); a
  user's environment named `proof` is a `\newtheorem{proof}` in LaTeX but
  the proof everywhere else, as the proof is added last (`theorems`); a
  div of two environments' classes is left alone with a warning
  (`duplicate-class`, `bodies`); a name listed under an unnumbered one
  (`Aside*: [Remark]`) is numbered on its own, within its own
  `parent_counter` if it has one, with a warning
  (`unnumbered-shared`, `unnumbered-more`); an empty name for the proof
  is none: "Proof", and no `\proofname` in LaTeX (`proof-name-empty`,
  `theorems`).
- **Bodies**: the heading goes into a first paragraph or plain text, else
  a paragraph of its own (a heading keeps its own line); a proof's symbol
  onto a last one, likewise (`heading-edge`, `heading-more`, `bodies`);
  the body font is each `Str` wrapped, emphasis in italics undone, bold in
  bold flattened, neighbouring elements joined, and the citations and
  `\ref`s the font applies to wrapped (above), with nested environments
  held out (`bodies`, `italic-ref`, `styles-more`, `affixed-fonts`), as
  placeholders whose attribute starts with a mark no document knows, so a
  user's div with `amsthm-held` is an ordinary div (`held-attribute`,
  `held-more`).
- **Order**: the metadata's environments are set first, as LaTeX sets an
  abstract before the body, and its headings are not sections
  (`metadata-headings`).
- **`\qedhere`**: in math, each `\qedhere` not followed by a letter is
  `\quad` and the symbol; a raw `tex` or `latex` inline of it (blanks
  around) is the symbol's span, after the blanks before it are removed;
  nested environments keep theirs (`qedhere`, `qedhere-more`).
Every warning is the original's, word for word and in its order: checked
for each case in LaTeX and markdown, every language against the original
(not by `run.py`, which compares documents only).

## For the owner

All that the ports found in v3.1.1 (ickc/pandoc-amsthm#31 to #38) and in
the proposed v4.0.0 is fixed or settled in the release, but for these,
which the ports mirror:

1. **A bare `-@a` with a locator runs into it.** `See -@a [p. 3].`, with
   `a` the first theorem, gives `See 1p. 3.`, and `-@a [p. 3; @a]`
   `1p. 3; Theorem 1` in parentheses (`pandoc -L amsthm.lua -t plain`,
   pandoc 3.15): pandoc gives the suffix no leading space, and no name
   means no parentheses and nothing between. Expected: `1 (p. 3)`, as
   `@a [p. 3]` gives `Theorem 1 (p. 3)` (`affixed-more`).
2. **With both forms of a note on one div, the attribute stays on it** in
   other output (`data-info="the attribute"` in HTML) while the heading
   shows the span's note (`note-both`, Theorem 1).
3. **`name_to_text`'s test is its text, so an empty list is silent.**
   `name_to_text: []` (and `[""]`) does not warn, where `qed_symbol: []`
   does ("not math or text"); a list of names (`[a]`) warns
   (`name-to-text-empty-list`).

## By language

| what | Lua | Python | TypeScript | Rust | Julia |
|---|---|---|---|---|---|
| two passes, shared state | `return {pass1, pass2}`, an upvalue | `main([first, second])`, a module `State` | `runFilter([first, second])`, module `let`s | `apply_with` after `apply_with`, the options moved into the second | `run_filter([first_pass => :topdown, second_pass => :topdown])`, `const` `Ref`s |
| a theorem, the proof | a class, a subclass with its own `to_header` | a dataclass, a subclass | a class with a `proof` flag | a struct with a `proof` flag | a struct with a `proof` flag |
| the metadata walked before the blocks | `pandoc.Pandoc({}, doc.meta):walk(f).meta` | `Pandoc(meta=doc.meta)`, walked, its meta taken | `Pandoc([], { meta: doc.meta })`, likewise | `Pandoc::new(vec![])` with `meta` moved in and out | — |
| a div's theorem, two classes compared | `theorem ~= found` | `is not` | `!==` | an index into the list | `!==` |
| a sub-walk from a function | `pandoc.Div(div.content):walk{...}` | `div.content.walk(f)` | `applyFilter(div.content, f)` | `ctx.apply(&mut div.content, &mut f)?` | `walk!(f, div.content)` |
| a font's filter, for each font | a table built by a function | a `Filter` built by a function | an object built by a function | `struct Wrap(Font)` | `struct Wrap{T}`, a method per kind |
| the held environments' mark | `tostring(held)`, the table's address | `id(held)` | `crypto.randomUUID()` (no address) | `RandomState::new().hash_one(())` (a local's address is the same in every run of a wasm build) | `objectid(held)` |
| the held environments put back | `held[i]`, each once | the node itself | the node itself | moved out of an `Option` | the node itself |
| Lua's `tonumber` | built in | panir's `lua_number` | `luaNumber` | `lua_number` | `lua_number` |
| the writer's options | `PANDOC_WRITER_OPTIONS` | `ctx.conversion.options` or `.writer_options`, a dict | `ctx.conversion.options` or `.writerOptions`, an object | `conversion.options` or `.writer_options`, a JSON value | `ctx.conversion.options` or `.writer_options`, a `Dict` |
| the note | `take_note`: the span out of the first paragraph, `is_blank`, or the trimmed `pandoc.Inlines(info)` | `take_note`, `inlines(info)` | `takeNote`, `inlines(info)` | `take_note`, `panir::inlines(info)` | `take_note!`, `inlines(info)` |
| the markup test | a Lua pattern, `[^%w%s\128-\255,.;:!?()/%-]` | a regular expression | a regular expression (`u`) | a `chars().all` | `all` over the characters |
| a key's backslash | `gsub("\\(%p)", "%1")` | `re.sub` | `replace` with `/g` | by hand (`next_if`) | `replace` with a regex |
| the metadata's shape | `pandoc.utils.type` | `match` on the classes | `.t` | `match` on `MetaValue` | `isa` |

- **Python**: dataclasses for the style, the theorem, the counter and the
  options; `match` for metadata shapes (`MetaString("")` as a pattern for
  the empty `name_to_text:`).
- **TypeScript**: `Extract<Inline, { t: ... }>` for the font elements
  and raw inlines; `given` for Lua's `x and f(x)` (`documentclass`,
  `counter_depth`); a class's parameter properties are not erasable
  syntax, so fields by hand.
- **Rust**: the longest port (rustfmt's layout of the long `match`es);
  `Block::raw`, `Inline::raw`, `ctx.ok` for the options' `Result`,
  `given`, `items`, `into_items` for `header-includes`, all from
  panir#17, in use; theorems by index, as Lua's identity comparison
  needs a stable name; the three walks within a function (hold, fonts,
  restore; `\qedhere`) are structs with `Filter`, each `ctx.apply`'d. A
  `\qedhere` in math by hand (the `regex` crate has no look-ahead).
  Taking the note out of the first paragraph is a `let` chain matching
  the span, then a second match to move it out (`remove(0)`), as the
  borrow of the first match can't be moved from.
- **Julia**: a font's filter is a parametric callable struct, `Wrap{T}`,
  with a method per kind of node (`(::Wrap{T})(x::T)`); the passes are
  two functions with methods, the state `const` `Ref`s.

Copies: none. With the placeholders' mark each held environment is put
back once, so the ports put back the node itself (v3's copies, for a
user's div with the attribute, are gone); nothing is in two places
(`CHECK_UNIQUE=1` on every case, every language).
