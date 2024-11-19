# SLR(1)

> Make sure you already read LR(0) Parser.

In LR(0), when we are facing Reduction action, we directly perform the reduce without any check.

In the parse table, this behavior is reflected by setting all $Action(S_i, x) = R_j$ for all $x \in V_T$

Definitely not good, highly possible to produce conflict.

## Eliminate Shift-Reduce Conflict

In SLR(1), we try using $Follow$ set to address conflict.

When there is a conflict, we try not to set all $Action(S_i, x) = R_j$ for all $x \in V_T$. Instead, we only set for $x$ that $x \in Follow(P_j)$

## Improved SLR(1)

Similar to above, but not only do $Follow$ check when conflict, do it all the time.

> Check out TSU book PDFPage P154 for more info.
