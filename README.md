# discretemaths
# Discrete Mathematics — Practice Set Solutions

---

# UNIT 1 — Propositional Logic

**Q1. Truth table for (¬p∧r) → (q∧r)**

| p | q | r | ¬p | ¬p∧r | q∧r | (¬p∧r)→(q∧r) |
|---|---|---|----|------|-----|--------------|
| T | T | T | F  | F    | T   | T |
| T | T | F | F  | F    | F   | T |
| T | F | T | F  | F    | F   | T |
| T | F | F | F  | F    | F   | T |
| F | T | T | T  | T    | T   | T |
| F | T | F | T  | F    | F   | T |
| F | F | T | T  | T    | F   | **F** |
| F | F | F | T  | F    | F   | T |

Only p=F, q=F, r=T makes it false.

---

**Q2. Converse, Contrapositive, Inverse**

Statement: "If a positive integer has no divisors other than 1 and itself, then it is prime." (p → q)

- **Converse (q→p):** If a positive integer is prime, then it has no divisors other than 1 and itself.
- **Inverse (¬p→¬q):** If a positive integer has a divisor other than 1 and itself, then it is not prime.
- **Contrapositive (¬q→¬p):** If a positive integer is not prime, then it has a divisor other than 1 and itself.

(Note: the contrapositive is logically equivalent to the original statement; the converse and inverse are logically equivalent to each other but not to the original.)

---

**Q3. Truth table for (p∨q) → (¬p∧q)**

| p | q | p∨q | ¬p | ¬p∧q | Result |
|---|---|-----|----|------|--------|
| T | T | T   | F  | F    | F |
| T | F | T   | F  | F    | F |
| F | T | T   | T  | T    | T |
| F | F | F   | T  | F    | T |

---

**Q4. Simplify ¬(p ∨ (¬p ∧ q))**

¬(p ∨ (¬p∧q))
= ¬p ∧ ¬(¬p∧q)      (De Morgan)
= ¬p ∧ (p ∨ ¬q)      (De Morgan again)
= (¬p∧p) ∨ (¬p∧¬q)   (Distributive)
= F ∨ (¬p∧¬q)
= **¬p ∧ ¬q**

---

**Q5. Prove ¬(p∧q)∧(p∨q) ≡ (¬p∧q)∨(p∧¬q)**

LHS = (¬p∨¬q) ∧ (p∨q)        [De Morgan]
= (¬p∧p) ∨ (¬p∧q) ∨ (p∧¬q) ∨ (¬q∧q)   [Distributive]
= F ∨ (¬p∧q) ∨ (p∧¬q) ∨ F
= (¬p∧q) ∨ (p∧¬q) = RHS  ∎

(This identity is exactly the exclusive‑OR, p⊕q.)

---

**Q6. CNF of (p→q) ∨ r**

p→q ≡ ¬p∨q, so
(p→q)∨r ≡ (¬p∨q)∨r ≡ **¬p ∨ q ∨ r**

This is already in CNF — a single clause (disjunction of literals).

---

**Q7. DNF of ¬(p∧q) ∧ r**

¬(p∧q) ≡ ¬p∨¬q, so
(¬p∨¬q)∧r ≡ (¬p∧r) ∨ (¬q∧r)   — **DNF**

---

**Q8.**
**(a)** Negation of ∀x (P(x) → Q(x)):
¬∀x(P(x)→Q(x)) = ∃x ¬(P(x)→Q(x)) = **∃x (P(x) ∧ ¬Q(x))**

**(b)** ∃x (x² = 4) over ℝ: x = 2 satisfies x²=4, so the statement is **True**.

---

**Q9. Is [p ∧ (¬q∨¬r)] → (p→¬q) a tautology or contradiction?**

Test p=T, q=T, r=F:
- ¬q∨¬r = F∨T = T, so antecedent = T∧T = T
- p→¬q = T→F = F
- T → F = **F**

Test p=F (any q,r): antecedent = F∧(...) = F, so implication = T.

Since the formula is **true for some assignments and false for others**, it is **neither a tautology nor a contradiction** — it is a contingency.

---

**Q10.**
**(a) CNF of (p∧q) ∨ (¬p∧q∧r):**

(p∧q) ∨ (¬p∧q∧r) = q ∧ (p ∨ (¬p∧r))     [factor q]
p∨(¬p∧r) = (p∨¬p)∧(p∨r) = p∨r
⇒ **CNF = q ∧ (p∨r)**

**(b) DNF of (¬p→r) ∧ (p↔q):**

¬p→r ≡ p∨r
p↔q ≡ (p∧q)∨(¬p∧¬q)

(p∨r) ∧ [(p∧q)∨(¬p∧¬q)]
= (p∧p∧q) ∨ (p∧¬p∧¬q) ∨ (r∧p∧q) ∨ (r∧¬p∧¬q)
= (p∧q) ∨ F ∨ (p∧q∧r) ∨ (¬p∧¬q∧r)
= (p∧q) ∨ (¬p∧¬q∧r)     [absorption: (p∧q)∨(p∧q∧r)=(p∧q)]

**DNF = (p∧q) ∨ (¬p∧¬q∧r)**

---

**Q11. Prove √7 is irrational (by contradiction)**

Assume √7 is rational: √7 = a/b, with a,b integers, gcd(a,b)=1, b≠0.
Then 7 = a²/b² ⇒ a² = 7b². So 7 | a², and since 7 is prime, 7 | a. Write a = 7k.
Then a² = 49k² = 7b² ⇒ b² = 7k², so 7 | b² ⇒ 7 | b.
But then 7 divides both a and b, contradicting gcd(a,b)=1.
Hence √7 is irrational. ∎

---

**Q12. If n is odd, then n³ is odd**

Let n = 2k+1. Then
n³ = (2k+1)³ = 8k³+12k²+6k+1 = 2(4k³+6k²+3k) + 1,
which is of the form 2m+1 — odd. ∎

---

**Q13. If n is even, then n³ is even**

Let n = 2k. Then n³ = 8k³ = 2(4k³), which is even. ∎

---

**Q14. n is even iff n² is even**

(⇒) If n even, n=2k, n²=4k²=2(2k²) — even.
(⇐) Contrapositive: if n is odd, n=2k+1, n²=4k²+4k+1=2(2k²+2k)+1 — odd. So n² even ⇒ n even. ∎

---

**Q15.**
(a) 2+2=4 (T) iff 1+1=2 (T) → **True**
(b) 1+1=2 (T) iff 2+3=4 (F, since 2+3=5) → **False**

---

**Q16. P(x): "x = x²", domain = integers**

(a) P(2): 2 = 4? **False**
(b) ∃x P(x): x=0 (0=0) or x=1 (1=1) satisfy it → **True**

---

**Q17. P(x): "x+1 > 2x", domain = integers**

(a) P(0): 1 > 0 → **True**
(b) ∀x P(x): inequality reduces to x < 1, which fails for e.g. x=1 (2 > 2 is false) → **False**

---

**Q18. Domain = all integers**

(a) ∀n (n+1 > n): always true → **True**
(b) ∃n (2n = 3n): n=0 satisfies it → **True**

---

**Q19.** p: I bought a lottery ticket this week. q: I won the million-dollar jackpot on Friday.

- ¬p: **I did not buy a lottery ticket this week.**
- p∧q: **I bought a lottery ticket this week and I won the million-dollar jackpot on Friday.**
- p→q: **If I bought a lottery ticket this week, then I won the million-dollar jackpot on Friday.**

---

**Q20. Truth table for (p∧r) → (q∨r)**

| p | q | r | p∧r | q∨r | Result |
|---|---|---|-----|-----|--------|
| T | T | T | T   | T   | T |
| T | T | F | F   | T   | T |
| T | F | T | T   | T   | T |
| T | F | F | F   | F   | T |
| F | T | T | F   | T   | T |
| F | T | F | F   | T   | T |
| F | F | T | F   | T   | T |
| F | F | F | F   | F   | T |

Every row is true, so **(p∧r)→(q∨r) is a tautology.** (Whenever p∧r is true, r must be true, which automatically makes q∨r true.)

---

**Q21. Truth table for (p→q) ∧ (¬p→r)**

| p | q | r | p→q | ¬p | ¬p→r | Result |
|---|---|---|-----|----|------|--------|
| T | T | T | T   | F  | T    | T |
| T | T | F | T   | F  | T    | T |
| T | F | T | F   | F  | T    | F |
| T | F | F | F   | F  | T    | F |
| F | T | T | T   | T  | T    | T |
| F | T | F | T   | T  | F    | F |
| F | F | T | T   | T  | T    | T |
| F | F | F | T   | T  | F    | F |

---

**Q22 (first). Truth table for (p∧r) → (q∧r)**

| p | q | r | p∧r | q∧r | Result |
|---|---|---|-----|-----|--------|
| T | T | T | T   | T   | T |
| T | T | F | F   | F   | T |
| T | F | T | T   | F   | **F** |
| T | F | F | F   | F   | T |
| F | T | T | F   | T   | T |
| F | T | F | F   | F   | T |
| F | F | T | F   | F   | T |
| F | F | F | F   | F   | T |

Only p=T, q=F, r=T is false.

---

**Q22 (second). Convert A→B into CNF**

A→B ≡ ¬A∨B — already in CNF (single clause).

---

**Q23. CNF or DNF?**

a) (A∨B)∧(C∨D) — **CNF** (conjunction of disjunction clauses)
b) (A∧B)∨(C∧D) — **DNF** (disjunction of conjunction terms)
c) A∨(B∧C) — neither pure CNF nor DNF as written (a disjunction with one conjunctive disjunct). It can be converted to CNF by distributing: A∨(B∧C) = (A∨B)∧(A∨C).

---

**Q24. Convert (A→B)∧(B→C) to CNF (no truth table)**

A→B ≡ ¬A∨B
B→C ≡ ¬B∨C

**CNF = (¬A∨B) ∧ (¬B∨C)**

---

**Q25.**

**(A) Prove √2 is irrational (by contradiction)**
Assume √2 = a/b in lowest terms (gcd(a,b)=1). Then 2b² = a², so a² is even ⇒ a is even, say a=2k.
Then 2b² = 4k² ⇒ b² = 2k² ⇒ b is even too.
Both a and b even contradicts gcd(a,b)=1. Hence √2 is irrational. ∎

**(B) If n is even, then n⁴ is even**
n = 2k ⇒ n⁴ = 16k⁴ = 2(8k⁴), which is even. ∎


---

# UNIT 2 — Combinatorics & Pigeonhole Principle

**Q1. Passwords: 6–8 chars, uppercase letters or digits, at least one digit**

Alphabet size = 26 letters + 10 digits = 36 characters.
For length n: total strings = 36ⁿ, all-letter (no digit) strings = 26ⁿ.
Strings with at least one digit = 36ⁿ − 26ⁿ.

- n=6: 36⁶ − 26⁶ = 2,176,782,336 − 308,915,776 = 1,867,866,560
- n=7: 36⁷ − 26⁷ = 78,364,164,096 − 8,031,810,176 = 70,332,353,920
- n=8: 36⁸ − 26⁸ = 2,821,109,907,456 − 208,827,064,576 = 2,612,282,842,880

**Total = 1,867,866,560 + 70,332,353,920 + 2,612,282,842,880 = 2,684,483,063,360 passwords**

---

**Q2. 6-digit numbers from digits 0–9, no repetition**

First digit ≠ 0: 9 choices. Remaining 5 digits chosen from the remaining 9 digits and arranged: P(9,5) = 9×8×7×6×5 = 15,120.

**Total = 9 × 15,120 = 136,080**

---

**Q3. Permutations of ABCDEFGH containing the string "ABC"**

Treat "ABC" as one glued block. Now we permute 6 items: {ABC, D, E, F, G, H}.

**Number of permutations = 6! = 720**

---

**Q4. Committee of 3 men + 2 women from 7 men, 5 women**

C(7,3) × C(5,2) = 35 × 10 = **350 ways**

---

**Q5. 120 contestants, choose 1st/2nd/3rd place (ordered)**

P(120,3) = 120 × 119 × 118 = **1,685,040 ways**

---

**Q6. 80 participants, 3 distinct awards (ordered)**

P(80,3) = 80 × 79 × 78 = **492,960 ways**

---

**Q7. Four cards drawn successively (ordered selections)**

(a) With replacement: 52⁴ = **7,311,616**
(b) Without replacement: P(52,4) = 52×51×50×49 = **6,497,400**

---

**Q8. Generalized Pigeonhole Principle**

If N objects are distributed into k boxes, then at least one box contains at least **⌈N/k⌉** objects.

---

**Q9. 100 objects into 9 boxes**

⌈100/9⌉ = ⌈11.11⌉ = **12** — at least one box has ≥ 12 objects.

---

**Q10. 367 people — birthdays**

There are only 365 possible birthdays (ignoring leap day). ⌈367/365⌉ = **2** — at least two people share a birthday.

---

**Q11. Ten natural numbers < 100 — units digit repetition**

There are exactly 10 possible unit digits (0–9). With 10 numbers and 10 "boxes," pigeonhole gives ⌈10/10⌉ = 1 — this does **not** force a repeat (all ten numbers could have distinct unit digits, e.g. 10,21,32,...,90). A repetition is only *guaranteed* once 11 or more numbers are chosen (⌈11/10⌉=2).

---

**Q12. Network of 20 computers — connections**

By the well-known graph theory result: **in any graph with n ≥ 2 vertices, at least two vertices have the same degree.** So in a network of 20 computers, at least two computers must have the same number of connections. (Reason: degrees range only over {0,1,...,19} — 20 possible values — but degree 0 and degree 19 cannot both occur simultaneously, effectively leaving only 19 usable values for 20 vertices, forcing a pigeonhole collision.)

---

**Q13. Any collection of 7 integers — divisibility by 6**

Every integer leaves a remainder in {0,1,2,3,4,5} when divided by 6 (6 possible remainders). With 7 integers and 6 remainder-classes, by pigeonhole **two integers must share the same remainder mod 6**, so their **difference is divisible by 6**.

---

**Q14. Among any 6 people — friendship/strangers**

This is the classical Ramsey number result R(3,3) = 6: **among any 6 people, there must exist either 3 people who are mutual friends, or 3 people who are mutual strangers.**

---

**Q15. Network of 20 computers (repeat of Q12)**

Same reasoning as Q12: **at least two computers in the network have the same number of connections (same degree).**

---

**Q16. 13 people — birth months**

There are 12 months. ⌈13/12⌉ = 2, so **at least two people share a birth month.** ∎

---

**Q17. 15 socks, black/white**

2 colors (boxes), 15 socks (objects): ⌈15/2⌉ = **8** — at least 8 socks are the same color. ∎

---

**Q18. Among 8 integers, two have a difference divisible by 7**

Remainders mod 7 fall into 7 classes {0,...,6}. With 8 integers and 7 classes, by pigeonhole two integers share the same remainder mod 7, so their difference is divisible by 7. ∎

---

**Q19. Among 27 English words, two start with the same letter**

26 letters in the alphabet (boxes), 27 words (objects): ⌈27/26⌉ = 2, so **at least two words start with the same letter.** ∎

---

**Q20. 13 people — names starting with the same letter**

With only 13 people and 26 possible starting letters, the pigeonhole principle does **not** force two people to share an initial (it's entirely possible for all 13 names to start with different letters, since 13 < 26). This statement would only be *guaranteed* true with 27 or more people. (This looks like it was intended to mirror Q16's month-based version — the numbers here don't force the stated conclusion.)


---

# UNIT 3 — Sets, Relations & Functions

**Q1. U={1,...,8}, A={2,4,6}, B={1,2,3,4}**

1. A′ = U − A = **{1,3,5,7,8}**
2. B′ = U − B = **{5,6,7,8}**
3. A∩B = **{2,4}**

---

**Q2. A={1,2,3}, B={a,b}**

A×B = **{(1,a),(1,b),(2,a),(2,b),(3,a),(3,b)}**
B×A = **{(a,1),(a,2),(a,3),(b,1),(b,2),(b,3)}**

---

**Q3. All possible relations on A={1,2,3}**

A relation on A is any subset of A×A. Since |A×A| = 9, the number of relations is **2⁹ = 512** (from the empty relation ∅ up to all of A×A). A few examples: ∅, {(1,1)}, {(1,2),(2,1)}, {(1,1),(2,2),(3,3)} (the identity/equality relation), all the way up to A×A itself. Listing all 512 explicitly is impractical, but each of the 9 pairs (1,1),(1,2),...,(3,3) is independently either included or excluded, giving 2⁹ relations.

---

**Q4. R = {(1,1),(2,2),(3,3),(1,2)} on {1,2,3}**

- **Reflexive:** Yes — (1,1),(2,2),(3,3) are all present.
- **Symmetric:** No — (1,2) ∈ R but (2,1) ∉ R.
- **Transitive:** Yes — the only nontrivial chain is (1,1)&(1,2)→(1,2) ✓ and (1,2)&(2,2)→(1,2) ✓; no violation exists.

---

**Q5. Inverse of R = {(1,2),(2,3),(3,4)}**

R⁻¹ = **{(2,1),(3,2),(4,3)}**

---

**Q6. A = {1,2}. Find A×A×A**

A×A×A = **{(1,1,1),(1,1,2),(1,2,1),(1,2,2),(2,1,1),(2,1,2),(2,2,1),(2,2,2)}** (2³ = 8 triples)

---

**Q7. Injective, surjective, bijective functions**

- **Injective (one-to-one):** f(a)=f(b) ⟹ a=b (no two distinct inputs share an output). Example: f:ℝ→ℝ, f(x)=2x.
- **Surjective (onto):** every element of the codomain is the image of some element of the domain. Example: f:ℝ→ℝ, f(x)=x³.
- **Bijective:** both injective and surjective (a perfect pairing). Example: f:ℝ→ℝ, f(x)=x+1.

---

**Q8. f:ℝ→ℝ, f(x)=2x+3**

- **Injective:** f(a)=f(b) ⟹ 2a+3=2b+3 ⟹ a=b. **Yes.**
- **Surjective:** for any y∈ℝ, x=(y−3)/2 ∈ ℝ satisfies f(x)=y. **Yes.**
- **Bijective:** Yes, since both injective and surjective.

---

**Q9. Example relations**

(a) **Reflexive and transitive but not symmetric:** the "≤" relation on ℤ (or on {1,2}: R={(1,1),(2,2),(1,2)}). It's reflexive, transitive, but (1,2)∈R while (2,1)∉R.

(b) **Symmetric and transitive but not reflexive:** on {a,b,c}, R = {(a,a),(b,b),(a,b),(b,a)}. Symmetric ✓, transitive ✓, but (c,c)∉R so not reflexive on the whole set.

(c) **Reflexive and symmetric but not transitive:** on {a,b,c}, R = {(a,a),(b,b),(c,c),(a,b),(b,a),(b,c),(c,b)}. Reflexive ✓, symmetric ✓, but (a,c)∉R even though (a,b),(b,c)∈R — not transitive.

---

**Q10. R = {(1,2),(1,3),(2,3),(2,4),(3,1)}, S = {(2,1),(3,1),(3,2),(4,2)} on {1,2,3,4}**

**S∘R** — meaning: (a,c) ∈ S∘R if ∃b: (a,b)∈R and (b,c)∈S:
- (1,2)∈R, (2,1)∈S ⟹ (1,1)
- (1,3)∈R, (3,1),(3,2)∈S ⟹ (1,1),(1,2)
- (2,3)∈R, (3,1),(3,2)∈S ⟹ (2,1),(2,2)
- (2,4)∈R, (4,2)∈S ⟹ (2,2)
- (3,1)∈R, no pair in S starts with 1 ⟹ nothing

**S∘R = {(1,1),(1,2),(2,1),(2,2)}**

**R∘S** — (a,c) ∈ R∘S if ∃b: (a,b)∈S and (b,c)∈R:
- (2,1)∈S, (1,2),(1,3)∈R ⟹ (2,2),(2,3)
- (3,1)∈S, (1,2),(1,3)∈R ⟹ (3,2),(3,3)
- (3,2)∈S, (2,3),(2,4)∈R ⟹ (3,3),(3,4)
- (4,2)∈S, (2,3),(2,4)∈R ⟹ (4,3),(4,4)

**R∘S = {(2,2),(2,3),(3,2),(3,3),(3,4),(4,3),(4,4)}**

---

**Q11. f(x)=√x, g(x)=x²+1**

f∘g(x) = f(g(x)) = **√(x²+1)**
g∘f(x) = g(f(x)) = (√x)² + 1 = **x + 1** (for x ≥ 0)

---

**Q12. f(x) = x/2 + 1 on ℝ**

- **Injective:** f(a)=f(b) ⟹ a/2+1=b/2+1 ⟹ a=b.
- **Surjective:** given y, choose x = 2(y−1); then f(x)=y.
- So f is a **bijection**.

**Inverse:** y = x/2+1 ⟹ x = 2(y−1) = 2y−2, so **f⁻¹(x) = 2x − 2**.

---

**Q13. Greatest Integer Function f(x)=⌊x⌋, f:ℝ→ℝ**

- **Not one-one:** e.g. f(1.2) = f(1.7) = 1 — two different inputs give the same output.
- **Not onto:** the range of f is only the integers ℤ, not all of ℝ (e.g., 0.5 has no preimage). ∎

---

**Q14. f(x)=cos x, g(x)=3x²**

g∘f(x) = g(f(x)) = 3(cos x)² = **3cos²x**
f∘g(x) = f(g(x)) = **cos(3x²)**

At x=0: g∘f(0) = 3cos²0 = 3, but f∘g(0) = cos(0) = 1. Since 3 ≠ 1, **g∘f ≠ f∘g**. ∎

---

**Q15. Aᵢ = {1,2,...,i}**

Since A₁⊂A₂⊂...⊂A₁₀ (nested increasing sets):

(i) ⋃ᵢ₌₁¹⁰ Aᵢ = A₁₀ = **{1,2,...,10}**
(ii) ⋂ᵢ₌₁¹⁰ Aᵢ = A₁ = **{1}**

**(b) f(x) = 2x+3 on ℤ→ℤ**

- **Injective:** 2a+3=2b+3 ⟹ a=b. Yes.
- **Onto ℤ?** For y∈ℤ, x=(y−3)/2 is an integer only when y is odd. So the image of f is only the **odd integers**, not all of ℤ. Strictly speaking, f:ℤ→ℤ is injective but **not surjective**, hence not bijective onto ℤ. However, f **is** a bijection from ℤ onto the set of odd integers, with inverse f⁻¹(y) = (y−3)/2 defined for odd y.

---

**Q16. Euclid's Algorithm: gcd(270, 192)**

270 = 1×192 + 78
192 = 2×78 + 36
78 = 2×36 + 6
36 = 6×6 + 0

**gcd(270, 192) = 6**

---

**Q17. Prime factorizations**

- 100 = **2² × 5²**
- 641 = **641** (641 is itself prime)
- 999 = **3³ × 37**
- 1024 = **2¹⁰**

---

**Q18. Power Set Theorem; countability of ℝ and ℤ**

**Power Set Theorem:** For any set A, the power set P(A) (the set of all subsets of A) has cardinality |P(A)| = 2^|A|, and by Cantor's theorem, |P(A)| > |A| always (even for infinite sets).

**ℝ is uncountable (Cantor's diagonal argument, sketch):** Suppose (0,1) were countable, so all its elements could be listed as x₁, x₂, x₃, ... in decimal form. Construct a new number y by choosing its n-th digit to differ from the n-th digit of xₙ (e.g., add 1 mod 10, avoiding 0 and 9 to dodge representation ambiguity). Then y ∈ (0,1) but y differs from every xₙ in at least one digit, so y is missing from the list — contradiction. Hence (0,1), and therefore ℝ, is **uncountable**.

**ℤ is countable:** Define f:ℕ→ℤ by
f(n) = n/2 if n is even, f(n) = −(n+1)/2 if n is odd (0,1,2,3,4,5,... ↦ 0,−1,1,−2,2,−3,...).
This f is a bijection between ℕ and ℤ, so **ℤ is countably infinite**.

---

**Q19. Prime factorization & LCM**

360 = **2³ × 3² × 5**
945 = **3³ × 5 × 7**

LCM(12,18): 12 = 2²×3, 18 = 2×3². LCM = 2²×3² = **36**

---

**Q20. Induction: 1+3+5+...+(2n−1) = n²**

**Base case (n=1):** LHS = 1, RHS = 1² = 1. ✓

**Inductive step:** Assume 1+3+...+(2k−1) = k² holds for some k≥1.
Then 1+3+...+(2k−1)+(2(k+1)−1) = k² + (2k+1) = (k+1)².

Since it holds for k+1 whenever it holds for k, and it holds for n=1, by the **Principle of Mathematical Induction**, 1+3+5+...+(2n−1) = n² for all n ≥ 1. ∎


---

# UNIT 4

The uploaded "Review and Practice — Unit 4" slide deck contains only title/section-header slides (course title, session outline, and "next topic" transition slides) — **no actual practice questions were present in this file**, so there is nothing to solve here. If you have a separate question sheet for Unit 4, share it and I'll solve it the same way.


---

# UNIT 5 — Graph Theory

> Several questions in this unit (Q1, Q3, Q4, Q11, Q15, Q16) refer to a specific graph picture embedded in the slide. I've reviewed the slides, but the exact vertex/edge layout in a hand-drawn figure can be ambiguous to read precisely. Below I give the **complete method** for each, plus a worked example — apply the same steps to your exact figure to get the numeric answer. For anything text-only (Q2, Q5, Q8, Q9, Q10, Q12, Q13, Q14), full answers are given directly.

**Q1 & Q3. Adjacency matrix of a graph**

*Method:* For a graph with vertices v₁,...,vₙ, the adjacency matrix A is n×n where A[i][j] = 1 if there's an edge between vᵢ and vⱼ, else 0 (0 on the diagonal for a simple graph, and A is symmetric for an undirected graph).

*Worked example* — for a graph on vertices {1,2,3,4} with edges {(1,2),(1,3),(2,3),(3,4)}:

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | 0 | 1 | 1 | 0 |
| **2** | 1 | 0 | 1 | 0 |
| **3** | 1 | 1 | 0 | 1 |
| **4** | 0 | 0 | 1 | 0 |

To answer your specific slide: list every edge shown, then fill in a 1 for each pair of adjacent vertices (row = column = 0 on the diagonal, matrix symmetric).

---

**Q2. Degree sequence 4,3,3,2,2 — number of edges & a graph**

By the **Handshaking Lemma**, sum of degrees = 2 × (number of edges).
Sum = 4+3+3+2+2 = 14 ⟹ **Number of edges = 14/2 = 7**

A graph realizing this: label vertices A(deg4), B(deg3), C(deg3), D(deg2), E(deg2). One valid construction:
Edges: {A-B, A-C, A-D, A-E, B-C, B-D, C-E} — check degrees: A:4 (B,C,D,E) ✓, B:3 (A,C,D) ✓, C:3 (A,B,E) ✓, D:2 (A,B) ✓, E:2 (A,C) ✓. 7 edges total, matching the Handshaking Lemma result.

---

**Q4. Which graph has an Euler trail / Euler circuit?**

*Rules:*
- A connected graph has an **Euler circuit** iff **every vertex has even degree**.
- A connected graph has an **Euler trail** (but not circuit) iff **exactly two vertices have odd degree**.
- If more than two vertices have odd degree, neither exists.

Apply this test to each candidate graph in the slide: count the degree of every vertex, then classify using the rules above.

---

**Q5. Classify each walk**

Definitions: a **walk** allows repeated vertices/edges; a **trail** repeats no edge; a **path** repeats no vertex; a **circuit** is a closed trail (starts=ends, no repeated edge); a **cycle** is a closed path (starts=ends, no repeated vertex except the start/end).

(a) v1,v2,v3,v2 — repeats vertex v2 but no repeated edge ⟹ **trail** (not a path since v2 repeats; not closed).
(b) v4,v1,v2,v3,v4,v5 — v4 repeats but as an internal vertex, not closed (starts v4, ends v5), no repeated edges ⟹ **trail**.
(c) v1,v2,v3,v4,v5 — all vertices distinct, no repeats ⟹ **path**.
(d) v6,v5,v4,v3,v2,v1,v4,v6 — starts and ends at v6 (closed), vertex v4 repeats internally, check edges are distinct (no edge is reused) ⟹ **circuit** (closed trail); not a cycle because vertex v4 repeats.

---

**Q8. Which posets are lattices?**

*Method:* A poset (P, ≤) is a **lattice** iff every pair of elements a,b ∈ P has both a **least upper bound (join, a∨b)** and a **greatest lower bound (meet, a∧b)** within P. Check each candidate Hasse diagram: pick every pair of elements, verify a unique LUB and GLB exists for that pair. If any pair lacks a join or a meet, it is **not** a lattice.

---

**Q9. Complete graph Kₙ — total edges (Handshaking Theorem)**

In Kₙ, every vertex connects to all n−1 others, so sum of degrees = n(n−1). By Handshaking Lemma:

**Number of edges = n(n−1)/2**

---

**Q10. Definitions**

- **Simple graph:** a graph with no loops (edges from a vertex to itself) and no multiple edges between the same pair of vertices. Example: a triangle with vertices {A,B,C} and edges {AB, BC, CA}.
- **Tree:** a connected, acyclic graph (connected graph with no cycles); a tree on n vertices always has exactly n−1 edges. Example: a simple "star" graph with one center vertex connected to several leaves.
- **Chromatic number χ(G):** the minimum number of colors needed to color the vertices of G so that no two adjacent vertices share a color. Example: χ(Kₙ) = n; χ of any bipartite graph = 2 (if it has at least one edge).
- **Planar graph:** a graph that can be drawn in the plane with no two edges crossing. Example: any tree, or K₄ (drawable without crossings), whereas K₅ is **not** planar.

---

**Q11. Chromatic number χ(G) of the given graph**

*Method:* 
1. Try 2 colors first — this works iff G is bipartite (no odd cycles).
2. If not 2-colorable, try 3: greedily color vertices, backtracking on conflicts, or identify if G contains a triangle (K₃) as a subgraph, which forces χ(G) ≥ 3.
3. Continue increasing until a valid coloring is found. χ(G) is the smallest such number.

Apply this directly to your figure: check for odd cycles/triangles first (if present, χ ≥ 3), then attempt an explicit 3- (or higher-) coloring assignment vertex by vertex.

---

**Q12. Which graph is bipartite?**

*Method:* A graph is bipartite iff it contains **no odd-length cycle**. Practically: try to 2-color the vertices (alternating colors while traversing edges via BFS/DFS). If you succeed without any adjacent same-colored pair, the graph is bipartite; if a conflict forces two adjacent vertices to share a color, it is not. Apply this test to each candidate graph.

---

**Q13. Euler path, Euler circuit, Isomorphism**

- **Euler path:** a walk that traverses every edge of the graph exactly once (may start and end at different vertices). Exists iff the graph is connected and has exactly 0 or 2 vertices of odd degree.
- **Euler circuit:** an Euler path that starts and ends at the same vertex. Exists iff the graph is connected and every vertex has even degree.
 *Example:* The classic "square with both diagonals" graph (K₄ minus nothing) — actually a simpler example: a graph shaped like the number "8" (two triangles sharing a vertex) has all even degrees and thus an Euler circuit.
- **Isomorphism of graphs:** Two graphs G₁ and G₂ are isomorphic if there's a bijection f between their vertex sets that preserves adjacency: (u,v) is an edge in G₁ iff (f(u),f(v)) is an edge in G₂. Isomorphic graphs have identical degree sequences, same number of vertices/edges, and the same structural properties (e.g. cycles of matching lengths).

---

**Q14. 10 vertices, each of degree 2 — how many edges?**

By the Handshaking Lemma: sum of degrees = 10 × 2 = 20 ⟹ **Number of edges = 20/2 = 10**

(Such a graph is a disjoint union of cycles, e.g. one 10-cycle, or two 5-cycles, etc.)

---

**Q15. Is G an Euler graph? Find the Eulerian circuit**

*Method:*
1. **Verify Euler graph:** compute the degree of every vertex in G. If G is connected and every vertex has even degree, G is Eulerian.
2. **Find the circuit:** starting from any vertex, use **Fleury's algorithm** (or Hierholzer's algorithm) — repeatedly walk along an unused edge that is not a "bridge" (unless it's the only option), removing each edge as you traverse it, until every edge has been used exactly once and you return to the start.

Apply step 1 to your figure's vertex degrees to confirm it's Eulerian, then trace out the sequence of vertices using step 2.

---

**Q16. Are G₁ and G₂ isomorphic?**

*Method — a 4-step isomorphism check:*
1. Same number of vertices? Same number of edges?
2. Same **degree sequence** (sorted list of vertex degrees)?
3. Same cycle structure (e.g., matching number/length of triangles, 4-cycles, etc.)?
4. If all of the above match, attempt to construct an explicit bijection f: V(G₁)→V(G₂) mapping vertices of matching degree to each other, and verify that every edge of G₁ maps to an edge of G₂ (and non-edges map to non-edges).

If you can build such an f consistently, **G₁ ≅ G₂** and f is the vertex correspondence; if at any step the invariants (degree sequence, edge count, cycle lengths) differ, the graphs are **not isomorphic**.


---

# UNIT 6 — Posets & Lattices

**Q1. Define Lattice; is (P(S), ⊆) a lattice for S={1,2,3}?**

A **lattice** is a poset (P, ≤) in which every pair of elements a, b has both a **least upper bound** (join, a∨b) and a **greatest lower bound** (meet, a∧b) within P.

For S={1,2,3}, P(S) is the power set (8 subsets), ordered by ⊆. For any two subsets A, B ∈ P(S):
- Join: A∨B = A∪B (also in P(S))
- Meet: A∧B = A∩B (also in P(S))

Both always exist and lie in P(S), so **(P(S), ⊆) is a lattice** (in fact, the Boolean lattice B₃).

---

**Q2. Hasse diagrams of D24, D15, D30 (divisors under "divides")**

**D15** = {1, 3, 5, 15} — covering relations: 1<3, 1<5, 3<15, 5<15.
```
      15
     /  \
    3    5
     \  /
      1
```
(A simple "diamond".)

**D30** = {1,2,3,5,6,10,15,30} (30 = 2·3·5 is squarefree, so this lattice is isomorphic to the Boolean cube B₃). Covering relations: 1<2, 1<3, 1<5, 2<6, 2<10, 3<6, 3<15, 5<10, 5<15, 6<30, 10<30, 15<30.
```
              30
           /   |   \
         6    10    15
        / \   / \   / \
       2   3-'   `-5   (2 covers 1; 3 covers 1; 5 covers 1)
        \   \      /
             1
```
(Structurally a cube: bottom 1, three atoms 2,3,5, three "co-atoms" 6,10,15, top 30.)

**D24** = {1,2,3,4,6,8,12,24} (24 = 2³·3). This is the product of a 4-element chain (1,2,4,8) with a 2-element chain (1,3) — a 4×2 grid. Covering relations: 1<2, 2<4, 4<8 (powers of 2); 1<3, 2<6, 4<12, 8<24 (multiply by 3); 3<6, 6<12, 12<24.
```
 8 —— 24
 |     |
 4 —— 12
 |     |
 2 ——  6
 |     |
 1 ——  3
```
(Each vertical edge = multiply by 2; each horizontal edge = multiply by 3.)

---

**Q3. Hasse diagram poset questions (maximal/minimal, bounds)**

*General method* (apply to your specific diagram):
- **Maximal elements:** elements with no element above them (nothing covers them, no arrows going up from them to another vertex).
- **Minimal elements:** elements with nothing below them.
- **Greatest element:** a single element that is ≥ every other element (exists only if there's one element "above" all others, i.e. only one maximal element that dominates everyone).
- **Least element:** a single element ≤ every other element.
- **Upper bounds of a set {a,b,c}:** all elements x in the poset such that x ≥ a, x ≥ b, AND x ≥ c simultaneously (trace upward from a, b, c and find the common elements reachable).
- **Least upper bound (lub / join):** the smallest element among the common upper bounds (if such a unique smallest one exists).
- **Greatest lower bound (glb / meet) of {f,g,h}:** the largest element among the common lower bounds of f, g, h (elements y with y ≤ f, y ≤ g, y ≤ h simultaneously, then take the greatest such y).

Apply these definitions directly by tracing the up-sets/down-sets of a, b, c (and f, g, h) in your Hasse diagram to get the concrete answer.

---

**Q6. Poset (ℤ⁺, |): are 3 and 9 comparable? Are 5 and 7?**

- 3 and 9: since 3 | 9 (9 = 3×3), they **are comparable** (3 ≤ 9 in this order).
- 5 and 7: neither divides the other ⟹ **not comparable**.

---

**Q7. Is ⊆ a partial order on P(S), S={a,b,c}?**

Yes. Set inclusion is:
- **Reflexive:** A ⊆ A for all A.
- **Antisymmetric:** if A⊆B and B⊆A then A=B.
- **Transitive:** if A⊆B and B⊆C then A⊆C.

All three properties hold, so **⊆ is a partial order on P(S)**.

---

**Q8. A={4,9,16,36}, is "divides" a partial order?**

Check the 3 properties (restricted to this set):
- **Reflexive:** each element divides itself. ✓
- **Antisymmetric:** if a|b and b|a with a,b positive, then a=b. ✓ (holds generally for divisibility on positive integers)
- **Transitive:** if a|b and b|c then a|c. ✓

**Yes, "divides" is a partial order on A.**

---

**Q9. A = {1,2,3,5,6,10,15,30} ordered by divisibility — comparable / non-comparable pairs**

(Note: this is exactly the divisor set of 30 from Q2's D30 lattice.)

**Comparable pairs** (a|b or b|a), 19 total:
(1,2) (1,3) (1,5) (1,6) (1,10) (1,15) (1,30) — 1 is comparable to everything
(2,6) (2,10) (2,30)
(3,6) (3,15) (3,30)
(5,10) (5,15) (5,30)
(6,30) (10,30) (15,30)

**Non-comparable pairs**, 9 total:
(2,3) (2,5) (2,15) (3,5) (3,10) (5,6) (6,10) (6,15) (10,15)

(Total pairs = C(8,2) = 28 = 19 + 9 ✓)

---

**Q11. Is R = {(1,1),(2,2),(3,3),(1,2),(2,3),(1,3)} on A={1,2,3} a poset?**

- **Reflexive:** (1,1),(2,2),(3,3) all present. ✓
- **Antisymmetric:** no pair (a,b) and (b,a) both present for a≠b. ✓
- **Transitive:** (1,2)&(2,3)⟹(1,3) ✓ present; all other combinations trivially fine.

**Yes, R is a partial order** (in fact, it's just the usual "≤" relation on {1,2,3}).

---

**Q12. Hasse diagram for (D12, |)**

D12 = {1,2,3,4,6,12}. Covering relations: 1<2, 1<3, 2<4, 2<6, 3<6, 4<12, 6<12.
```
     12
    /  \
   4    6
   |   / \
   2--'   3
    \    /
      1
```

---

**Q13. Hasse diagram of ({1,2,3,6,12}, |)**

Covering relations (immediate divisibility only, skipping any element that provides an intermediate step): 1<2, 1<3, 2<6, 3<6, 6<12.
(Note: 2<12 and 3<12 and 1<6, 1<12 all hold but are **not** covering relations since they pass through an intermediate element already in the set.)
```
       12
        |
        6
       / \
      2   3
       \ /
        1
```

---

**Q14. Maximal, minimal, greatest, least elements in a poset**

- **Maximal element:** an element m ∈ P such that there is no x ∈ P with m < x (nothing strictly above it). A poset can have several maximal elements.
- **Minimal element:** an element m ∈ P such that there is no x ∈ P with x < m (nothing strictly below it). A poset can have several minimal elements.
- **Greatest element:** a single element g ∈ P such that x ≤ g for **every** x ∈ P. If it exists, it's unique, and it is automatically the only maximal element.
- **Least element:** a single element l ∈ P such that l ≤ x for **every** x ∈ P. If it exists, it's unique, and it is automatically the only minimal element.

---

**Q15. A={2,3,4,6,12} under divisibility — maximal & minimal elements**

Divisibility relations within A: 2|4, 2|6, 2|12, 3|6, 3|12, 4|12, 6|12.

- **Minimal elements** (nothing in A divides them, other than themselves): 2 and 3 — nothing else in A divides either of them. **Minimal = {2, 3}**
- **Maximal elements** (they don't divide anything else in A): 12 — it doesn't divide any larger element in A (there is none). Is 12 the only one? 4 divides 12, so 4 is not maximal; 6 divides 12, so 6 is not maximal. **Maximal = {12}**

(Since there's a unique maximal element that everything divides into, 12 is actually also the **greatest element** of this poset; there is no unique least element since {2,3} are both minimal and neither divides the other.)

