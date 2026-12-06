[16:49, 12/6/2026] Klaus Dragjoshi: run_detyra_2()
[16:51, 12/6/2026] Klaus Dragjoshi: # Simulime dhe Machine Learning në Fizikë dhe Shkenca Kompjuterike

*Autori:* Klaus Dragjoshi  
*Mjedisi:* Python i pastër (vetëm libraria standarde: csv, math, random, time) — i përshtatshëm për Jupyter Notebook / JupyterLite dhe ekzekutim pa librari të jashtme.

---

## Struktura e Detyrave

* *Detyra 1 — Kalibrimi i fotorezistencës (kalibrim.csv)*
  * Ngarkimi i pikave të kalibrimit dhe kontrollit.
  * Interpolim linear me pjesë dhe përshtatje polinomiale me katrorët më të vegjël (shkallët 1, 3 dhe 6, me dhe pa shkallëzim).
  * Gjetja e rrënjëve me metodën e biseksionit dhe metodën e Njutonit.
  * Llogaritja numerike e derivatit dhe integralit (rregulli i trapezit dhe rregulli i Simpsonit).
* *Detyra 2 — Teli me dy skaje të fiksuara*
  * Zgjidhja analitike dhe studimi i sistemit modal me metodën e Eulerit përpara dhe RK4 (rendi i konvergjencës dhe numri i vlerësimeve).
  * Simulimi me diferenca të fundme (FDM) dhe vlerësimi i gabimeve hapësinore/kohore.
  * Kontrolli i kushtit CFL dhe ndikimi i ndryshimit të shenjës së parametrit $b$.
* *Detyra 3 — Nxënia Automatike (regresion.csv dhe klasifikim.csv)*
  * Regresion polinomial i shkallës së dytë me standardizim dhe validim grupor 5-fold (zhvillim, prova, ekstrapolim).
  * Klasifikim me regresion logjistik (gradient descent) dhe optimizim pragu për kosto asimetrike FN/FP, si dhe krahasim me k-NN dhe matje të kohës së parashikimit.

---

## Përdorimi në Jupyter / JupyterLite

1. Ngarko skedarët e të dhënave (kalibrim.csv, regresion.csv,
