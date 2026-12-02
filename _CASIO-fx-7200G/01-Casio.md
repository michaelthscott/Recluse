---
layout: configuration
title: CASIO fx-7200G - Page 1 
series: Configuration
---
Prog 0\
Fix 0\
Mcl\
749685.32→A\
Ran#→R\
R<.5⇒1→M\
R≥.5⇒1→N\
100→D[M]\
200(Ran#+.001)+100→D[N]\
D[0]▴\
D[1]▴\
D[M]÷D[N]→B\
M=0⇒Int √BA→H▴\
M=0⇒Int (√BA÷B)→W▴\
N=0⇒Int (√BA÷B)→H▴\
N=0⇒Int √BA→W▴\
Fix 1\
.5H▴\
.5W▴\
Fix 0\
Prog 1

Prog 1\
Int 4Ran#→R\
R=0⇒"TL"\
R=1⇒"TR"\
R=2⇒"BL"\
R=3⇒"BR"\
Prog 2\
W→S\
Prog 4\
Prog 2\
H→S\
Prog 4\
H÷12▴\
Prog 2\
Prog 4\
Prog 2\
Prog 4\
Prog 3

Prog 2\
Int 2Ran#→R\
R=0⇒"L"\
R=1⇒"R"\
(Int 4Ran#+1)÷4→T

Prog 3\
Int 4Ran#→R\
R=0⇒"T"\
R=1⇒"L"\
R=2⇒"R"\
R=3⇒"B"

Prog 4\
Int (.5S(sin T))▴
