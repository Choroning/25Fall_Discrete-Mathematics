# Chapter 13 — Modular Arithmetic and RSA

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16

> **Learning Objectives:**
> 1. Prove that congruence is preserved by addition, subtraction, and multiplication, and compute modulo n while reducing intermediate results
> 2. Compute powers with large exponents modulo n by repeated squaring
> 3. Find greatest common divisors with the Euclidean algorithm and explain its correctness, and find the coefficients of Bézout's identity with the extended Euclidean algorithm
> 4. Prove the condition under which an inverse modulo n exists, compute inverses, and solve linear congruences
> 5. Prove Fermat's little theorem and apply it to the computation of powers
> 6. Carry out RSA key generation, encryption, and decryption, and explain why decryption works and what the security of RSA rests on and where it ends

---

## Table of Contents

- [1. The Arithmetic of Congruences](#1-the-arithmetic-of-congruences)
  - [1.1 Congruence and Remainders](#11-congruence-and-remainders)
  - [1.2 Addition, Subtraction, Multiplication, and Congruence](#12-addition-subtraction-multiplication-and-congruence)
  - [1.3 Reducing Intermediate Results](#13-reducing-intermediate-results)
  - [1.4 Repeated Squaring](#14-repeated-squaring)
- [2. Greatest Common Divisors and the Euclidean Algorithm](#2-greatest-common-divisors-and-the-euclidean-algorithm)
  - [2.1 Greatest Common Divisors and Relatively Prime Integers](#21-greatest-common-divisors-and-relatively-prime-integers)
  - [2.2 The Euclidean Algorithm](#22-the-euclidean-algorithm)
  - [2.3 The Extended Euclidean Algorithm and Bézout's Identity](#23-the-extended-euclidean-algorithm-and-bézouts-identity)
  - [2.4 Euclid's Lemma](#24-euclids-lemma)
- [3. Inverses Modulo n](#3-inverses-modulo-n)
  - [3.1 Definition and Existence of Inverses](#31-definition-and-existence-of-inverses)
  - [3.2 Computing Inverses](#32-computing-inverses)
  - [3.3 The Cancellation Law and Linear Congruences](#33-the-cancellation-law-and-linear-congruences)
- [4. Fermat's Little Theorem](#4-fermats-little-theorem)
  - [4.1 Statement of the Theorem](#41-statement-of-the-theorem)
  - [4.2 Proof of the Theorem](#42-proof-of-the-theorem)
  - [4.3 Reducing Exponents](#43-reducing-exponents)
- [5. RSA Public-Key Cryptography](#5-rsa-public-key-cryptography)
  - [5.1 Public-Key Cryptography](#51-public-key-cryptography)
  - [5.2 Key Generation, Encryption, and Decryption](#52-key-generation-encryption-and-decryption)
  - [5.3 RSA with Small Numbers](#53-rsa-with-small-numbers)
  - [5.4 Why Decryption Works](#54-why-decryption-works)
  - [5.5 The Basis and Limits of Security](#55-the-basis-and-limits-of-security)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. The Arithmetic of Congruences

### 1.1 Congruence and Remainders

The hour hand of a clock returns to the same position every 12 hours. Five hours after 10 o'clock the hand points to 3, not to 15, because 15 and 3 leave the same remainder on division by 12. Computing in this way, looking only at the remainders of integers on division by a fixed positive integer $n$, is called **modular arithmetic**. The fixed integer $n$ is the modulus of Section 5.2 of Chapter 4, and the relation of having the same remainder is congruence modulo $n$ from Section 3.5 of Chapter 8.

As shown in Section 3.5 of Chapter 8, the following three conditions are equivalent for integers $a$ and $b$ and a positive integer $n$. This chapter uses whichever of the three is convenient for the computation at hand.

| Condition | Meaning |
|:-----|:-----|
| $a \equiv b \pmod{n}$ | The definition of congruence, which means $n \mid (a - b)$ |
| $a = b + kn$ for some integer $k$ | The definition of divisibility (Section 4.1 of Chapter 4) written out |
| $a \bmod n = b \bmod n$ | The two numbers leave the same remainder on division by $n$ |

*Table 1. Three equivalent conditions for congruence modulo n*

Writing $a = nq + r$ with $0 \le r < n$ by the quotient-remainder theorem (Section 5.1 of Chapter 4) gives $a - r = nq$, so $a \equiv r \pmod{n}$. That is, every integer is congruent to its own remainder $a \bmod n$, and is congruent to exactly one of $0, 1, \ldots, n - 1$.

> **Caution:** $a \bmod n$ and $a \equiv b \pmod{n}$ are different kinds of things. The former is a single **number** from 0 through $n - 1$, and the latter is a **statement** that is true or false. For example, $17 \bmod 5$ is the number 2, whereas $17 \equiv 2 \pmod{5}$, $17 \equiv 12 \pmod{5}$, and $17 \equiv -3 \pmod{5}$ are all true statements.

### 1.2 Addition, Subtraction, Multiplication, and Congruence

Congruence is useful for computation because, as with an equation, the same operation can be applied to both sides.

> **Key Point:** **Theorem (Congruence and Operations).** If $n$ is a positive integer and the integers $a, b, c, d$ satisfy $a \equiv b \pmod{n}$ and $c \equiv d \pmod{n}$, then the following hold. (1) $a + c \equiv b + d \pmod{n}$, (2) $a - c \equiv b - d \pmod{n}$, (3) $ac \equiv bd \pmod{n}$, (4) $a^k \equiv b^k \pmod{n}$ for every integer $k \ge 0$.

**Proof.** By the second condition of Table 1, there are integers $s$ and $t$ with $a = b + sn$ and $c = d + tn$. Adding and subtracting the two equations gives $a + c = (b + d) + (s + t)n$ and $a - c = (b - d) + (s - t)n$, and since $s + t$ and $s - t$ are integers, (1) and (2) hold. Multiplying the two equations gives the following.

```math
ac = (b + sn)(d + tn) = bd + (bt + sd + stn)n
```

Since $bt + sd + stn$ is an integer, (3) holds. Part (4) is shown by mathematical induction on $k$ (Section 2.2 of Chapter 5). If $k = 0$, both sides are 1. Suppose $a^k \equiv b^k \pmod{n}$; applying (3) to this congruence and $a \equiv b \pmod{n}$ gives $a^{k+1} = a^k \cdot a \equiv b^k \cdot b = b^{k+1} \pmod{n}$. ∎

### 1.3 Reducing Intermediate Results

By the theorem above, in a computation made of additions, subtractions, and multiplications, any number may be replaced by another number congruent to it without changing the remainder of the result. In particular, every number is congruent to its own remainder (Section 1.1), so a number may be replaced by its remainder at any point of the computation.

```math
(a + b) \bmod n = \big((a \bmod n) + (b \bmod n)\big) \bmod n, \qquad ab \bmod n = \big((a \bmod n)(b \bmod n)\big) \bmod n
```

**Example (Computing with Reduced Intermediate Results).** Find $(123 \cdot 456 + 789) \bmod 7$. First replace each number by its remainder. Since $123 = 7 \cdot 17 + 4$, $456 = 7 \cdot 65 + 1$, and $789 = 7 \cdot 112 + 5$, the following holds.

```math
123 \cdot 456 + 789 \equiv 4 \cdot 1 + 5 = 9 \equiv 2 \pmod{7}
```

Hence the answer is 2. Computing without reduction gives the same answer, $123 \cdot 456 + 789 = 56877 = 7 \cdot 8125 + 2$, but with much larger numbers. If each product is replaced by its remainder on division by $n$, the intermediate values stay below $n^2$, so a computer can carry on the computation with numbers of a fixed size even when $n$ has hundreds of digits.

> **Caution:** The property does not carry over unchanged to division and to exponents. First, both sides of a congruence cannot be divided by the same number. $2 \cdot 3 \equiv 2 \cdot 0 \pmod{6}$, but $3 \not\equiv 0 \pmod{6}$. The condition under which division is allowed is treated in Section 3.3. Second, an exponent cannot be replaced by a number congruent to it modulo $n$. $5 \equiv 2 \pmod{3}$, but $2^5 = 32 \equiv 2$ and $2^2 = 4 \equiv 1 \pmod{3}$, so the two values differ. The correct way to reduce exponents is treated in Section 4.3.

### 1.4 Repeated Squaring

RSA in Section 5 computes powers of the form $a^e \bmod n$, where the exponent may be a number with hundreds of digits. Multiplying by $a$ one factor at a time takes $e - 1$ multiplications, so the computation could never finish for such an exponent. **Repeated squaring** uses the fact that each squaring doubles the exponent. Squaring $a$ again and again gives $a, a^2, a^4, a^8, \ldots$ in turn, and when the exponent $e$ is written as a sum of powers of 2 (the binary notation of Section 5.2 of Chapter 2), $a^e$ is the product of some of these. For example, $117 = 64 + 32 + 16 + 4 + 1 = 1110101_2$, so the following holds.

```math
a^{117} = a^{64} \cdot a^{32} \cdot a^{16} \cdot a^{4} \cdot a^{1}
```

The following algorithm builds this product while reading the binary notation of $e$ from the lowest digit. `base` becomes the remainders of $a, a^2, a^4, \ldots$ on division by $n$ in turn, and is multiplied into `result` only when the corresponding digit of $e$ is 1. Testing whether $e$ is odd and then halving it is the same process as the binary conversion of Section 1.8 of Chapter 5.

```text
power(a, e, n):                  # computes a^e mod n, e >= 0, n >= 2
    result = 1
    base = a mod n
    while e > 0:
        if e is odd:
            result = (result * base) mod n
        base = (base * base) mod n
        e = e div 2
    return result
```

**Example (Repeated Squaring).** Find $3^{117} \bmod 19$. Each row of Table 2 is one iteration, and the last two columns are the values when that iteration ends.

| Iteration | `e` | Parity of `e` | `base` | Updated `result` | Next `base` |
|:-----|:-----|:-----|:-----|:-----|:-----|
| 1 | 117 | odd | 3 | $1 \cdot 3 = 3$ | $3^2 = 9$ |
| 2 | 58 | even | 9 | 3 | $9^2 = 81 \equiv 5$ |
| 3 | 29 | odd | 5 | $3 \cdot 5 = 15$ | $5^2 = 25 \equiv 6$ |
| 4 | 14 | even | 6 | 15 | $6^2 = 36 \equiv 17$ |
| 5 | 7 | odd | 17 | $15 \cdot 17 = 255 \equiv 8$ | $17^2 = 289 \equiv 4$ |
| 6 | 3 | odd | 4 | $8 \cdot 4 = 32 \equiv 13$ | $4^2 = 16$ |
| 7 | 1 | odd | 16 | $13 \cdot 16 = 208 \equiv 18$ | $16^2 = 256 \equiv 9$ |

*Table 2. Computing 3¹¹⁷ mod 19 by repeated squaring (all congruences are modulo 19)*

After 7 iterations $e = 0$ and the algorithm ends, with $3^{117} \bmod 19 = 18$. The five rows in which `result` is updated (iterations 1, 3, 5, 6, 7) correspond to the places $1, 4, 16, 32, 64$ that hold a 1 in the binary notation of $117$.

That the algorithm is correct is checked with a loop invariant (Section 5.2 of Chapter 5). Let $E$ be the initial exponent; then $\text{result} \cdot \text{base}^{e} \equiv a^{E} \pmod{n}$ is maintained however many iterations are run. It holds at the start because $1 \cdot (a \bmod n)^E \equiv a^E \pmod{n}$ (part (4) of the theorem of Section 1.2). If $e$ is odd, one iteration changes `result` to $\text{result} \cdot \text{base}$, `base` to $\text{base}^2$, and $e$ to $(e - 1)/2$, and reduces the two values to remainders again, so the product of the new values stays congruent modulo $n$ to $\text{result} \cdot \text{base} \cdot (\text{base}^2)^{(e-1)/2} = \text{result} \cdot \text{base}^{e}$, and the case of even $e$ is checked in the same way. At the end $e = 0$, so $\text{result} \equiv a^E \pmod{n}$.

> **Key Point:** When $E \ge 1$, the number of iterations is the number of binary digits of $E$, $\lfloor \log_2 E \rfloor + 1$ (Section 4.4 of Chapter 11), and each iteration has at most two multiplications, so there are at most $2(\lfloor \log_2 E \rfloor + 1)$ multiplications. For $E = 117$, the 116 multiplications of the one-at-a-time method drop to at most 14, and even for a 2048-bit $E$ there are at most 4096.

---

<br>

## 2. Greatest Common Divisors and the Euclidean Algorithm

### 2.1 Greatest Common Divisors and Relatively Prime Integers

An integer that divides both of two integers $a$ and $b$ is called a **common divisor** of $a$ and $b$.

> **Definition:** **Greatest common divisor.** The largest of the common divisors of two integers $a$ and $b$ that are not both 0, written $\gcd(a, b)$.

1 is always a common divisor, and a divisor of a nonzero integer cannot exceed the absolute value of that integer (Theorem 4.4.1 of Chapter 4), so there are finitely many common divisors. A largest common divisor therefore always exists. For example, the positive common divisors of 12 and 18 are 1, 2, 3, and 6, so $\gcd(12, 18) = 6$. Every nonzero integer divides 0 (Example 4.4.2 of Chapter 4), so $\gcd(a, 0) = a$ for a positive integer $a$, and for the same reason $\gcd(0, 0)$ is not defined. Divisors do not depend on sign, so $\gcd(a, b) = \gcd(\lvert a \rvert, \lvert b \rvert)$, and this section deals only with nonnegative integers.

> **Definition:** **Relatively prime.** Two integers $a$ and $b$ with $\gcd(a, b) = 1$ are called relatively prime.

> **Caution:** Being relatively prime does not mean having no common divisor, unlike the disjoint sets of Chapter 6, which have no common element. Two relatively prime integers always have the common divisor 1. Also, two relatively prime numbers need not be prime. 8 and 15 are both composite, but $\gcd(8, 15) = 1$.

If the two numbers are factored into primes (Section 4.4 of Chapter 4), the greatest common divisor can be found by collecting the common prime factors. Factoring large numbers, however, takes far too long with the known methods, and RSA in Section 5 rests on exactly this difficulty. The Euclidean algorithm finds the greatest common divisor quickly without factoring.

### 2.2 The Euclidean Algorithm

The algorithm is based on the following fact, that replacing the larger number by a remainder does not change the greatest common divisor.

**Lemma (Remainders and the Greatest Common Divisor).** For an integer $a$ and a positive integer $b$, $\gcd(a, b) = \gcd(b, a \bmod b)$.

**Proof.** Let $r = a \bmod b$; then $a = bq + r$ for some integer $q$. If $d$ divides both $a$ and $b$, there are integers $x$ and $y$ with $a = dx$ and $b = dy$, and $r = a - bq = d(x - yq)$, so $d$ also divides $r$. Conversely, if $d$ divides both $b$ and $r$, the same computation shows that $d$ also divides $a = bq + r$. Hence the set of common divisors of $a$ and $b$ equals the set of common divisors of $b$ and $r$, and the greatest elements of the two sets are equal. ∎

> **Definition:** **Linear combination.** A number of the form $xa + yb$, obtained by multiplying integers $a$ and $b$ by integers $x$ and $y$ and adding, is called a linear combination of $a$ and $b$.

The fact used in the proof above, that if $d$ divides $a$ and $b$ then it also divides every linear combination of the two numbers, is used repeatedly below.

Applying the lemma repeatedly makes the two numbers shrink quickly, and when the second number becomes 0 the answer is read off from $\gcd(a, 0) = a$. This is the **Euclidean algorithm**.

```text
gcd(a, b):                       # a, b >= 0, not both zero
    while b != 0:
        r = a mod b
        a = b
        b = r
    return a
```

**Example (The Euclidean Algorithm).** Find $\gcd(273, 119)$. Move the divisor and the remainder to the dividend and the divisor of the next line, and divide until the remainder is 0.

```math
\begin{aligned}
273 &= 119 \cdot 2 + 35 \\
119 &= 35 \cdot 3 + 14 \\
35 &= 14 \cdot 2 + 7 \\
14 &= 7 \cdot 2 + 0
\end{aligned}
```

By the lemma, $\gcd(273, 119) = \gcd(119, 35) = \gcd(35, 14) = \gcd(14, 7) = \gcd(7, 0) = 7$. The last nonzero remainder is the greatest common divisor. Indeed, $273 = 3 \cdot 7 \cdot 13$ and $119 = 7 \cdot 17$, so the only common prime factor is 7.

**Correctness of the algorithm.** Two things must be shown. First, the answer is right. Let $A$ and $B$ be the initial inputs; by the lemma, $\gcd(a, b) = \gcd(A, B)$ is maintained at every iteration (a loop invariant), so the value $a = \gcd(a, 0)$ returned when the loop ends with $b = 0$ is $\gcd(A, B)$. Second, the loop always ends. The new $b$ is $a \bmod b$, so it is smaller than the previous $b$ and nonnegative. If $b$ kept decreasing forever without reaching 0, the set of values taken by $b$ would be a set of nonnegative integers with no least element, contradicting the well-ordering principle (Section 4.4 of Chapter 5).

**Speed of the algorithm.** If $0 < b \le a$, then $a \bmod b < a/2$. If $b \le a/2$, the remainder is less than $b$ and hence less than $a/2$, and if $b > a/2$, the quotient is 1 and the remainder is $a - b < a/2$. The algorithm changes $(a, b)$ to $(b, r)$ and then to $(r, b \bmod r)$, so every two iterations the first number drops below half. Hence, when $a \ge b$, there are at most $2 \log_2 a + 1$ iterations [1]. For two 2048-bit numbers this is at most 4,097 iterations, incomparably faster than testing candidate divisors one by one. In the notation of Chapter 11, the number of iterations is $O(\log a)$.

### 2.3 The Extended Euclidean Algorithm and Bézout's Identity

Every remainder of the Euclidean algorithm is a linear combination of the two initial numbers $a$ and $b$. In the example of Section 2.2, the first line is $35 = 273 - 2 \cdot 119$, and the second line is $14 = 119 - 3 \cdot 35 = 119 - 3(273 - 2 \cdot 119) = -3 \cdot 273 + 7 \cdot 119$. The **extended Euclidean algorithm** records these coefficients along with the remainders.

Each row holds a remainder $r_i$ and integers $s_i$ and $t_i$ satisfying $r_i = s_i a + t_i b$. The first two rows are $a = 1 \cdot a + 0 \cdot b$ and $b = 0 \cdot a + 1 \cdot b$. From the next row on, find the quotient $q_i = r_{i-2} \text{ div } r_{i-1}$ from the remainders of the two rows just above, and apply the same rule to all three columns.

```math
r_i = r_{i-2} - q_i r_{i-1}, \qquad s_i = s_{i-2} - q_i s_{i-1}, \qquad t_i = t_{i-2} - q_i t_{i-1}
```

The formula for $r_i$ finds the remainder of $r_{i-2}$ on division by $r_{i-1}$, so the $r_i$ column is exactly the remainders of the Euclidean algorithm.

**Example (The Extended Euclidean Algorithm).** Fill in the table for $a = 273$ and $b = 119$.

| $i$ | $q_i$ | $r_i$ | $s_i$ | $t_i$ | Check: $s_i \cdot 273 + t_i \cdot 119$ |
|:-----|:-----|:-----|:-----|:-----|:-----|
| 0 | | 273 | 1 | 0 | $273$ |
| 1 | | 119 | 0 | 1 | $119$ |
| 2 | 2 | 35 | $1 - 2 \cdot 0 = 1$ | $0 - 2 \cdot 1 = -2$ | $273 - 238 = 35$ |
| 3 | 3 | 14 | $0 - 3 \cdot 1 = -3$ | $1 - 3 \cdot (-2) = 7$ | $-819 + 833 = 14$ |
| 4 | 2 | 7 | $1 - 2 \cdot (-3) = 7$ | $-2 - 2 \cdot 7 = -16$ | $1911 - 1904 = 7$ |
| 5 | 2 | 0 | | | |

*Table 3. The extended Euclidean algorithm for a = 273, b = 119*

Row 4, just before the remainder becomes 0, gives $\gcd(273, 119) = 7 = 7 \cdot 273 + (-16) \cdot 119$.

> **Key Point:** **Theorem (Bézout's Identity).** For integers $a$ and $b$ that are not both 0, there exist integers $s$ and $t$ with $\gcd(a, b) = sa + tb$.

**Proof.** First consider nonnegative $a$ and $b$. If $b = 0$, then $\gcd(a, 0) = a = 1 \cdot a + 0 \cdot b$. If $b > 0$, build the table above. That $r_i = s_i a + t_i b$ in every row is shown by strong mathematical induction on $i$ (Section 4.1 of Chapter 5). It holds in rows 0 and 1 by definition. Suppose it holds in rows $i - 2$ and $i - 1$; then it also holds in row $i$, as follows.

```math
r_i = r_{i-2} - q_i r_{i-1} = (s_{i-2} a + t_{i-2} b) - q_i (s_{i-1} a + t_{i-1} b) = s_i a + t_i b
```

As seen in Section 2.2, the last nonzero remainder is $\gcd(a, b)$, so the $s_i$ and $t_i$ of that row are the required coefficients. If $a$ or $b$ is negative, find the coefficients for $\lvert a \rvert$ and $\lvert b \rvert$ and then change the sign of the coefficient of the negative one. ∎

**Corollary (A Test for Relatively Prime Integers).** Integers $a$ and $b$ are relatively prime if, and only if, there exist integers $s$ and $t$ with $sa + tb = 1$.

**Proof.** If they are relatively prime, then $\gcd(a, b) = 1$ in Bézout's identity, so such $s$ and $t$ exist. Conversely, if $sa + tb = 1$, a positive common divisor $d$ of $a$ and $b$ also divides the linear combination $sa + tb = 1$, so $d = 1$ (Theorem 4.4.2 of Chapter 4). ∎

> **Caution:** The converse direction of the corollary can be used only when the value is 1. All that the equation $sa + tb = c$ shows is that $\gcd(a, b)$ divides $c$. For example, $2 \cdot 5 + (-1) \cdot 4 = 6$, but $\gcd(5, 4)$ is 1, not 6. Also, the coefficients are not unique. $7 = 7 \cdot 273 - 16 \cdot 119$, and also $7 = (7 - 17) \cdot 273 + (-16 + 39) \cdot 119 = -10 \cdot 273 + 23 \cdot 119$.

### 2.4 Euclid's Lemma

An important fact about divisibility follows from Bézout's identity. In general, $a \mid bc$ does not mean that $a$ divides $b$ or $c$. $6 \mid 3 \cdot 4$, but 6 divides neither 3 nor 4. The conclusion changes, however, when $a$ is relatively prime to $b$.

> **Key Point:** **Theorem (Euclid's Lemma).** For integers $a, b, c$, if $a \mid bc$ and $\gcd(a, b) = 1$, then $a \mid c$.

**Proof.** Since $\gcd(a, b) = 1$, there are integers $s$ and $t$ with $sa + tb = 1$. Multiplying both sides by $c$ gives $c = sac + tbc$. $a$ divides $sac$, and since $a \mid bc$, it also divides $tbc$. Hence $a$ divides the sum of the two numbers, $c$. ∎

**Corollary 1 (A Prime Dividing a Product).** If $p$ is prime and $p \mid bc$, then $p \mid b$ or $p \mid c$.

**Proof.** Suppose $p \nmid b$. The only positive divisors of $p$ are 1 and $p$, and $p$ is not a divisor of $b$, so $\gcd(p, b) = 1$. By Euclid's lemma, $p \mid c$. ∎

Applying the same argument repeatedly shows that when a prime $p$ divides a product of several integers, it divides at least one of them.

**Corollary 2 (The Product of Two Relatively Prime Divisors).** If $a \mid c$, $b \mid c$, and $\gcd(a, b) = 1$, then $ab \mid c$.

**Proof.** Since $a \mid c$, there is an integer $k$ with $c = ak$. Since $b \mid ak$ and $\gcd(b, a) = 1$, Euclid's lemma gives $b \mid k$, that is, there is an integer $l$ with $k = bl$. Hence $c = abl$ and $ab \mid c$. ∎

Without the condition of being relatively prime, Corollary 2 does not hold. $4 \mid 12$ and $6 \mid 12$, but $24 \nmid 12$. This corollary is used in Section 5.4 to combine results for two primes $p$ and $q$ into a result modulo $pq$.

---

<br>

## 3. Inverses Modulo n

### 3.1 Definition and Existence of Inverses

For real numbers, dividing by 3 is multiplying by the reciprocal $1/3$ of 3. The integers have no $1/3$, but in computation modulo $n$ there may be an integer that plays the role of a reciprocal. For example, $3 \cdot 5 = 15 \equiv 1 \pmod{7}$, so modulo 7, multiplying by 5 is the same as dividing by 3.

> **Definition:** **Inverse modulo n.** For an integer $a$ and an integer $n$ that is at least 2, an integer $x$ satisfying $ax \equiv 1 \pmod{n}$ is called an inverse, or multiplicative inverse, of $a$ modulo $n$. The one with $0 \le x < n$ is written $a^{-1} \bmod n$.

Not every number has an inverse. Modulo 9, the multiples of 6 are $0, 6, 12 \equiv 3, 18 \equiv 0, \ldots$, repeating only 0, 3, and 6, and none of them is congruent to 1.

> **Key Point:** **Theorem (Existence and Uniqueness of Inverses).** An inverse of $a$ modulo $n$ exists if, and only if, $\gcd(a, n) = 1$. If an inverse exists, all inverses are congruent to one another modulo $n$.

**Proof.** If $\gcd(a, n) = 1$, then by Bézout's identity there are integers $s$ and $t$ with $sa + tn = 1$. Since $sa - 1 = -tn$ is divisible by $n$, $sa \equiv 1 \pmod{n}$, and $s$ is an inverse. Conversely, if $ax \equiv 1 \pmod{n}$, there is an integer $k$ with $ax - 1 = kn$, so $xa + (-k)n = 1$, and $\gcd(a, n) = 1$ by the corollary of Section 2.3. For uniqueness, if $x$ and $y$ are both inverses, then $x \equiv x(ay) = (xa)y \equiv y \pmod{n}$. ∎

Hence $a^{-1} \bmod n$ is unique when it exists. 6 has no inverse modulo 9 because $\gcd(6, 9) = 3$.

### 3.2 Computing Inverses

The proof above also shows how to find an inverse. Applying the extended Euclidean algorithm to $a$ and $n$ gives $sa + tn = 1$, and the coefficient $s$ of $a$ is an inverse. If $s$ is negative or at least $n$, replace it by $s \bmod n$.

**Example (Finding an Inverse).** Find $13^{-1} \bmod 120$. Put the larger number in the first row and build the table with $a = 120$ and $b = 13$.

| $i$ | $q_i$ | $r_i$ | $s_i$ | $t_i$ |
|:-----|:-----|:-----|:-----|:-----|
| 0 | | 120 | 1 | 0 |
| 1 | | 13 | 0 | 1 |
| 2 | 9 | 3 | 1 | $-9$ |
| 3 | 4 | 1 | $-4$ | 37 |
| 4 | 3 | 0 | | |

*Table 4. The extended Euclidean algorithm for 120 and 13*

Row 3 gives $1 = -4 \cdot 120 + 37 \cdot 13$. Hence $\gcd(13, 120) = 1$ and $13 \cdot 37 \equiv 1 \pmod{120}$, so $13^{-1} \bmod 120 = 37$. As a check, $13 \cdot 37 = 481 = 4 \cdot 120 + 1$. This value is used again in Section 5.3.

> **Caution:** The coefficient to read from the table is the one that belongs to the number whose inverse is wanted. In the example above, 13 was placed in the second row, so the 37 in the $t$ column must be read, and the $-4$ in the $s$ column is the coefficient of 120. Also, if the last remainder is not 1, the two numbers are not relatively prime and there is no inverse.

### 3.3 The Cancellation Law and Linear Congruences

When an inverse exists, both sides of a congruence can be divided. This is the condition postponed in the caution box of Section 1.3.

**Theorem (Cancellation Law).** If $\gcd(c, n) = 1$ and $ca \equiv cb \pmod{n}$, then $a \equiv b \pmod{n}$.

**Proof.** Let $x$ be an inverse of $c$ and multiply both sides by it; then $a \equiv (xc)a = x(ca) \equiv x(cb) = (xc)b \equiv b \pmod{n}$. ∎

A **linear congruence** $ax \equiv b \pmod{n}$ is solved in the same way. If $\gcd(a, n) = 1$, multiplying both sides by the inverse of $a$ gives $x \equiv a^{-1} b \pmod{n}$, and substituting this value shows that it is indeed a solution. For example, the solution of $13x \equiv 5 \pmod{120}$ is $x \equiv 37 \cdot 5 = 185 \equiv 65 \pmod{120}$. As a check, $13 \cdot 65 = 845 = 7 \cdot 120 + 5$. The solution is not a single number but every integer congruent to 65, that is, all integers of the form $65 + 120k$.

---

<br>

## 4. Fermat's Little Theorem

### 4.1 Statement of the Theorem

When the modulus is prime, powers show a clear pattern. Computing the powers of 3 modulo 7 in turn gives $3^1 \equiv 3$, $3^2 \equiv 2$, $3^3 \equiv 6$, $3^4 \equiv 4$, $3^5 \equiv 5$, and $3^6 \equiv 1$. The sixth power returns to 1. With the base changed to 2, 4, 5, or 6, the sixth power is still always congruent to 1.

> **Key Point:** **Theorem (Fermat's Little Theorem).** If $p$ is prime and $a$ is an integer not divisible by $p$, then $a^{p-1} \equiv 1 \pmod{p}$.

Multiplying both sides by $a$ gives $a^p \equiv a \pmod{p}$, and this form also holds when $p \mid a$, because both sides are then congruent to 0. Hence $a^p \equiv a \pmod{p}$ for every integer $a$.

### 4.2 Proof of the Theorem

The idea of the proof is that multiplying each of $1, 2, \ldots, p - 1$ by $a$ only changes the order of the remainders. For $p = 7$ and $a = 3$ this is shown in Table 5.

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 |
|:-----|:-----|:-----|:-----|:-----|:-----|:-----|
| $3k$ | 3 | 6 | 9 | 12 | 15 | 18 |
| $3k \bmod 7$ | 3 | 6 | 2 | 5 | 1 | 4 |

*Table 5. The numbers 1 through 6 multiplied by 3, modulo 7*

The third row contains each of the numbers 1 through 6 exactly once. Hence the product of the six numbers of the second row and the product of the six numbers of the first row are congruent modulo 7. That is, $3^6 \cdot 6! \equiv 6! \pmod{7}$, and cancelling $6!$ from both sides gives $3^6 \equiv 1 \pmod{7}$. The general proof checks that each step of this computation holds for every prime $p$.

**Proof.** Let $p$ be prime and let $a$ be an integer with $p \nmid a$. The only positive divisors of $p$ are 1 and $p$, so $\gcd(a, p) = 1$. Consider the function $f$ that sends each element $k$ of the set $S = \lbrace 1, 2, \ldots, p - 1 \rbrace$ to $ak \bmod p$.

1. **The values of $f$ lie in $S$.** If $ak \bmod p = 0$, then $p \mid ak$, and by Corollary 1 of Section 2.4, $p \mid a$ or $p \mid k$. The former contradicts the supposition, and the latter contradicts Theorem 4.4.1 of Chapter 4 because $0 < k < p$. Hence $ak \bmod p$ is from 1 through $p - 1$.
2. **$f$ is one-to-one.** If $f(i) = f(j)$ for elements $i$ and $j$ of $S$, then $ai \equiv aj \pmod{p}$, and since $\gcd(a, p) = 1$, the cancellation law gives $i \equiv j \pmod{p}$. Both $i$ and $j$ are from 1 through $p - 1$, so $i = j$.
3. **$f$ is onto.** $f$ is a one-to-one function from the finite set $S$ to $S$, so it is onto by Theorem 9.4.2 of Chapter 9. That is, $f(1), f(2), \ldots, f(p - 1)$ are $1, 2, \ldots, p - 1$ listed in a different order.

Since $ak \equiv f(k) \pmod{p}$ for each $k$, the products of all of them are also congruent by the theorem of Section 1.2.

```math
a^{p-1} \cdot (p - 1)! = (a \cdot 1)(a \cdot 2) \cdots (a \cdot (p - 1)) \equiv f(1) f(2) \cdots f(p - 1) = (p - 1)! \pmod{p}
```

$`p`$ divides none of $1, 2, \ldots, p - 1$, so by Corollary 1 it does not divide their product $(p - 1)!$ either, and therefore $\gcd((p - 1)!, p) = 1$. Cancelling $(p - 1)!$ from both sides by the cancellation law gives $a^{p-1} \equiv 1 \pmod{p}$. ∎

### 4.3 Reducing Exponents

Fermat's little theorem gives the correct way to reduce exponents for a prime modulus. Divide the exponent $e$ by $p - 1$ and write $e = (p - 1)q + r$; then the following holds when $p \nmid a$.

```math
a^e = (a^{p-1})^q \cdot a^r \equiv 1^q \cdot a^r = a^r \pmod{p}
```

That is, **for a prime modulus $p$, exponents are reduced modulo $p - 1$.** Applied to $3^{117} \bmod 19$ of Section 1.4, $117 = 18 \cdot 6 + 9$, so $3^{117} \equiv 3^9 \pmod{19}$. Since $3^9 = 19683 = 19 \cdot 1035 + 18$, the answer is 18, the same as the result of Table 2.

> **Caution:** Two conditions must be checked when the theorem is used. First, the modulus must be prime. For the composite number 15, $2^{14} = 16384 \equiv 4 \pmod{15}$, which is not 1. Second, the converse of the theorem does not hold. $2^{340} \equiv 1 \pmod{341}$, but $341 = 11 \cdot 31$ is not prime. Hence the single computation $a^{n-1} \equiv 1 \pmod{n}$ does not allow the conclusion that $n$ is prime.

---

<br>

## 5. RSA Public-Key Cryptography

### 5.1 Public-Key Cryptography

A cipher turns **plaintext** into **ciphertext** that only someone holding the key can turn back. In symmetric-key cryptography, which uses the same key for encryption and decryption, the two parties must share that key in secret before they communicate. This condition is hard to meet when communicating over the Internet with a party one has never met.

> **Definition:** **Public-key cryptography.** Cryptography that uses a pair of keys, a public key made known to everyone and a private key known only to its owner. What is encrypted with the public key can be decrypted only with the matching private key, and it must be hard to find the private key from the public key.

RSA, published by Rivest, Shamir, and Adleman in 1978, realizes this idea with powers of integers [2]. RSA rests on the difference in difficulty between two computations. Multiplying two large primes is easy, but recovering the two primes from the product alone takes far too long by any known method once the numbers are large. All of the tools prepared in the preceding sections are used here.

> **[Information Security]** RSA exponentiation is much slower than symmetric-key cryptography. Long data is therefore usually encrypted with symmetric-key cryptography, and public-key cryptography such as RSA is used to deliver that symmetric key or to produce digital signatures.

### 5.2 Key Generation, Encryption, and Decryption

The person who will receive messages generates the keys.

1. Choose two distinct large primes $p$ and $q$, and compute $n = pq$.
2. Compute $\phi = (p - 1)(q - 1)$.
3. Choose an integer $e$ with $1 < e < \phi$ and $\gcd(e, \phi) = 1$.
4. Find $d = e^{-1} \bmod \phi$, that is, the $d$ with $ed \equiv 1 \pmod{\phi}$ and $0 < d < \phi$.
5. Announce the ordered pair $(n, e)$ as the public key and keep $d$ as the private key. $p$, $q$, and $\phi$ must not be revealed either.

Plaintext is represented as an integer $m$ with $0 \le m < n$. Encryption and decryption are one exponentiation each.

```math
c = m^e \bmod n \quad (\text{encryption}), \qquad m = c^d \bmod n \quad (\text{decryption})
```

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over R: Choose p, q and make n, e, d
    R->>S: Public key (n, e)
    Note over S: c = m^e mod n
    S->>R: Ciphertext c
    Note over R: m = c^d mod n
```

*Figure 1. The message flow of RSA (only n, e, and c pass over the channel)*

Each step is carried out with an algorithm from the preceding sections.

| Step | Who | Computation | Method |
|:-----|:-----|:-----|:-----|
| Choosing $e$ | Receiver | Checking $\gcd(e, \phi) = 1$ | Euclidean algorithm (Section 2.2) |
| Finding $d$ | Receiver | $e^{-1} \bmod \phi$ | Extended Euclidean algorithm (Section 3.2) |
| Encryption | Sender | $m^e \bmod n$ | Repeated squaring (Section 1.4) |
| Decryption | Receiver | $c^d \bmod n$ | Repeated squaring (Section 1.4) |

*Table 6. The steps of RSA and the algorithms used for their computations*

The condition $\gcd(e, \phi) = 1$ of step 3 is the condition for the inverse $d$ of step 4 to exist (Section 3.1). Encryption uses only public values, so anyone can produce ciphertext, but decryption requires $d$.

The same key pair is also used for **digital signatures**. The owner of the private key computes $s = m^d \bmod n$ and sends it with $m$, and the recipient computes $s^e \bmod n$ with the public key and checks that it equals $m$. The signature rests on the fact that only someone who knows $d$ can produce such an $s$ [2].

### 5.3 RSA with Small Numbers

Small primes are used so that the computation can be followed by hand. Real RSA does the same computation with numbers of hundreds of digits.

**Example (RSA Key Generation, Encryption, and Decryption).**

**Key generation.** Let $p = 11$ and $q = 13$; then $n = 143$ and $\phi = 10 \cdot 12 = 120$. Choose $e = 13$; by the example of Section 3.2, $\gcd(13, 120) = 1$ and $d = 13^{-1} \bmod 120 = 37$. The public key is $(143, 13)$ and the private key is 37.

**Encryption.** For the plaintext $m = 85$, the sender computes $c = 85^{13} \bmod 143$ by repeated squaring.

| Iteration | `e` | Parity of `e` | `base` | Updated `result` | Next `base` |
|:-----|:-----|:-----|:-----|:-----|:-----|
| 1 | 13 | odd | 85 | $1 \cdot 85 = 85$ | $85^2 = 7225 \equiv 75$ |
| 2 | 6 | even | 75 | 85 | $75^2 = 5625 \equiv 48$ |
| 3 | 3 | odd | 48 | $85 \cdot 48 = 4080 \equiv 76$ | $48^2 = 2304 \equiv 16$ |
| 4 | 1 | odd | 16 | $76 \cdot 16 = 1216 \equiv 72$ | $16^2 = 256 \equiv 113$ |

*Table 7. Computing the encryption 85¹³ mod 143 (all congruences are modulo 143)*

The ciphertext is $c = 72$.

**Decryption.** The receiver computes $72^{37} \bmod 143$ in the same way. Since $37 = 100101_2$, there are six iterations. `base` is 72, 36, 9, 81, 126, 3 in turn, and `result` changes at iterations 1, 3, and 6, where $e$ is odd, to $72$, $72 \cdot 9 = 648 \equiv 76$, and $76 \cdot 3 = 228 \equiv 85$. The result is 85, the same as the original plaintext.

### 5.4 Why Decryption Works

It is no accident that the plaintext came back in Section 5.3.

> **Key Point:** **Theorem (Correctness of RSA).** If $p$ and $q$ are distinct primes, $n = pq$, and $e$ and $d$ are positive integers with $ed \equiv 1 \pmod{(p - 1)(q - 1)}$, then $(m^e)^d \equiv m \pmod{n}$ for every integer $m$.

**Proof.** Since $ed \equiv 1 \pmod{(p - 1)(q - 1)}$ and $ed \ge 1$, there is an integer $k \ge 0$ with $ed = 1 + k(p - 1)(q - 1)$. First, $m^{ed} \equiv m$ modulo $p$ is shown in two cases.

- **Case 1 ($`p \nmid m`$):** By Fermat's little theorem, $m^{p-1} \equiv 1 \pmod{p}$, so the following holds.

```math
m^{ed} = m \cdot \left(m^{p-1}\right)^{k(q-1)} \equiv m \cdot 1^{k(q-1)} = m \pmod{p}
```

- **Case 2 ($`p \mid m`$):** Since $m \equiv 0 \pmod{p}$ and $ed \ge 1$, $m^{ed} \equiv 0 \equiv m \pmod{p}$.

In either case $p \mid (m^{ed} - m)$. The same argument with $p$ and $q$ interchanged gives $q \mid (m^{ed} - m)$. $p$ and $q$ are distinct primes, so $\gcd(p, q) = 1$, and by Corollary 2 of Section 2.4, $pq \mid (m^{ed} - m)$. That is, $(m^e)^d = m^{ed} \equiv m \pmod{n}$. ∎

Plaintext satisfies $0 \le m < n$, so $c^d \bmod n$ is the number that is congruent to $m$ and lies in the same range, that is, $m$ itself. The roles of $e$ and $d$ in the proof are symmetric, so $(m^d)^e \equiv m \pmod{n}$ also holds, and this is the signature check of Section 5.2.

> **Caution:** The relation $ed \equiv 1$ between the exponents is modulo $(p - 1)(q - 1)$, not modulo $n$. This is because, as seen in Section 4.3, exponents for a prime modulus $p$ are reduced modulo $p - 1$. In the example of Section 5.3, $13 \cdot 37 = 481$ is congruent to 1 modulo 120 because $481 = 4 \cdot 120 + 1$, but it is not congruent to 1 modulo 143 because $481 = 3 \cdot 143 + 52$.

### 5.5 The Basis and Limits of Security

An eavesdropper knows the public key $(n, e)$ and the ciphertext $c$. $d$ is found at once by the method of Section 3.2 when $\phi$ is known, and $\phi$ is computed at once from $p$ and $q$. The $n = 143$ of Section 5.3 is soon factored as $11 \cdot 13$ by trying the primes 2, 3, 5, 7, and 11 in turn, so anyone can obtain $\phi = 120$ and $d = 37$. A small $n$ protects nothing.

Conversely, revealing $\phi$ is the same as revealing $p$ and $q$. Since $\phi = (p - 1)(q - 1) = n - (p + q) + 1$, it follows that $p + q = n - \phi + 1$, and $p$ and $q$ are two numbers whose sum and product are known, so they are the two roots of the quadratic equation $x^2 - (p + q)x + n = 0$. For $n = 143$ and $\phi = 120$, $p + q = 24$ and $x^2 - 24x + 143 = (x - 11)(x - 13)$. This is why $\phi$ must be hidden in step 5 of key generation.

The security of RSA therefore rests on the difficulty of factoring a large $n$. This is not a proved fact but an assumption based on the experience that no fast algorithm has been found despite long study. The 2020 NIST recommendation rates RSA with a 2048-bit $n$ at a security strength of 112 bits and RSA with a 3072-bit $n$ at 128 bits, and calls for a strength of at least 128 bits for newly protected data from 2031 on. Here a security strength of $k$ bits means that the work of the best attack is comparable to trying all $2^k$ keys of $k$ bits [3].

> **Caution:** **Textbook RSA.** RSA that uses the formulas of Section 5.2 as they stand is not secure. The same plaintext always becomes the same ciphertext, so when there are few candidate plaintexts, an eavesdropper encrypts the candidates with the public key and compares them with the ciphertext to learn the plaintext. Also, $(m_1 m_2)^e \equiv m_1^e \cdot m_2^e \pmod{n}$, so the product of two ciphertexts is the ciphertext of the product of the two plaintexts, and ciphertext can be altered in a meaningful way. The RSA standard (PKCS #1, RFC 8017) therefore specifies the padding scheme RSAES-OAEP, which mixes random data into the plaintext and fits it to the length of $n$ before exponentiation, and requires new applications to support it [4].

> **Note:** **Quantum computers and the standards that follow.** Shor's quantum algorithm factors integers in time polynomial in the number of digits [5]. This means that once a sufficiently large quantum computer is built, lengthening the key cannot protect RSA. In preparation, NIST published in 2024 two standards that rest on the difficulty of lattice problems instead of factoring. ML-KEM of FIPS 203 is used for key establishment, sharing a secret key over a public channel, and is approved as an alternative to RSA-based key establishment, which is vulnerable to attacks that use quantum computers [6]. ML-DSA of FIPS 204 is used for digital signatures [7].

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| If $a \equiv b \pmod{n}$, then $ac \equiv bc \pmod{n}$ for every integer $c$. | **T.** Since $c \equiv c \pmod{n}$, this follows from part (3) of the theorem of Section 1.2. |
| The Euclidean algorithm finds the greatest common divisor by factoring the two numbers into primes. | **F.** It uses only remainders of division. That no factoring is needed is the advantage of this algorithm. |
| If there are integers $a$ and $b$ with $3a + 5b = 2$, then $\gcd(a, b) = 2$. | **F.** All that follows is that $\gcd(a, b)$ divides 2. For $a = -1$ and $b = 1$, $\gcd(a, b) = 1$. |
| The inverse of 4 modulo 15 is 4. | **T.** $4 \cdot 4 = 16 \equiv 1 \pmod{15}$. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:----------|
| Modular arithmetic | Computation that looks only at remainders on division by the modulus $n$. $a \equiv b \pmod{n}$, $a = b + kn$, and $a \bmod n = b \bmod n$ are equivalent. |
| Congruence and operations | Congruence is preserved by addition, subtraction, multiplication, and powers, so values can be reduced to remainders at any point of a computation. This does not carry over unchanged to division and exponents. |
| Repeated squaring | Repeats squaring and multiplication along the binary notation of the exponent to compute $a^e \bmod n$ with at most $2(\lfloor \log_2 e \rfloor + 1)$ multiplications. |
| Greatest common divisor and relatively prime | $\gcd(a, b)$ is the largest common divisor of two numbers, and the two numbers are relatively prime if $\gcd(a, b) = 1$. |
| Euclidean algorithm | Repeats $\gcd(a, b) = \gcd(b, a \bmod b)$ until the second number is 0. The numbers drop below half every two iterations, so the number of iterations is $O(\log a)$. |
| Bézout's identity | There are integers $s$ and $t$ with $\gcd(a, b) = sa + tb$, found with the extended Euclidean algorithm. The existence of $s$ and $t$ with $sa + tb = 1$ is equivalent to being relatively prime. |
| Euclid's lemma | If $a \mid bc$ and $\gcd(a, b) = 1$, then $a \mid c$. A prime that divides a product divides one factor, and the product of two relatively prime divisors is also a divisor. |
| Inverse modulo n | An $x$ with $ax \equiv 1 \pmod{n}$, which exists only when $\gcd(a, n) = 1$. It is found as the coefficient of $a$ in the extended Euclidean algorithm. |
| Cancellation law | If $\gcd(c, n) = 1$, then $c$ can be cancelled from $ca \equiv cb \pmod{n}$. A linear congruence $ax \equiv b$ is solved by multiplying by the inverse. |
| Fermat's little theorem | If $p$ is prime and $p \nmid a$, then $a^{p-1} \equiv 1 \pmod{p}$. For a prime modulus $p$, exponents are reduced modulo $p - 1$. The converse does not hold. |
| RSA | Keys are made with $n = pq$, $\phi = (p - 1)(q - 1)$, and $ed \equiv 1 \pmod{\phi}$, encryption is $c = m^e \bmod n$, and decryption is $m = c^d \bmod n$. That decryption works is proved by showing $m^{ed} \equiv m$ modulo $p$ and modulo $q$ separately with Fermat's little theorem and combining them with the product of two relatively prime divisors. |
| Security of RSA | It rests on the assumption that factoring a large $n$ is hard. RSA with the bare formulas is not secure, so OAEP padding is used, and ML-KEM and ML-DSA were published in 2024 as standards prepared for quantum computers. |

---

<br>

## Self-Check Questions

1. **Reducing intermediate results:** Find $(17^2 \cdot 23 + 40) \bmod 9$ while reducing intermediate results.

   <details>
   <summary>Answer</summary>

   $17 \equiv 8$, $23 \equiv 5$, and $40 \equiv 4 \pmod{9}$. Since $17^2 \equiv 8^2 = 64 \equiv 1$, $17^2 \cdot 23 + 40 \equiv 1 \cdot 5 + 4 = 9 \equiv 0 \pmod{9}$. The answer is 0. Using $8 \equiv -1 \pmod{9}$ gives $17^2 \equiv (-1)^2 = 1$ more quickly.

   </details>

2. **Repeated squaring and reducing exponents:** Find $3^{45} \bmod 17$ by repeated squaring, and compare it with the value obtained by reducing the exponent with Fermat's little theorem.

   <details>
   <summary>Answer</summary>

   Since $45 = 101101_2$, there are six iterations. `base` is $3, 9, 81 \equiv 13, 169 \equiv 16, 256 \equiv 1, 1$ in turn, and `result` changes at iterations 1, 3, 4, and 6, where $e$ is odd, to $3$, $3 \cdot 13 = 39 \equiv 5$, $5 \cdot 16 = 80 \equiv 12$, and $12 \cdot 1 = 12$. The answer is 12. Since 17 is prime and $17 \nmid 3$, reducing the exponent modulo 16 with $45 = 16 \cdot 2 + 13$ gives $3^{45} \equiv 3^{13} \pmod{17}$. Since $3^{13} = 3^8 \cdot 3^4 \cdot 3^1 \equiv 16 \cdot 13 \cdot 3 = 624 = 17 \cdot 36 + 12$, the same value 12 is obtained.

   </details>

3. **The extended Euclidean algorithm:** Find $\gcd(198, 78)$, and find one pair of integers $s$ and $t$ with $\gcd(198, 78) = 198s + 78t$.

   <details>
   <summary>Answer</summary>

   Since $198 = 78 \cdot 2 + 42$, $78 = 42 \cdot 1 + 36$, $42 = 36 \cdot 1 + 6$, and $36 = 6 \cdot 6 + 0$, $\gcd(198, 78) = 6$. The $(r_i, s_i, t_i)$ of the table are $(198, 1, 0)$, $(78, 0, 1)$, $(42, 1, -2)$, $(36, -1, 3)$, and $(6, 2, -5)$ in turn. Hence $s = 2$ and $t = -5$, and as a check, $2 \cdot 198 - 5 \cdot 78 = 396 - 390 = 6$.

   </details>

4. **Inverses and linear congruences:** Find $17^{-1} \bmod 60$, and use it to solve $17x \equiv 4 \pmod{60}$. Also explain why 15 has no inverse modulo 60.

   <details>
   <summary>Answer</summary>

   $60 = 17 \cdot 3 + 9$, $17 = 9 \cdot 1 + 8$, and $9 = 8 \cdot 1 + 1$. The $(r_i, s_i, t_i)$ of the table are $(60, 1, 0)$, $(17, 0, 1)$, $(9, 1, -3)$, $(8, -1, 4)$, and $(1, 2, -7)$, so $1 = 2 \cdot 60 - 7 \cdot 17$. The coefficient of 17 is $-7$ and $-7 \bmod 60 = 53$, so $17^{-1} \bmod 60 = 53$ ($`17 \cdot 53 = 901 = 15 \cdot 60 + 1`$). The solution of the congruence is $x \equiv 53 \cdot 4 = 212 \equiv 32 \pmod{60}$, and as a check, $17 \cdot 32 = 544 = 9 \cdot 60 + 4$. Since $\gcd(15, 60) = 15 \ne 1$, 15 has no inverse by the theorem of Section 3.1.

   </details>

5. **Fermat's little theorem:** Find $7^{222} \bmod 11$. Also find two places in the proof of Section 4.2 where the supposition that $p$ is prime is used.

   <details>
   <summary>Answer</summary>

   Since 11 is prime and $11 \nmid 7$, $7^{10} \equiv 1 \pmod{11}$. Since $222 = 10 \cdot 22 + 2$, $7^{222} \equiv 7^2 = 49 \equiv 5 \pmod{11}$. In the proof, the supposition of primality is used where $\gcd(a, p) = 1$ is obtained from $p \nmid a$, where $p \mid a$ or $p \mid k$ is obtained from $p \mid ak$ (Corollary 1), and where $(p - 1)!$ is shown not to be divisible by $p$. Any two of these suffice.

   </details>

6. **Following RSA:** Make an RSA key with $p = 5$, $q = 11$, and $e = 3$ and find $d$, then encrypt the plaintext $m = 8$ and decrypt it as a check.

   <details>
   <summary>Answer</summary>

   $n = 55$ and $\phi = 4 \cdot 10 = 40$. Since $40 = 3 \cdot 13 + 1$, $1 = 40 - 13 \cdot 3$, and from the coefficient $-13$ of 3, $d = -13 \bmod 40 = 27$ ($`3 \cdot 27 = 81 = 2 \cdot 40 + 1`$). Encryption is $c = 8^3 \bmod 55 = 512 \bmod 55 = 17$ ($`512 = 9 \cdot 55 + 17`$). Decryption is $17^{27} \bmod 55$. $27 = 11011_2$, `base` is $17, 289 \equiv 14, 196 \equiv 31, 961 \equiv 26, 676 \equiv 16$ in turn, and `result` changes at iterations 1, 2, 4, and 5 to $17$, $17 \cdot 14 = 238 \equiv 18$, $18 \cdot 26 = 468 \equiv 28$, and $28 \cdot 16 = 448 \equiv 8$. The result 8 equals the plaintext.

   </details>

7. **φ and factoring:** For some RSA key, $n = 221$ and $\phi = 192$ have been revealed. Find $p$ and $q$ without factoring $n$.

   <details>
   <summary>Answer</summary>

   $p + q = n - \phi + 1 = 221 - 192 + 1 = 30$ and $pq = 221$. Hence $p$ and $q$ are the two roots of $x^2 - 30x + 221 = 0$. By the quadratic formula, $x = (30 \pm \sqrt{900 - 884})/2 = (30 \pm 4)/2$, so the two primes are 13 and 17. As a check, $13 \cdot 17 = 221$ and $12 \cdot 16 = 192$.

   </details>

8. **A condition on the public exponent:** When $p$ and $q$ are both primes that are at least 3, explain why the public exponent $e$ of RSA cannot be even.

   <details>
   <summary>Answer</summary>

   A prime that is at least 3 is odd, so $p - 1$ and $q - 1$ are even and $\phi = (p - 1)(q - 1)$ is also even. If $e$ is even, 2 is a common divisor of $e$ and $\phi$, so $\gcd(e, \phi) \ge 2$. Then, by the theorem of Section 3.1, $e$ has no inverse modulo $\phi$, so the private key $d$ cannot be made.

   </details>

---

<br>

## References

1. E. Lehman, F. T. Leighton, and A. R. Meyer, *Mathematics for Computer Science*, rev. May 18, 2015. [Online]. Available: https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/mit6_042js15_textbook.pdf
2. R. L. Rivest, A. Shamir, and L. Adleman, "A method for obtaining digital signatures and public-key cryptosystems," *Communications of the ACM*, vol. 21, no. 2, pp. 120-126, 1978.
3. E. Barker, "Recommendation for Key Management: Part 1 - General," NIST, Gaithersburg, MD, USA, NIST SP 800-57 Part 1 Rev. 5, May 2020. [Online]. Available: https://doi.org/10.6028/NIST.SP.800-57pt1r5
4. K. Moriarty, Ed., B. Kaliski, J. Jonsson, and A. Rusch, "PKCS #1: RSA Cryptography Specifications Version 2.2," RFC 8017, Nov. 2016. [Online]. Available: https://www.rfc-editor.org/rfc/rfc8017
5. P. W. Shor, "Polynomial-time algorithms for prime factorization and discrete logarithms on a quantum computer," *SIAM Journal on Computing*, vol. 26, no. 5, pp. 1484-1509, 1997.
6. NIST, "Module-Lattice-Based Key-Encapsulation Mechanism Standard," FIPS 203, Aug. 2024. [Online]. Available: https://doi.org/10.6028/NIST.FIPS.203
7. NIST, "Module-Lattice-Based Digital Signature Standard," FIPS 204, Aug. 2024. [Online]. Available: https://doi.org/10.6028/NIST.FIPS.204
