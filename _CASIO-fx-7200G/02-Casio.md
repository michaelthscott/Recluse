---
layout: configuration
title: Define embelishments
series: Configuration
---
The following program takes a height and width as input and defines a central zone inside them. The zone has side margins of H/12 and runs vertically from 0.3H on one side of centre to 0.2H on the other.

It places one to three copies of the rectangle, scaled down to between 1/12 and 1/24. Each goes in the strip above the central zone (60% chance) or the strip below it (40%).

It scatters 36 to 144 points over the whole area, each with a value of 0, 0.5 or 1. Every other point that falls in the central zone is discarded, so the zone ends up with about half the density of the rest.

Prog 0\
Fix 0\
?→H\
?→W\
.5(W-H÷6)→U\
.2H→P\
.3H→Q\
Int (3(Ran#+.001)+1)→A▴\
Lbl 0\
12(Ran#+.001)+12→I▴\
H÷I▴\
W÷I▴\
Prog 1\
Dsz A\
A>0⇒Goto 0\
Int (108(Ran#+.001)+36)→S▴\
0→A\
0→B\
Lbl 1\
1→C\
1→D\
Ran#<.5⇒-1→C\
Ran#<.5⇒-1→D\
.5WC(Ran#+.001)→X\
.5HD(Ran#+.001)→Y\
X<U⇒X>-U⇒Y<P⇒Y>-Q⇒Prog 2\
C=0⇒Goto 2\
Isz A\
X▴\
Y▴\
Norm\
.5Int 3Ran#▴\
Fix 0\
Lbl 2\
A<S⇒Goto 1\
"END"

Prog 1\
1→B\
1→C\
Ran#<.4⇒-1→B\
Ran#<.5⇒-1→C\
.5C((W-H÷6)(Ran#+.001))→X▴\
B=-1⇒B(.2H(Ran#+.001)+.3H)→Y▴\
B=1⇒.3H(Ran#+.001)+.2H→Y▴\
Prog 2

Prog 2\
Isz B\
Frac .5B≠0⇒0→C
