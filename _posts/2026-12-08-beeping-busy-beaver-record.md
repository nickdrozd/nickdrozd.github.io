---
title: "BBB(3, 3) > 10 ↑↑↑ 3"
date: <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-12-08 Tue&gt;</span></span>
layout: post
categories: 
tags: 
---

Lo, we have a **new champion** for the **Beeping Busy Beaver game**! A **3-state 3-color Turing machine program** that, when started on the blank tape, **quasihalts** after **pentationally many steps**!

|---|---|---|---|
| | ０ | １ | ２ |
|---|---|---|---|
| **Ａ** | １ＲＢ | ２ＬＢ | ２ＬＡ |
| **Ｂ** | １ＬＡ | ０ＲＣ | ０ＬＢ |
| **Ｃ** | ２ＲＣ | ２ＲＢ | ０ＬＣ |
|---|---|---|---|

I actually found this program a few weeks ago, on [November 15](https://discord.com/channels/960643023006490684/1385498968011575366/1571714096502673453). I meant to post about it sooner, but there have been a lot of distractions. Math as a field has been solved, plus GTA VI was released. You know how it is.

*So, what does this TM do? It "quasihalts"? What even is that? What does "beeping" have to do with it?*

Consider a halting TM. It halts. And when it does, **all of its instructions become unreachable**. Now consider a non-halting TM. It runs forever. However, it may not run in its entirety forever; some of its instructions will run forever, but some may not. And if some of its instructions become unreachable, we can think of the machine as having partially halted, and so we say that it has *quasihalted* once its eventually-unreachable instructions have all become unreachable.

In the **classic Busy Beaver game**, we look for TM programs that run the longest before halting. If we look for quasihalting programs instead, we get the Beeping Busy Beaver game. This was **[first posed by Scott Aaronson 2020](https://www.scottaaronson.com/papers/bb.pdf)**. The name comes from the idea of a Turing machine that makes various **beeps** when it executes its various instructions. Then we can ask: of all the beeps that beep only finitely often, when is the last beep?<sup><a id="fnr.1" class="footref" href="#fn.1" role="doc-backlink">1</a></sup>

Okay, so we have this new TM, and it is supposed to quasihalt. But just knowing that a TM quasihalts tells us very little, because **quasihalting is an extremely broad class of behavior**. Quasihalting TMs can do all sorts of exotic things after quasihalting. In fact, it is not decidable in general to determine if a running TM has quasihalted, even if it actually has. This makes the Beeping Busy Beaver game **super-undecidable**, as opposed to classic Busy Beaver which is "just regular" undecidable.

As it happens, this new TM does not exhibit any exotic behavior. In fact, it exhibits **literally the simplest possible non-halting TM behavior**. Namely, it gets stuck in a **single-step loop**, executing **just one instruction** forever.

Can you guess which instruction it is? Because the tape begins blank, there are only ever finitely many marks, so the loop must run on blank cells moving away from all marks. The program's blank instructions are: `A0:1RB`, `B0:1LA`, and `C0:2RC`. And of these, only the `C` state instruction jumps to itself.

The condition of being stuck in a single-step loop moving away from all marks is known as ***spinout***. From the perspective of computability, spinout and halting are **morally equivalent**. An oracle for one could be used as an oracle for the other. All **Turing machine halting decider methods** can be adapted to decide spinout. On the other hand, from a Turing machine programmer's point of view, spinout appears to be a **much more powerful mechanism than halting**. Decider methods tend to be less effective and BB-equivalent numbers tend to be higher.

When this TM spins out, the tape is in a remarkably tidy condition: **all marks are arranged in a uniform contiguous block**.

{% highlight nil %}
C0 | 2^S 0 [0]
{% endhighlight %}

`2^S` indicates a block of 2-marks of length *S*. *S* itself is a **pentational power of 2**. In terms of 2-tetrational notation, it is somewhere in this range: *2 ↑↑ 2 ↑↑ 2 ↑↑ 5 < S < 2 ↑↑ 2 ↑↑ 2 ↑↑ 6*.

So there you have it, the new BBB(3, 3) champion. Wow. Here is a table with the best known results for BB and BBB:

|---|---|---|---|
| States | Colors | BB(S, C) | BBB(S, C) |
|---|---|---|---|
| 2 | 2 | 6 | 8 |
| 3 | 2 | 21 | 55 |
| 2 | 3 | 38 | 67 |
| 4 | 2 | 107 | 32779478 |
| 2 | 4 | 3932964 | ≥ 205770076433044242247860 |
| 5 | 2 | 47176870 | > 10<sup>14006</sup> |
| 3 | 3 | ≥ 119112334170342541 | > 10 ↑↑↑ 3 |
| 2 | 5 | > 10 ↑↑ 4 | ??? |
| 6 | 2 | > 10 ↑↑↑ 3 | ??? |
|---|---|---|---|

Some remarks about these values.

1.  Per this new champ, *10 ↑↑↑ 3 < BBB(3,3)*. Per **[the champ found by mxdys in 2025](https://scottaaronson.blog/?p=8972)**, *10 ↑↑↑ 3 < BBB(6,2)*. So, which value is larger? Well, for the true values nothing can be said, since neither is known. If *S* and *T* are the best known lower bounds for BBB(3,3) and BB(6,2), then we can simultaneously say that *T* is significantly larger than *S* and also that they are approximately equal. More specifically, the following are ordered least to greatest:
    -   2 ↑↑↑ 5
    -   2 ↑↑ 2 ↑↑ 2 ↑↑ 5
    -   *S*
    -   2 ↑↑ 2 ↑↑ 2 ↑↑ 6
    -   2 ↑↑ 2 ↑↑ 2 ↑↑ 10
    -   *T*
    -   2 ↑↑ 2 ↑↑ 2 ↑↑ 11
    -   2 ↑↑↑ 6

2.  The best known value for BBB(5,2) is exponential, approximately 10<sup>14006</sup>. But there are several holdouts that are believed to run for much longer than that. How much longer? It is not known, but perhaps this new quasihalter ought to cause us to revise our estimates upwards. The current champ and the holdouts all differ at only one instruction, and are descendants of **[Shawn Ligocki's Mother of Giants](https://www.sligocki.com/2022/04/03/mother-of-giants.html)**.

3.  With the exception of 2x2 and 2x3, **all the current BBB champs spin out**. However, by the superuncomputability of BBB, this cannot continue forever. *It would be very interesting to know the first non-trivial BBB champ that does not spin out.*

Has anyone read this far? If so, one final observation. Back in 2025, I reported that **[BBB(3, 3) > 10 ↑↑ 6](https://nickdrozd.github.io/2025/03/24/bbb-3-3.html)**. If you read that post, it will sound very familiar. That former champ and this new one have almost identical behaviors, and in fact are almost identical as programs: **they differ only at their `A1` instruction**. There is also yet another intermediate TM with a different `A1` instruction. The three are all variations of this:

|---|---|---|---|
| | ０ | １ | ２ |
|---|---|---|---|
| **Ａ** | １ＲＢ | ？？？ | ２ＬＡ |
| **Ｂ** | １ＬＡ | ０ＲＣ | ０ＬＢ |
| **Ｃ** | ２ＲＣ | ２ＲＢ | ０ＬＣ |
|---|---|---|---|

Here is a table showing the quasihalt times obtained from filling in that instruction slot:

|---|---|
| `A1` | QH (approx) |
|---|---|
| `0LB` | 2 ↑↑ 9 |
| `1LA` | 2 ↑↑ 2 ↑↑ 5 |
| `2LB` | 2 ↑↑ 2 ↑↑ 2 ↑↑ 5 |
|---|---|

This is reminiscent of the **Mother of Giants**. But there is one interesting difference. The Mother of Giants is a 9-instruction 5x2 program that reaches its final undefined instruction after 57 steps. Its descendants are obtained from [branching](https://nickdrozd.github.io/2022/01/14/bradys-algorithm.html) at that point. So, the branching happens as late as possible. But in this case, the branching happens after only 2 steps, almost as early as possible.

{% highlight nil %}
0 | A0 | [0]
1 | B0 |  1  [0]
2 | A1 | [1]  1
{% endhighlight %}

From that point, the trajectories diverge somewhat, but they all manage to miraculously converge on an otherwise common set of instructions. So unlike the Mother's children, these programs are not siblings; they are **distant cousins**.


# Exercises

1.  Analyze the three BBB(3,3) champs. How do they work? How is their behavior affected by the differing instructions? How are they similar?
2.  Analyze the [proof of BBB(4,2)](https://github.com/carrino/Coq-BBB4) and explain in human terms how it works.
3.  Find good values for BBB(2,5) and BBB(6,2).
4.  Find a better value for BBB(5,2). (Probably gonna need AI for this one.)
5.  *S* is said to be the length of the final tape block, but *S* is also used for the quasihalt steps. Why?

# Footnotes

<sup><a id="fn.1" href="#fnr.1">1</a></sup> Scott's original formulation had the beeps attached to whole states rather than individual instructions. But for various technical reasons it is nicer to consider individual instructions.
