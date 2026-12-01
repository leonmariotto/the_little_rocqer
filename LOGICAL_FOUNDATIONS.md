# Rocq Book: Software foundations - Vol 1: Logical Foundations

## Preface

3 threads:
- basic tools from logic for making a justifying precise claims about programs.
- the use of proof assistants (or provers) to construct rigorous logical 
arguments.
- functional programming, as a method of programming and as a bridge between 
programming and logic.

Software tool for helping construct proofs of logical propositions, 2 
categories:
- automated theorem provers: give them a proposition and return true or false. 
They are limitted but they tends to be more and more powerfull. Example of them 
are SAT solver, SMT solvers and model checkers.
- Proof assistants are hybrid tools that automate the more routine aspects of 
building proofs while depending on human guidance. Example: Rocq, Lean.


### Installation

#### Install from sources

Follow instructions, install only base.

```
opam switch CP.2025.08.0~9.0~2025.08
eval $(opam env)
```

#### Coqtail in NeoVim

Rocq need to be installed in the system, and to use, it's important to have 
dynamic feedback and so an IDE integration. Fortunatly there is `coqtail` 
for neovim.

Work on every .v file.

| Command | Mapping | Description |
|---|---|---|
| **Starting and Stopping** | |
| `RocqStart` | `<leader>cc` | Launch Coqtail in the current buffer. |
| `RocqStop` | `<leader>cq` | Quit Coqtail in the current buffer. |
| `RocqInterrupt` | `CTRL-C` | Send SIGINT to Rocq. |
| **Movement** | |
| `{n}RocqNext` | `<leader>cj` | Send the next `n` (1 by default) sentences to Rocq. |
| `{n}RocqUndo` | `<leader>ck` | Step back `n` (1 by default) sentences. |
| `{n}RocqToLine` | `<leader>cl` | Send/rewind all sentences up to line `n` (cursor position by default). `n` can also be `$` to check the entire buffer. |
| `{n}RocqOmitToLine` | No default (see [Mappings](#mappings)) | Same as `RocqToLine`, but skip processing of and admit all opaque proofs. Similar to Proof General's [`proof-omit-proofs-option`](https://proofgeneral.github.io/doc/master/userman/Coq-Proof-General/#Omitting-proofs-for-speed). See `:help RocqOmitToLine` for more information. |
| `RocqToTop` | `<leader>cT` | Rewind to the beginning of the file. |
| `RocqJumpToEnd` | `<leader>cG` | Move the cursor to the end of the checked region. |
| `RocqJumpToError` | `<leader>cE` | Move the cursor to the start of the error region. |
| `RocqGotoDef[!] <arg>` | `<leader>cgd` | Populate the quickfix list with possible locations of the definition of `<arg>` and try to jump to the first one. If your Vim supports `'tagfunc'` you can also use `CTRL-]`, `:tag`, and friends. |
| **Queries** | |
| `Rocq <args>` | | Send arbitrary queries to Rocq (e.g. `Check`, `About`, `Print`, etc.). |
| `Rocq Check <arg>` | `<leader>ch` | Show the type of `<arg>` (the mapping will use the term under the cursor or the highlighted range in visual mode). |
| `Rocq About <arg>` | `<leader>ca` | Show information about `<arg>`. |
| `Rocq Print <arg>` | `<leader>cp` | Show the definition of `<arg>`. |
| `Rocq Locate <arg>` | `<leader>cf` | Show where `<arg>` is defined. |
| `Rocq Search <args>` | `<leader>cs` | Show theorems about `<args>`. |
| **Panel Management** | |
| `RocqRestorePanels` | `<leader>cr` | Re-open the Goal and Info panels. |
| `{n}RocqGotoGoal` | `<leader>cgg` | Scroll the Goal panel to the start of the `n`th goal (defaults to 1). Number of lines shown is controlled by `g:coqtail_goal_lines`. |
| `{n}RocqGotoGoal!` | `<leader>cgG` | Scroll the Goal panel to the end of the `n`th goal. |
| `RocqGotoGoalNext` | `]g` | Scroll the Goal panel to the start of the next goal. |
| `RocqGotoGoalNext!` | `]G` | Scroll the Goal panel to the end of the next goal. |
| `RocqGotoGoalPrev` | `[g` | Scroll the Goal panel to the start of the previous goal. |
| `RocqGotoGoalPrev!` | `[G` | Scroll the Goal panel to the end of the previous goal. |

## Basics

The book is written in the .v files. The .v files are compilable, along with 
their tests counterparts (Basics.v, BasicsTests.v).
We can define types using `Inductive`, functions using `Definition` and 
functions call using `Compute`. We can define some tests using `Example`.
`Proof. simpl. reflexivity. Qed.` : `Proof.` start the proof, `simpl` 
instruct to reduce both side, `reflexivity` check that both side are the same, 
`Qed.` end the proof.
```
Theorem plus_O_n' : forall n : nat, 0 + n = n.
Proof.
  intros n. reflexivity. Qed.
```
`reflexivity` already do a lot of simplification, so `simpl` is not needed 
here.
The keyword `intros` is a way to say "suppose n is some number...", where 
"some number" is the argument to intros (it could have been m, but that's 
mor confusing).
`intros`, `simpl`, `reflexivity` are examples of **tactics**. A tactic is 
a command used between Proof. and Qed.

`:RocqNext` and `:RocqUndo` has been mapped to <crtl-j> and <ctrl-k>.

TODO WIP: Basics.v done up to line 1600

### Inductions

Induction over natural numbers_: If [P(n)] is some proposition
involving a natural number [n] and we want to show that [P] holds for
all numbers [n], we can reason like this:
     - show that [P(O)] holds;
     - show that, for any [n'], if [P(n')] holds, then so does
       [P(S n')];
     - conclude that [P(n)] holds for all [n].

The `replace` tactics allow us declare a subtheorem while doing a proof, 
it appear as a subgoal. It's usefull for non-general things that don't 
worth a global theorem.
