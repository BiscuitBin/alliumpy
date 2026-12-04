# 02: Spike: let the weekly fuzz job see past a known upstream crash

**What to build:** a recommendation, with evidence, for what the weekly fuzz job does
about a known upstream crash, and a drafted amendment to decision 0016 if one is
needed. Today the job fails every week on the same upstream panic, so it never explores
past it and could hide a second crash; decision 0016 already warns of this. Options to
weigh:

- keep it failing, as now;
- let libFuzzer run past crashes (`-ignore_crashes` or `-fork`), with crashes
  deduplicated by panic site;
- have the fuzz target skip inputs that match the known trigger;
- fuzz a patched copy of the parser;
- set a rule for when the job counts as a new failure.

**Blocked by:** none

**Status:** ready-for-agent

- [ ] Each option is tried locally and offline for one bounded run, recording its cost
      and what it still catches.
- [ ] The recommendation is checked against decision 0016's policy that the crash is
      not fixed or masked here, and against invariant 1.
- [ ] The fuzz workflow and the fuzz target are unchanged; the spike lands only its
      notes.
- [ ] The upstream issue is not filed.

**The known crash.** The investigation's notes are not committed, so the facts this
ticket needs are repeated here.

- Every crash panics at `allium-parser-3.6.1/src/parser.rs:109:21`, in `fn text()`,
  with "end byte index N is not a char boundary; it is inside '…'". This was observed.
- The trigger is an identifier at top-level declaration position, then `/`, then a
  non-ASCII character, as in `z/х` (Cyrillic `х`). The same text inside an entity body
  produces diagnostics and no panic.
- The cause below was inferred from reading the source and from experiments; no debug
  build confirmed the calling frame. The lexer's fallback arm in `lex_operator`
  (`lexer.rs:573`, `_ => (TokenKind::Error, 1)`) advances one byte, so a multi-byte
  character gives an Error token whose span ends inside the character. The top-level
  dispatch for a qualified config (`parser.rs:402-404`) then slices that token's text
  without checking its kind.
- All five inputs the weekly runs logged reproduce it. Each decoded form below is the
  base64's UTF-8 text.

  | Base64 | Decoded |
  | --- | --- |
  | `Z2cvz5g=` | `gg/Ϙ` |
  | `ei/RvEJCQkJC` | `z/ѼBBBBB` |
  | `bEhJKklAIUkvw74=` | `lHI*I@!I/þ` |
  | `J0wv2bkvJ0w=` | `'L/ٹ/'L` |
  | `JFJuL9mtLw==` | `$Rn/٭/` |

- Upstream 3.7.2 still has it: its source is unchanged at those lines, and its
  `allium-cli` panics with exit 101 on the same inputs. Bumping the pin would not fix
  it. A search of upstream's issues found no report of it, and this ticket does not
  file one.
