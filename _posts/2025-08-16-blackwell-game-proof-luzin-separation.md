---
layout: post
title: Blackwell's Game-Theoretic Proof of Analytic Separation
date: 2025-08-16
description: Rewriting Blackwell's original argument in terms of trees
tags: descriptive-set-theory games
related_posts: false
---

Recently I've had the occasion to revisit Blackwell's celebrated alternative proof[^1] of the (Suslin-Luzin) [Analytic Separation Theorem](https://en.wikipedia.org/wiki/Lusin%27s_separation_theorem):

>**Theorem.** Let $A, B\subseteq{}^\omega\omega$ be disjoint analytic ($\mathbf{\Sigma}^1_1$) sets, then there are disjoint analytic sets $A'\supseteq A, B'\supseteq B$ such that $A'\cup B' = {}^\omega\omega$.

[^1]: Blackwell, D., 1967. Infinite games and analytic sets. Proceedings of the National Academy of Sciences, 58(5), pp.1836-1837. [Link to paper.](https://www.pnas.org/doi/10.1073/pnas.58.5.1836)

Note that $A'$ will be Borel by virtue of having the analytic completement $B'$. In fact, the theorem is usually stated in terms of the existence of such a Borel $A'$, but it is stated here in terms of analytic $A'$ and $B'$ because it brings the moving pieces of the proof closer to the surface.

The key insight from the proof is to represent analytic sets via ill-founded trees. Recall that $X$ is analytic iff there is a continuous assignment of trees $z\mapsto T(z)$ such that $z\in X$ iff $T(z)$ has an infinite branch. For more on this see my note [Normal forms for analytic sets, Luzin's arithmetic example, and prewellorderings](/notes/Nov_22_2022_Sigma11_normal_form_norms_prewellorderings.pdf).

So say $A$ is represented by $z\mapsto T(z)$ and $B$ by $z\mapsto U(z)$. This gives us a way, given $z\in {}^\omega\omega$, to play the tree-climbing game $G^z$. More specifically, players $I$ and $II$ take turn playing natural numbers

$$
\begin{array}{ccccccc}
I: & a(1) &~  & a(2) & ~ & a(3) &...\\
II: & ~ &  b(1) & ~ & b(2) & ~ & b(3)& ...\\
\end{array}
$$

The first player to leave their respective tree loses immediately. After each move of $I$ we check whether their sequence is still in $T(z)$, and after each move of $II$ we check whether their sequence is still in $U(z)$.

Simply put, each player tries to outlast the other by staying on their respective tree for as long as possible. If $z\in A$, when $I$ has a winning strategy by just following an infinite branch in $T(z)$ that witnesses this; simiarly for $II$ if $z\in B$. Another crucial observation is that the outcome of the game is decided after finitely many moves, making the game a clopen game, which means one of the players must have a winning strategy by the Gale-Stewart theorem.

The preceiding discussion suggests that we consider

$A':=\{ z\in{}^\omega\omega\mid I \text{ has a winning strategy in } G^z\}$

and

$B':=\{ z\in{}^\omega\omega\mid II \text{ has a winning strategy in } G^z\}$

Then these two are the sets that we want. QED (Quick & Easy Determinacy?)


The above proof stays pretty close to Blackwell's original, except I've assumed that $A$ and $B$ are disjoint (which is how the separation theorem is usually stated anyways), in order to get rid of the possibility of a draw. The other bit of change is to talk about analytic sets in terms of trees rather than continuous functions. This reads much more naturally, at least for someone like me who was inducted into the business via infinite branch talk.

The same idea also works to prove the reduction principle for coanalytic sets, from which analytic separation follows by simple propositional logic:

>**Theorem.** Let $A, B\subseteq{}^\omega\omega$ be conalytic ($\mathbf{\Pi}^1_1$) sets, then there are disjoint coanalytic sets $A'\subseteq A, B'\subseteq B$ such that $A'\cup B' = A\cup B$.

The game-theoretic proof of this can be found in Theorem 29.5 in Kanamori's *The Higher Infinite*.

A fun tidbit in closing: you can find an interview with David Blackwell, in which he briefly talks about this proof (among many other things), in the book *Mathematical People: Profiles and Interviews* by Albers and Alexanderson.

## Update (December 2026) — A direct proof of Borel separation

The argument above gives us a pair of complementary analytic sets, and to conclude that they are Borel we have appealed to Suslin's theorem. It turns out that we can get the Borel separation theorem directly from the very same game, by paying closer attention to the fact that the outcome is decided after finitely many moves.

> **Lemma.** Let $P\subseteq{}^\omega\omega\times{}^\omega\omega$ be clopen. Then the set
>
> $$\partial P:=\{z\in{}^\omega\omega\mid I\text{ has a winning strategy in }G(P_z)\}$$
>
> is Borel.

Here $G(P_z)$ is the usual Gale-Stewart game in which the players alternately play natural numbers to produce $y\in{}^\omega\omega$, with $I$ winning iff $(z,y)\in P$.

**Proof.** For each finite position $t\in{}^{<\omega}\omega$, let

$$
W_t:=\{z\in{}^\omega\omega\mid I\text{ has a winning strategy in }G(P_z)\text{ from position }t\}.
$$

By determinacy of the continuation games, we have

$$
W_t=
\begin{cases}
\displaystyle\bigcup_{k\in\omega}W_{t^\frown\langle k\rangle} & \text{if it is }I\text{'s turn},\\[6pt]
\displaystyle\bigcap_{k\in\omega}W_{t^\frown\langle k\rangle} & \text{if it is }II\text{'s turn}.
\end{cases}
$$

Write $N_s$ for the basic open neighborhood of all reals extending $s$. Suppose towards a contradiction that $W_\varnothing$ is non-Borel. The key observation is that if $W_t\cap N_s$ is non-Borel, then there must be $i,j\in\omega$ such that

$$
W_{t^\frown\langle j\rangle}\cap N_{s^\frown\langle i\rangle}
$$

is non-Borel. Indeed, if all these sets were Borel, then for each $i$ we could recover $W_t\cap N_{s^\frown\langle i\rangle}$ by taking the countable union or intersection over $j$ according to whose turn it is. Taking the union over $i$ would then show that $W_t\cap N_s$ is Borel.

Starting from $s=t=\varnothing$, we can recursively construct $z,y\in{}^\omega\omega$ such that for every $n\in\omega$,

$$
W_{y\upharpoonright n}\cap N_{z\upharpoonright n}
$$

is non-Borel. But $P$ is clopen, so for some $n$ the basic open neighborhood $N_{z\upharpoonright n}\times N_{y\upharpoonright n}$ is either contained in $P$ or disjoint from $P$. In the former case, every continuation of $y\upharpoonright n$ is winning for $I$ for every parameter in $N_{z\upharpoonright n}$, and in the latter case none is. Thus $W_{y\upharpoonright n}\cap N_{z\upharpoonright n}$ is either all of $N_{z\upharpoonright n}$ or empty, a contradiction. $\square$

Now return to Blackwell's tree-climbing game $G^z$. Define

$$
P:=\{(z,y)\in{}^\omega\omega\times{}^\omega\omega\mid I\text{ wins the play }y\text{ of }G^z\},
$$

where $y$ codes the alternating moves of the two players (and we ignore any moves after the game has been decided).

The important observation is that $P$ is clopen jointly in the parameter $z$ and the play $y$. Since $A\cap B=\emptyset$, every play ends after finitely many moves. Moreover, by continuity of the tree assignments $z\mapsto T(z),U(z)$, the legality of any finite move is determined by a finite initial segment of $z$. So whenever either player wins, finitely many digits of both $z$ and $y$ suffice to determine the outcome.

By the lemma, the set

$$
A'=\partial P=\{z\in{}^\omega\omega\mid I\text{ has a winning strategy in }G^z\}
$$

is Borel. And by the branch-following strategies from the original argument, $A\subseteq A'\subseteq B^c$. This is precisely the full analytic separation theorem, with no appeal to Suslin's theorem. $\square$

In terms of the game quantifier $\partial$, we have actually shown that $\partial\mathbf{\Delta}^0_1$ is the class of all Borel sets. The converse to the lemma follows by applying the tree-climbing game to any Borel set and its complement, both of which are analytic.

There is a nice historical connection here. Fourteen years after *Infinite games and analytic sets*, Blackwell published another short paper, *Borel sets via games*[^2], in which he gave a related game-theoretic characterization of the Borel sets.

[^2]: Blackwell, D., 1981. Borel sets via games. The Annals of Probability, 9(2), pp.321-322. [Link to paper.](https://doi.org/10.1214/aop/1176994474)
