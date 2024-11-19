
# LALR(1)

Check out LR(1), we found that the state count so large. We want to reduce them.

## Heart of State

Checkout the Automata of LR(1), we found if we **temporarily ignore lookahead, there would be a LR(0) Automata**. We call LR(1) state without lookahead the **heart** of the state.

## Merge Identical-Heart State

As the title implies, find and merge all LR(1) state with identical heart **if the merge does not cause conflict**.

Here merge means:

- Those several states are merged into one single state.
- Lookahead of the items is merged too.

$$
\begin{aligned}
A \to a\cdot bc, \{x\} \\
B \to xyz \cdot, \{y\} \\
\end{aligned}
$$

$$
\begin{aligned}
A \to a\cdot bc, \{a\} \\
B \to xyz \cdot, \{b\} \\
\end{aligned}
$$

After merging, they will be:

$$
\begin{aligned}
A \to a\cdot bc, \{x,a\} \\
B \to xyz \cdot, \{y,b\} \\
\end{aligned}
$$

### Merge Conflict

$$
\begin{aligned}
A \to abc \cdot, \{x\} \\
B \to xyz \cdot, \{y\} \\
\end{aligned}
$$

$$
\begin{aligned}
A \to abc \cdot, \{y\} \\
B \to xyz \cdot, \{x\} \\
\end{aligned}
$$

This two states have identical heart, but **could not be merged** since there will be a Reduce-Reduce conflict after merging.

> **It could be proved that identical-heart merge never cause Shift-Reduce conflict**. Since if there is conflict after merge, it must be conflict before merge in one of the to-merge state.

## Transmissive Of Identical-Heart State

If two states could be merged, then the transition target states on certain input will also be a set of identical-heart states.

This is because, the **heart of target states of transition only depend on the heart of source state**. State with same heart will have transition to target state also with same heart.

Look an example:

$$
\begin{aligned}
S_1 \to^a S_5 \\
S_1 \to^b S_6 \\
\end{aligned}
$$

$$
\begin{aligned}
S_2 \to^a S_7 \\
S_2 \to^b S_8 \\
\end{aligned}
$$

If $Heart(S_1) = Heart(S_2)$, then we must have:

$$
\begin{aligned}
Heart(S_5) = Heart(S_7) \\
Heart(S_6) = Heart(S_8) \\
\end{aligned}
$$

Anyway we still need to check merge conflict in advance.

## LALR Parse Table

Wow, nothing special, just do what we do in LR(1), but this time, there could be much more elements in lookahead set.