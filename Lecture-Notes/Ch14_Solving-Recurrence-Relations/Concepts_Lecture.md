# Chapter 14 — Solving Recurrence Relations

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16

> **Learning Objectives:**
> 1. Guess an explicit formula for a recurrence relation by iteration, close it with the sums of arithmetic and geometric sequences, and confirm it by mathematical induction
> 2. Recognize a second-order linear homogeneous recurrence relation with constant coefficients, write its characteristic equation, and find the roots
> 3. State the distinct-roots theorem and the single-root theorem, explain which assumption each step of the proof uses, and find an explicit formula by fixing the constants from the initial conditions
> 4. Derive the explicit formula for the Fibonacci numbers and confirm it numerically
> 5. Solve the recurrence relation $a_k = c a_{k-1} + d$, and solve a divide-and-conquer recurrence relation by using the substitution $n = 2^k$ to turn it into one whose subscript decreases by 1
> 6. Choose a suitable solution method from the form of a recurrence relation

---

## Table of Contents

- [1. Solutions of Recurrence Relations](#1-solutions-of-recurrence-relations)
  - [1.1 Why an Explicit Formula Is Needed](#11-why-an-explicit-formula-is-needed)
  - [1.2 Arithmetic and Geometric Sequences](#12-arithmetic-and-geometric-sequences)
- [2. Iteration](#2-iteration)
  - [2.1 The Procedure of Iteration](#21-the-procedure-of-iteration)
  - [2.2 Example: The Tower of Hanoi](#22-example-the-tower-of-hanoi)
  - [2.3 Example: The Number of Handshakes](#23-example-the-number-of-handshakes)
  - [2.4 Error-Prone Steps](#24-error-prone-steps)
- [3. Second-Order Linear Homogeneous Recurrence Relations with Constant Coefficients](#3-second-order-linear-homogeneous-recurrence-relations-with-constant-coefficients)
  - [3.1 Definition and Recognition](#31-definition-and-recognition)
  - [3.2 The Characteristic Equation](#32-the-characteristic-equation)
  - [3.3 The Distinct-Roots Theorem](#33-the-distinct-roots-theorem)
  - [3.4 Example: Two Distinct Roots](#34-example-two-distinct-roots)
  - [3.5 The Explicit Formula for the Fibonacci Numbers](#35-the-explicit-formula-for-the-fibonacci-numbers)
  - [3.6 The Single-Root Theorem](#36-the-single-root-theorem)
- [4. Other Forms](#4-other-forms)
  - [4.1 First-Order Nonhomogeneous Recurrence Relations](#41-first-order-nonhomogeneous-recurrence-relations)
  - [4.2 Divide-and-Conquer Recurrence Relations and the Substitution n = 2^k](#42-divide-and-conquer-recurrence-relations-and-the-substitution-n--2k)
  - [4.3 Choosing a Method by Form](#43-choosing-a-method-by-form)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Solutions of Recurrence Relations

### 1.1 Why an Explicit Formula Is Needed

Section 6 of Chapter 5 defined sequences by a recurrence relation and initial conditions. The minimum number of moves for the Tower of Hanoi is $m_1 = 1$, $m_k = 2m_{k-1} + 1$, and the Fibonacci numbers are $F_0 = F_1 = 1$, $F_k = F_{k-1} + F_{k-2}$. A recursive definition copies the structure of the problem, so it is easy to set up. However, finding $m_{64}$ requires computing the 63 terms from $m_2$ to $m_{64}$ one after another, and the definition alone does not show how fast the sequence grows.

The explicit formula of Section 1.1 of Chapter 5 settles both points. With $m_n = 2^n - 1$, the value $m_{64}$ is computed in one step, and it is immediately clear that the number of moves grows with exponential order (Section 5.5 of Chapter 11).

> **Definition:** **Solution of a recurrence relation.** An explicit formula that gives every term of a sequence defined by a recurrence relation and initial conditions. Finding this formula is called solving the recurrence relation.

Confirming that a formula is a solution takes two checks. The formula must give the values of the initial conditions, and the sequence produced by the formula must satisfy the recurrence relation. These two checks correspond to the basis step and the inductive step of mathematical induction (Section 6.1 of Chapter 5). The proof in Section 3.4 of Chapter 5 that $a_n = 2 \cdot 5^{n-1}$ solves $a_1 = 2$, $a_k = 5a_{k-1}$ has this form.

This chapter treats methods for **finding** a solution. The iteration of Section 2 works for recurrence relations that use only one preceding term, and the characteristic equation of Section 3 solves the most common form among those that use two preceding terms. Section 4 connects the two methods to the recurrence relations of algorithm analysis (Chapter 11).

### 1.2 Arithmetic and Geometric Sequences

The two simplest recurrence relations have solutions that can be written at once. Iteration turns other recurrence relations into sums of these two sequences, so they are collected here first.

> **Definition:** **Arithmetic sequence.** A sequence in which each term is obtained by adding a fixed number $d$ to the preceding term. As a recurrence relation it is $a_k = a_{k-1} + d$, and $d$ is called the common difference.

Geometric sequences were defined in Section 2.5 of Chapter 5. Each term is obtained by multiplying the preceding term by a constant factor $r$, and as a recurrence relation it is $a_k = r a_{k-1}$. The factor $r$ is called the common ratio.

| Sequence | Recurrence relation ($k \ge 1$) | Solution ($n \ge 0$) | Sum formula used in iteration |
|:-----|:-----|:-----|:-----|
| Arithmetic sequence | $a_k = a_{k-1} + d$ | $a_n = a_0 + nd$ | $1 + 2 + \cdots + n = \frac{n(n+1)}{2}$ (Theorem 5.2.1) |
| Geometric sequence | $a_k = r a_{k-1}$ | $a_n = a_0 r^n$ | $1 + r + \cdots + r^n = \frac{r^{n+1} - 1}{r - 1}$, $r \ne 1$ (Theorem 5.2.2) |

*Table 1. Recurrence relations, solutions, and sum formulas of arithmetic and geometric sequences*

Both solutions start from the initial condition and add $d$ a total of $n$ times or multiply by $r$ a total of $n$ times, and they are confirmed by mathematical induction in the form of Section 3.4 of Chapter 5.

---

<br>

## 2. Iteration

### 2.1 The Procedure of Iteration

> **Definition:** **Iteration.** A method that substitutes a recurrence relation into itself repeatedly to expand a term down to the initial condition, and then guesses an explicit formula from the pattern in the expanded expression.

Sections 4.5 and 5.3 of Chapter 11 found a pattern by tabulating the **values** of the first few terms. Chapter 11 called that computation iteration as well. In this chapter, iteration refers only to starting from $a_n$ and expanding the **expression** while lowering the subscript, because a pattern is sometimes easier to see in expressions than in values [1]. The procedure has the following five steps.

1. **Expand.** Write $a_n$ in terms of $a_{n-1}$ by the recurrence relation, and then replace that $a_{n-1}$ by its expression in $a_{n-2}$. Repeat three or four times. Do not combine the numbers; keep the shape, as in $2^2 + 2 + 1$.
2. **Write the pattern.** Express the result after $j$ substitutions in terms of $j$.
3. **Reach the initial condition.** Put in the $j$ for which the subscript $n - j$ of the remaining term equals the subscript of the initial condition.
4. **Close the sum.** Close the remaining sum with a sum formula of Table 1.
5. **Confirm.** Prove the resulting formula by mathematical induction.

Step 5 must not be skipped. The pattern of step 2 is inferred from a few lines, so it is only the inductive reasoning described in Section 2.1 of Chapter 5, not a proof. The induction proof follows the form of Sections 2 and 3.4 of Chapter 5.

### 2.2 Example: The Tower of Hanoi

Solve the recurrence relation $m_1 = 1$, $m_k = 2m_{k-1} + 1$ $(k \ge 2)$ of Section 6.3 of Chapter 5. Chapter 5 only stated that the solution is $m_n = 2^n - 1$; this section shows where that formula comes from.

**Step 1 (Expand).** Assume that $n$ is large enough and substitute three times.

```math
\begin{aligned}
m_n &= 2m_{n-1} + 1 \\
&= 2(2m_{n-2} + 1) + 1 = 2^2 m_{n-2} + 2 + 1 \\
&= 2^2(2m_{n-3} + 1) + 2 + 1 = 2^3 m_{n-3} + 2^2 + 2 + 1
\end{aligned}
```

**Step 2 (Write the pattern).** Each substitution raises the exponent of 2 in front of $m$ by 1 and appends one more power of 2. The expression after $j$ substitutions is as follows.

```math
m_n = 2^j m_{n-j} + 2^{j-1} + 2^{j-2} + \cdots + 2 + 1
```

**Step 3 (Reach the initial condition).** The initial condition is $m_1$, so put in $n - j = 1$, that is, $j = n - 1$.

```math
m_n = 2^{n-1} m_1 + 2^{n-2} + \cdots + 2 + 1 = 2^{n-1} + 2^{n-2} + \cdots + 2 + 1
```

**Step 4 (Close the sum).** The right-hand side is the sum from $2^0$ to $2^{n-1}$. Put $r = 2$ into Theorem 5.2.2, and because the last exponent of the sum is $n - 1$, put $n - 1$ in place of $n$ in the formula.

```math
m_n = \sum_{i=0}^{n-1} 2^i = \frac{2^{(n-1)+1} - 1}{2 - 1} = 2^n - 1
```

**Step 5 (Confirm).** Putting in $n = 1, 2, 3$ gives $1, 3, 7$, the values of Section 6.3 of Chapter 5. The proof that the formula holds for every $n \ge 1$ is in Self-Check Question 8 of Chapter 5. The inductive step is the single line $m_{k+1} = 2m_k + 1 = 2(2^k - 1) + 1 = 2^{k+1} - 1$.

### 2.3 Example: The Number of Handshakes

This is an example whose sum closes with the sum of an arithmetic sequence. Let $h_n$ be the number of handshakes when $n$ people meet and every two of them shake hands once. One person alone makes no handshake, so $h_1 = 0$. When a $k$th person joins $k - 1$ people who have finished their handshakes, the newcomer shakes hands once with each of the $k - 1$ people already there. Hence the following recurrence relation holds.

```math
h_1 = 0, \qquad h_k = h_{k-1} + (k - 1) \quad (k \ge 2)
```

Expanding gives the following.

```math
\begin{aligned}
h_n &= h_{n-1} + (n - 1) \\
&= h_{n-2} + (n - 2) + (n - 1) \\
&= h_{n-3} + (n - 3) + (n - 2) + (n - 1)
\end{aligned}
```

The expression after $j$ substitutions is $h_n = h_{n-j} + (n - j) + \cdots + (n - 2) + (n - 1)$. Putting in $j = n - 1$ gives $h_{n-j} = h_1 = 0$, and the appended terms run from $1$ to $n - 1$. For $n \ge 2$, close the sum by putting $n - 1$ in place of $n$ in Theorem 5.2.1; for $n = 1$ there is no term to add, the sum is 0, and the same expression holds.

```math
h_n = 0 + 1 + 2 + \cdots + (n - 1) = \frac{(n-1)n}{2}
```

**Proof (by mathematical induction).** Let $P(n)$ be the equation $h_n = \frac{n(n-1)}{2}$, and show that $P(n)$ is true for every integer $n$ at least 1.

**Basis step.** $h_1 = 0$ and $\frac{1 \cdot 0}{2} = 0$, so $P(1)$ is true.

**Inductive step.** Suppose that $k \ge 1$ and $h_k = \frac{k(k-1)}{2}$. Because $k + 1 \ge 2$, the recurrence relation applies.

```math
h_{k+1} = h_k + k = \frac{k(k-1)}{2} + k = \frac{k^2 - k + 2k}{2} = \frac{(k+1)k}{2}
```

The last expression equals the right-hand side $\frac{(k+1)((k+1)-1)}{2}$ of $P(k+1)$. Therefore $h_n = \frac{n(n-1)}{2}$ for every $n \ge 1$. ∎

One handshake is a choice of two people, so the answer must be $\binom{n}{2}$ (Section 5 of Chapter 9), and indeed $\binom{n}{2} = \frac{n(n-1)}{2}$. The answer from the recurrence relation agrees with the answer from direct counting.

### 2.4 Error-Prone Steps

Most mistakes in iteration come from the following four places.

| Step | Common mistake | How to avoid it |
|:-----|:-----|:-----|
| 1. Expand | Failing to multiply the 1 in $2(2m_{n-2} + 1)$ by 2 when removing the parentheses. | Multiply every term inside the parentheses by the factor outside. |
| 2. Write the pattern | Counting the appended terms after $j$ substitutions as $j + 1$. | The appended terms are the $j$ terms from $2^0$ to $2^{j-1}$. Compare with the lines for $j = 1, 2, 3$. |
| 3. Reach the initial condition | Putting in $j = n$ and using $m_0$ although the initial condition is $m_1$. | Make $n - j$ the subscript of the initial condition: $j = n$ for $a_0$ and $j = n - 1$ for $a_1$. |
| 4. Close the sum | Putting a value other than the last exponent of the sum into the $n$ of the sum formula. Using the geometric sum formula when $r = 1$. | Rewrite the sum with the $\sum$ symbol and check the lower and upper limits. |

*Table 2. Error-prone steps in iteration*

> **Caution:** After obtaining a formula, put two or three small values of $n$ into it before writing the induction proof. If the upper limit of the sum for the Tower of Hanoi is wrongly taken as $n$, the result is $2^{n+1} - 1$, which gives 3 at $n = 1$ and so disagrees with $m_1 = 1$ at once.

Iteration suits recurrence relations that use only one preceding term. When two preceding terms are used, as in the Fibonacci recurrence relation, each expansion splits every term in two and the pattern is hard to write [2]. Such recurrence relations are handled by the method of Section 3.

---

<br>

## 3. Second-Order Linear Homogeneous Recurrence Relations with Constant Coefficients

### 3.1 Definition and Recognition

> **Definition:** **Linear homogeneous recurrence relation.** In this chapter the term refers to a second-order linear homogeneous recurrence relation with constant coefficients: a recurrence relation that, for real constants $A$ and $B$ ($`B \ne 0`$), is written in the form $a_k = A a_{k-1} + B a_{k-2}$ for every integer $k$ at least some fixed integer.

Each word of the name stands for one condition.

- **Second-order:** $a_k$ is determined by terms as far back as $a_{k-2}$, two terms earlier. The condition $B \ne 0$ guarantees this. If $B = 0$, the relation becomes $a_k = A a_{k-1}$, a first-order recurrence relation, that is, a geometric sequence.
- **Linear:** The right-hand side is $a_{k-1}$ and $a_{k-2}$ multiplied by numbers and added. There are no terms such as $a_{k-1}^2$ or $a_{k-1} a_{k-2}$.
- **Homogeneous:** Every term on the right-hand side contains a term of the sequence. There is no term unrelated to the sequence, such as $+1$ or $+k$.
- **Constant coefficients:** $A$ and $B$ do not change with $k$.

| Recurrence relation | Verdict | Reason |
|:-----|:-----|:-----|
| $F_k = F_{k-1} + F_{k-2}$ | It qualifies | $A = 1$ and $B = 1$. |
| $a_k = 3a_{k-2}$ | It qualifies | $A = 0$ and $B = 3$. $A$ may be 0. |
| $m_k = 2m_{k-1} + 1$ | It does not qualify | It is first-order, and $+1$ makes it not homogeneous. |
| $c_k = c_{k-1} + k c_{k-2} + 1$ | It does not qualify | The coefficient $k$ is not constant, and $+1$ makes it not homogeneous. |
| $b_k = b_{k-1} b_{k-2}$ | It does not qualify | Terms are multiplied together, so it is not linear. |

*Table 3. Recognizing second-order linear homogeneous recurrence relations with constant coefficients*

The fourth row is the recurrence relation of Example 5.6.1 in Chapter 5. A recurrence relation of this form needs the two preceding terms to determine $a_k$, so the initial conditions give the values of two consecutive terms (usually $a_0$ and $a_1$). Section 3 calls it a linear homogeneous recurrence relation or, for short, a second-order recurrence relation.

### 3.2 The Characteristic Equation

The solution of the first-order homogeneous recurrence relation $a_k = r a_{k-1}$ was the geometric sequence $a_0 r^n$. For a second-order recurrence relation, therefore, first look for a geometric sequence $1, t, t^2, t^3, \ldots$ that satisfies the recurrence relation [1].

**Lemma 1.** Let $t$ be a nonzero real number. The sequence $1, t, t^2, \ldots, t^n, \ldots$ satisfies $a_k = A a_{k-1} + B a_{k-2}$ for every integer $k \ge 2$ if, and only if, $t^2 - At - B = 0$.

**Proof.** That this sequence satisfies the recurrence relation means that $t^k = A t^{k-1} + B t^{k-2}$ for every integer $k \ge 2$. If this equation holds for every $k \ge 2$, it holds for $k = 2$, so $t^2 = At + B$, that is, $t^2 - At - B = 0$. Conversely, if $t^2 = At + B$, multiplying both sides by $t^{k-2}$ gives $t^k = A t^{k-1} + B t^{k-2}$. ∎

> **Definition:** **Characteristic equation.** For the recurrence relation $a_k = A a_{k-1} + B a_{k-2}$, the quadratic equation $t^2 - At - B = 0$ in $t$ is called the characteristic equation of the recurrence relation.

The characteristic equation is read directly from the recurrence relation. Replace $a_k$ by $t^2$, $a_{k-1}$ by $t$, and $a_{k-2}$ by 1 to write $t^2 = At + B$, and move every term to the left. To avoid sign mistakes, rewrite the recurrence relation as $a_k - A a_{k-1} - B a_{k-2} = 0$ and then read the coefficients. The roots come from the quadratic formula.

```math
t = \frac{A \pm \sqrt{A^2 + 4B}}{2}
```

Because $B \ne 0$, $t = 0$ is not a root ($`0^2 - A \cdot 0 - B = -B \ne 0`$). Lemma 1 therefore always applies to a real root of the characteristic equation. The shape of the roots depends on the sign of the discriminant $A^2 + 4B$.

| $A^2 + 4B$ | Roots of the characteristic equation | Theorem to use |
|:-----|:-----|:-----|
| Positive | Two distinct real roots $r$, $s$ | Distinct-roots theorem (Section 3.3) |
| 0 | A single real root $r = \frac{A}{2}$ (a double root) | Single-root theorem (Section 3.6) |
| Negative | No real root | Not treated in this chapter (Note in Section 3.6) |

*Table 4. The sign of the discriminant and the roots of the characteristic equation*

For example, the characteristic equation of $a_k = a_{k-1} + 2a_{k-2}$ is $t^2 - t - 2 = 0$, and since $(t - 2)(t + 1) = 0$ the roots are $2$ and $-1$. By Lemma 1, both $1, 2, 4, 8, \ldots$ and $1, -1, 1, -1, \ldots$ satisfy this recurrence relation. Indeed $8 = 4 + 2 \cdot 2$ and $1 = (-1) + 2 \cdot 1$.

### 3.3 The Distinct-Roots Theorem

The two geometric sequences obtained from the roots satisfy the recurrence relation, but they seldom satisfy the given initial conditions as well. In the example above, if the initial conditions are $a_0 = 1$ and $a_1 = 8$, neither $1, 2, 4, \ldots$ nor $1, -1, 1, \ldots$ fits. The next two lemmas fill this gap. One says that a mixture of the two sequences still satisfies the recurrence relation, and the other says that a recurrence relation and initial conditions determine a single sequence.

**Lemma 2 (Linear combination).** If two sequences $r_0, r_1, r_2, \ldots$ and $s_0, s_1, s_2, \ldots$ satisfy the same recurrence relation $a_k = A a_{k-1} + B a_{k-2}$ $(k \ge 2)$, then for any real numbers $C$ and $D$ the sequence defined by $a_n = C r_n + D s_n$ also satisfies that recurrence relation.

**Proof.** Suppose $k \ge 2$. Write $a_{k-1}$ and $a_{k-2}$ by the definition and group by $C$ and $D$.

```math
\begin{aligned}
A a_{k-1} + B a_{k-2} &= A(C r_{k-1} + D s_{k-1}) + B(C r_{k-2} + D s_{k-2}) \\
&= C(A r_{k-1} + B r_{k-2}) + D(A s_{k-1} + B s_{k-2}) \\
&= C r_k + D s_k = a_k
\end{aligned}
```

The third equality is the assumption that each of the two sequences satisfies the recurrence relation. ∎

This proof relies on the recurrence relation being linear and homogeneous. If $+1$ were attached to the recurrence relation, the second line would add $C + D$ instead of 1, so the equation breaks unless $C + D = 1$ (Self-Check Question 8).

**Lemma 3 (Uniqueness).** If two sequences $a_0, a_1, \ldots$ and $b_0, b_1, \ldots$ satisfy the same recurrence relation $a_k = A a_{k-1} + B a_{k-2}$ $(k \ge 2)$ and $a_0 = b_0$, $a_1 = b_1$, then $a_n = b_n$ for every integer $n$ at least 0.

**Proof (by strong mathematical induction, Section 4.1 of Chapter 5).** The basis step is the assumption $a_0 = b_0$, $a_1 = b_1$. In the inductive step, suppose that $k \ge 1$ and $a_i = b_i$ for every integer $i$ with $0 \le i \le k$. Because $k + 1 \ge 2$, the recurrence relation applies to both sequences, and because $k$ and $k - 1$ both lie from 0 to $k$, the inductive hypothesis applies.

```math
a_{k+1} = A a_k + B a_{k-1} = A b_k + B b_{k-1} = b_{k+1}
```

Therefore $a_n = b_n$ for every $n \ge 0$. ∎

> **Key Point:** **Theorem (Distinct-roots theorem).** Suppose a sequence $a_0, a_1, a_2, \ldots$ satisfies $a_k = A a_{k-1} + B a_{k-2}$ ($`B \ne 0`$) for every integer $k \ge 2$, and the characteristic equation $t^2 - At - B = 0$ has two distinct real roots $r$ and $s$. Then $a_n = C r^n + D s^n$ for every integer $n$ at least 0, where $C$ and $D$ are the real numbers determined by $a_0 = C + D$ and $a_1 = Cr + Ds$.

**Proof.** The proof has three steps.

**Step 1 (The constants $C$ and $D$ exist).** Solve the system $C + D = a_0$, $Cr + Ds = a_1$. Multiplying the first equation by $s$ and subtracting it from the second gives $C(r - s) = a_1 - s a_0$. Because $r \ne s$, division by $r - s$ is allowed.

```math
C = \frac{a_1 - s a_0}{r - s}, \qquad D = a_0 - C
```

**Step 2 (The formula satisfies the recurrence relation).** Consider the sequence $b_n = C r^n + D s^n$. Because $r$ and $s$ are roots of the characteristic equation, $r^n$ and $s^n$ each satisfy the recurrence relation by Lemma 1, and so $b_n$ satisfies it by Lemma 2.

**Step 3 (The formula equals the given sequence).** $b_0 = C + D = a_0$ and $b_1 = Cr + Ds = a_1$. The two sequences $a$ and $b$ satisfy the same recurrence relation and have the same first two terms, so by Lemma 3, $a_n = b_n = C r^n + D s^n$ for every $n \ge 0$. ∎

The assumption that the two roots differ is used only in step 1. If $r = s$, then $r - s = 0$ and $C$ cannot be found; Section 3.6 treats this case separately. The procedure for using the theorem is as follows.

1. Check that the recurrence relation is a second-order linear homogeneous recurrence relation with constant coefficients, and read off $A$ and $B$.
2. Find the roots $r$ and $s$ of the characteristic equation $t^2 - At - B = 0$.
3. Put the two subscripts of the initial conditions into $a_n = C r^n + D s^n$ to set up and solve a system of equations for $C$ and $D$.
4. Put the subscript of the term after the initial conditions into the formula and check that it equals the value computed by the recurrence relation.

### 3.4 Example: Two Distinct Roots

Solve $a_0 = 1$, $a_1 = 8$, $a_k = a_{k-1} + 2a_{k-2}$ $(k \ge 2)$.

**Steps 1 and 2.** $A = 1$ and $B = 2$, and as found in Section 3.2 the roots of the characteristic equation $t^2 - t - 2 = 0$ are $r = 2$ and $s = -1$. Hence $a_n = C \cdot 2^n + D \cdot (-1)^n$.

**Step 3.** Put in $n = 0$ and $n = 1$.

```math
\begin{aligned}
a_0 &= C + D = 1 \\
a_1 &= 2C - D = 8
\end{aligned}
```

Adding the two equations gives $3C = 9$, so $C = 3$ and $D = 1 - 3 = -2$. The solution is therefore as follows.

```math
a_n = 3 \cdot 2^n - 2 \cdot (-1)^n
```

**Step 4.** Compare the values computed by the recurrence relation with the values of the formula.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 |
|:-----|:-----|:-----|:-----|:-----|:-----|:-----|
| Recurrence relation | 1 | 8 | $8 + 2 \cdot 1 = 10$ | $10 + 2 \cdot 8 = 26$ | $26 + 2 \cdot 10 = 46$ | $46 + 2 \cdot 26 = 98$ |
| Value of the formula | 1 | 8 | 10 | 26 | 46 | 98 |

*Table 5. Values computed by the recurrence relation and values of the explicit formula*

When the subscripts of the initial conditions do not start at 0, step 3 uses those subscripts. The sequence $d_1 = 3$, $d_2 = 9$, $d_k = d_{k-1} + 6d_{k-2}$ $(k \ge 3)$ of Self-Check Question 6 in Chapter 5 is such an example. With $a_n = d_{n+1}$, the sequence $a$ satisfies the conditions of the theorem, so $d_n = a_{n-1}$ has the same form with different constants. The roots of the characteristic equation $t^2 - t - 6 = 0$ are $3$ and $-2$, so $d_n = C \cdot 3^n + D \cdot (-2)^n$, and putting in $n = 1$ and $n = 2$ gives $3C - 2D = 3$, $9C + 4D = 9$. Adding twice the first equation to the second gives $15C = 15$, so $C = 1$ and $D = 0$. Hence $d_n = 3^n$. Chapter 5 confirmed a given formula by strong induction, and here the formula itself is derived.

### 3.5 The Explicit Formula for the Fibonacci Numbers

Solve the Fibonacci sequence $F_0 = 1$, $F_1 = 1$, $F_k = F_{k-1} + F_{k-2}$ $(k \ge 2)$ of Section 6.4 of Chapter 5. $A = 1$ and $B = 1$, so the characteristic equation is $t^2 - t - 1 = 0$, and because the discriminant is $1 + 4 = 5 > 0$ it has two distinct real roots.

```math
\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618034, \qquad \psi = \frac{1 - \sqrt{5}}{2} \approx -0.618034
```

The larger root $\varphi$ is called the **golden ratio** [1]. Two relations between the two roots are useful in computation. The sum is $\varphi + \psi = 1$ and the difference is $\varphi - \psi = \sqrt{5}$.

By the theorem, $F_n = C \varphi^n + D \psi^n$, and the initial conditions give $C + D = 1$, $C\varphi + D\psi = 1$. Put $a_0 = a_1 = 1$, $r = \varphi$, $s = \psi$ into the formulas of step 1 of the proof in Section 3.3. Use $1 - \psi = \varphi$ and $\sqrt{5} - \varphi = -\psi$.

```math
C = \frac{1 - \psi}{\varphi - \psi} = \frac{\varphi}{\sqrt{5}}, \qquad D = 1 - C = \frac{\sqrt{5} - \varphi}{\sqrt{5}} = -\frac{\psi}{\sqrt{5}}
```

With these values $F_n = \frac{\varphi}{\sqrt{5}} \varphi^n - \frac{\psi}{\sqrt{5}} \psi^n$, which gives the following formula.

```math
F_n = \frac{\varphi^{n+1} - \psi^{n+1}}{\sqrt{5}} = \frac{1}{\sqrt{5}} \left[ \left( \frac{1 + \sqrt{5}}{2} \right)^{n+1} - \left( \frac{1 - \sqrt{5}}{2} \right)^{n+1} \right]
```

This formula is called Binet's formula [1]. For $n = 0$ it is $\frac{\varphi - \psi}{\sqrt{5}} = 1$, and for $n = 1$ it is $\frac{\varphi^2 - \psi^2}{\sqrt{5}} = \frac{(\varphi - \psi)(\varphi + \psi)}{\sqrt{5}} = 1$. The formula can also be confirmed numerically.

| $n$ | $F_n$ (Table 3 of Chapter 5) | $\frac{\varphi^{n+1}}{\sqrt{5}}$ | $\frac{\psi^{n+1}}{\sqrt{5}}$ | Difference of the two values |
|:-----|:-----|:-----|:-----|:-----|
| 0 | 1 | 0.723607 | $-0.276393$ | 1.000000 |
| 1 | 1 | 1.170820 | 0.170820 | 1.000000 |
| 2 | 2 | 1.894427 | $-0.105573$ | 2.000000 |
| 5 | 8 | 8.024922 | 0.024922 | 8.000000 |
| 12 | 233 | 232.999142 | $-0.000858$ | 233.000000 |

*Table 6. Fibonacci numbers and the two terms of the explicit formula (six decimal places)*

In Table 6 the second term approaches 0 as $n$ grows, because the absolute value of $\psi$ is less than 1. The absolute value of the second term is largest at $n = 0$, where it is 0.276393, and it is always less than $\frac{1}{2}$. Therefore **$F_n$ is the integer closest to $\frac{\varphi^{n+1}}{\sqrt{5}}$.**

The order of growth also follows. The difference between $F_n$ and $\frac{\varphi}{\sqrt{5}} \varphi^n$ is less than $\frac{1}{2}$ and $\varphi^n \ge 1$, so $\left( \frac{\varphi}{\sqrt{5}} - \frac{1}{2} \right) \varphi^n \le F_n \le \left( \frac{\varphi}{\sqrt{5}} + \frac{1}{2} \right) \varphi^n$ for every $n \ge 0$. The two constants are about 0.22 and 1.22, so $F_n$ is $\Theta(\varphi^n)$ (Section 2.2 of Chapter 11). The Fibonacci numbers grow with exponential order, by a factor of about 1.618 per term.

> **Caution:** The exponent $n + 1$ in the formula comes from numbering the terms with $F_0 = F_1 = 1$. In the definition that starts with $F_0 = 0$, $F_1 = 1$, the subscripts are shifted by one (Section 6.4 of Chapter 5) and the formula becomes $\frac{\varphi^n - \psi^n}{\sqrt{5}}$. When copying a formula from another source, put in $n = 0, 1, 2$ to see which definition it follows.

### 3.6 The Single-Root Theorem

If the discriminant $A^2 + 4B$ is 0, the characteristic equation has only the one root $r = \frac{A}{2}$. Lemma 1 then yields only the one sequence $r^n$, and $C r^n$ alone cannot meet two initial conditions. A second sequence satisfying the recurrence relation is needed, and the sequence $r^n$ multiplied by $n$ plays that role.

**Lemma 4.** If the characteristic equation $t^2 - At - B = 0$ has only a single real root $r$, then the sequence $0, r, 2r^2, 3r^3, \ldots, n r^n, \ldots$ also satisfies the recurrence relation $a_k = A a_{k-1} + B a_{k-2}$ $(k \ge 2)$.

**Proof.** If $r$ is the only root, then $t^2 - At - B = (t - r)^2 = t^2 - 2rt + r^2$. Comparing coefficients gives $A = 2r$ and $B = -r^2$. For $k \ge 2$, put $a_{k-1} = (k-1) r^{k-1}$ and $a_{k-2} = (k-2) r^{k-2}$ into the right-hand side of the recurrence relation.

```math
A(k-1) r^{k-1} + B(k-2) r^{k-2} = 2r(k-1) r^{k-1} - r^2 (k-2) r^{k-2} = (2k - 2 - k + 2) r^k = k r^k
```

This value equals $a_k = k r^k$. ∎

> **Key Point:** **Theorem (Single-root theorem).** Suppose a sequence $a_0, a_1, a_2, \ldots$ satisfies $a_k = A a_{k-1} + B a_{k-2}$ ($`B \ne 0`$) for every integer $k \ge 2$, and the characteristic equation $t^2 - At - B = 0$ has only a single real root $r$. Then $a_n = C r^n + D n r^n = (C + Dn) r^n$ for every integer $n$ at least 0, where $C$ and $D$ are the real numbers determined by $a_0 = C$ and $a_1 = (C + D) r$.

**Proof.** The proof has the same three steps as the proof of the distinct-roots theorem. In step 1, $C = a_0$. Because $B = -r^2 \ne 0$, $r \ne 0$, and so $a_1 = (C + D) r$ gives $D = \frac{a_1}{r} - a_0$. In step 2, $r^n$ satisfies the recurrence relation by Lemma 1 and $n r^n$ satisfies it by Lemma 4, so $b_n = C r^n + D n r^n$ satisfies it by Lemma 2. In step 3, $b_0 = C = a_0$ and $b_1 = (C + D) r = a_1$, so by Lemma 3, $a_n = b_n$ for every $n \ge 0$. ∎

**Example (Double root).** Solve $a_0 = 2$, $a_1 = 3$, $a_k = 6a_{k-1} - 9a_{k-2}$ $(k \ge 2)$. $A = 6$ and $B = -9$, and the discriminant is $36 - 36 = 0$. The characteristic equation $t^2 - 6t + 9 = 0$ is $(t - 3)^2 = 0$, so the only root is $r = 3$. Hence $a_n = (C + Dn) \cdot 3^n$. At $n = 0$, $C = 2$, and at $n = 1$, $(2 + D) \cdot 3 = 3$, so $D = -1$.

```math
a_n = (2 - n) \cdot 3^n
```

The recurrence relation gives $a_2 = 6 \cdot 3 - 9 \cdot 2 = 0$, $a_3 = 6 \cdot 0 - 9 \cdot 3 = -27$, and $a_4 = 6 \cdot (-27) - 9 \cdot 0 = -162$. The formula gives the same values: $(2 - 2) \cdot 9 = 0$, $(2 - 3) \cdot 27 = -27$, and $(2 - 4) \cdot 81 = -162$.

> **Caution:** With a double root, the form $C r^n + D r^n$ of the distinct-roots theorem must not be used. This expression is $(C + D) r^n$, so it has in effect only one constant. In the example above it would require $C + D = 2$ at $n = 0$ and $3(C + D) = 3$ at $n = 1$, a system with no solution. After solving the characteristic equation, check the number of roots first.

> **Note:** **No real root, and three or more preceding terms.** If the discriminant is negative, the roots of the characteristic equation are complex numbers. For example, $a_k = -a_{k-2}$ has the characteristic equation $t^2 + 1 = 0$, and the sequence $a_0, a_1, -a_0, -a_1, a_0, \ldots$ repeats every four terms. A formula of the same form holds if complex numbers are allowed, but this chapter does not treat it. Linear homogeneous recurrence relations with constant coefficients that use three or more preceding terms are solved in the same way, from the roots of a characteristic equation whose degree is the number of preceding terms used [1].

---

<br>

## 4. Other Forms

### 4.1 First-Order Nonhomogeneous Recurrence Relations

Consider recurrence relations of the form $a_k = c a_{k-1} + d$ for constants $c$ and $d$.

> **Definition:** **Nonhomogeneous recurrence relation.** A recurrence relation that is not homogeneous because a term unrelated to the terms of the sequence is added.

If $d \ne 0$, this recurrence relation is nonhomogeneous. The Tower of Hanoi ($c = 2$, $`d = 1`$) has this form, $c = 1$ gives an arithmetic sequence, and $d = 0$ gives a geometric sequence. The case $c \ne 1$ can be solved by expanding as in Section 2.2, but the following number turns it directly into a geometric sequence.

> **Definition:** **Fixed point.** For the recurrence relation $a_k = c a_{k-1} + d$, a number $p$ that satisfies $p = cp + d$. If $c \ne 1$, then $p = \frac{d}{1 - c}$, and a sequence that starts at $p$ has every term equal to $p$.

**Theorem (Solution of a first-order nonhomogeneous recurrence relation).** If a sequence $a_0, a_1, a_2, \ldots$ satisfies $a_k = c a_{k-1} + d$ for every integer $k \ge 1$ and $c \ne 1$, then the following holds for every integer $n$ at least 0.

```math
a_n = p + c^n (a_0 - p), \qquad p = \frac{d}{1 - c}
```

**Proof.** Subtracting $p = cp + d$ from the recurrence relation side by side gives $a_k - p = c(a_{k-1} - p)$ for every integer $k \ge 1$. That is, the difference $a_n - p$ from the fixed point is a geometric sequence with common ratio $c$, so by Section 1.2, $a_n - p = c^n (a_0 - p)$. ∎

Writing $p$ out gives $a_n = c^n a_0 + d \cdot \frac{c^n - 1}{c - 1}$, which is the expression obtained by expanding exactly as in Section 2.2 and closing the sum with Theorem 5.2.2.

**Example (Interest and regular deposits).** Solve the recurrence relation $B_0 = 2{,}000$, $B_k = 1.05 B_{k-1} + 1{,}000$ of Self-Check Question 10 in Chapter 5. $c = 1.05$ and $d = 1{,}000$, so the fixed point is $p = \frac{1{,}000}{1 - 1.05} = -20{,}000$ and $B_0 - p = 22{,}000$.

```math
B_n = 22{,}000 \cdot (1.05)^n - 20{,}000
```

For $n = 1$ this is $23{,}100 - 20{,}000 = 3{,}100$ and for $n = 2$ it is $24{,}255 - 20{,}000 = 4{,}255$, the values Chapter 5 found from the recurrence relation. The amount after 10 years also follows directly, without passing through nine terms: $B_{10} = 22{,}000 \cdot (1.05)^{10} - 20{,}000 \approx 15{,}835.68$ dollars.

> **Caution:** The formula above is for the initial condition $a_0$. If the subscripts start at 1, $c$ is multiplied $n - 1$ times, so write $a_n = p + c^{n-1}(a_1 - p)$. For the Tower of Hanoi, $p = \frac{1}{1 - 2} = -1$ and $m_1 - p = 2$, so $m_n = -1 + 2^{n-1} \cdot 2 = 2^n - 1$.

If the added term is not a constant but an expression in $k$, this formula does not apply. When $c = 1$, as in $h_k = h_{k-1} + (k - 1)$ of Section 2.3 or $E_k = E_{k-1} + \frac{k+1}{2}$ of Section 3.4 of Chapter 11, expand by iteration and find the sum of the added terms.

### 4.2 Divide-and-Conquer Recurrence Relations and the Substitution n = 2^k

The divide-and-conquer algorithms of Section 5 of Chapter 11 split a problem of size $n$ into problems of half the size, so their recurrence relations determine $a_k$ not by $a_{k-1}$ but by $a_{\lfloor k/2 \rfloor}$. Examples are $w_k = 1 + w_{\lfloor k/2 \rfloor}$ for binary search (Section 5.3 of Chapter 11) and $m_k = m_{\lfloor k/2 \rfloor} + m_{\lceil k/2 \rceil} + (k - 1)$ for merge sort (Section 5.4 of Chapter 11). The subscript does not decrease by 1, so the methods of Sections 2 and 3 do not apply directly. The $m_n$ of this section is the number of comparisons of merge sort, a different sequence from the $m_n$ of Section 2.2.

There is a way when $n$ is a power of 2. With $n = 2^k$, $\frac{n}{2} = 2^{k-1}$, so the floor and the ceiling disappear and halving the subscript becomes lowering the exponent $k$ by 1. So define a new sequence whose subscript is the exponent, write its recurrence relation and initial condition, solve it by the methods of this chapter, and return to $k = \log_2 n$.

**Example (Binary search).** Let $t_k = w_{2^k}$. For $k \ge 1$, $\lfloor 2^k / 2 \rfloor = 2^{k-1}$, so $w_{2^k} = 1 + w_{2^{k-1}}$, that is, $t_k = t_{k-1} + 1$, and $t_0 = w_1 = 1$. This is an arithmetic sequence with common difference 1, so $t_k = 1 + k$. Returning to $k = \log_2 n$ gives $w_n = \log_2 n + 1$ for $n$ a power of 2. This value agrees with $w_n = \lfloor \log_2 n \rfloor + 1$, which Section 5.3 of Chapter 11 proved for every $n \ge 1$.

**Example (Merge sort).** Let $b_k = m_{2^k}$. Because $\lfloor 2^k / 2 \rfloor = \lceil 2^k / 2 \rceil = 2^{k-1}$, the following holds.

```math
b_0 = m_1 = 0, \qquad b_k = 2b_{k-1} + 2^k - 1 \quad (k \ge 1)
```

The added term $2^k - 1$ changes with $k$, so the formula of Section 4.1 does not apply. Dividing both sides by $2^k$ and letting $u_k = \frac{b_k}{2^k}$ gives $\frac{2b_{k-1}}{2^k} = u_{k-1}$, which removes the coefficient 2.

```math
u_0 = 0, \qquad u_k = u_{k-1} + 1 - \frac{1}{2^k} \quad (k \ge 1)
```

This now has the form of Section 2.3, so expand and add. That $\frac{1}{2} + \frac{1}{4} + \cdots + \frac{1}{2^k} = 1 - \frac{1}{2^k}$ follows by putting $r = \frac{1}{2}$ into Theorem 5.2.2 and subtracting the first term 1.

```math
u_k = \sum_{i=1}^{k} \left( 1 - \frac{1}{2^i} \right) = k - \left( 1 - \frac{1}{2^k} \right)
```

Returning to $b_k = 2^k u_k$ gives $b_k = k \cdot 2^k - 2^k + 1$, and putting in $n = 2^k$, $k = \log_2 n$ gives $m_n = n \log_2 n - n + 1$. Section 5.4 of Chapter 11 stated this formula and confirmed it by induction, and here the formula is derived. For $n = 8$ it is $8 \cdot 3 - 8 + 1 = 17$, the value in Table 10 of Chapter 11.

> **Caution:** A formula obtained by the substitution is proved only when $n$ is a power of 2. Using it as is for other $n$ can be wrong. For $n = 6$, $m_6 = 11$ (Table 10 of Chapter 11), but $6 \log_2 6 - 6 + 1 \approx 10.51$ is not even an integer. Results for every $n$ are proved by keeping the floor and the ceiling and using strong mathematical induction, as in Sections 4.5 and 5.3 of Chapter 11.

The substitution is still useful. It reveals the shape of the formula, so it is a starting point for a guess for every $n$ and for the order of growth. The order $\Theta(n \log_2 n)$ of merge sort is obtained in this way. There is also the Akra-Bazzi formula, which gives the order of more general divide-and-conquer recurrence relations at once [1].

### 4.3 Choosing a Method by Form

| Form of the recurrence relation | Method | Form of the solution | Where treated |
|:-----|:-----|:-----|:-----|
| $a_k = a_{k-1} + d$ | Arithmetic sequence | $a_0 + nd$ | Section 1.2 |
| $a_k = r a_{k-1}$ | Geometric sequence | $a_0 r^n$ | Section 1.2 |
| $a_k = a_{k-1} + f(k)$ | Expand by iteration and find the sum of $f$ | $a_0 + f(1) + \cdots + f(n)$ | Section 2.3 |
| $a_k = c a_{k-1} + d$, $c \ne 1$ | Iteration, or the fixed point $p = \frac{d}{1 - c}$ | $p + c^n (a_0 - p)$ | Sections 2.2, 4.1 |
| $a_k = A a_{k-1} + B a_{k-2}$, $A^2 + 4B > 0$ | The two roots $r$, $s$ of the characteristic equation | $C r^n + D s^n$ | Section 3.3 |
| $a_k = A a_{k-1} + B a_{k-2}$, $A^2 + 4B = 0$ | The double root $r$ of the characteristic equation | $(C + Dn) r^n$ | Section 3.6 |
| The subscript is halved | Substitute $n = 2^k$, then use a method above | An expression containing $\log_2 n$ | Section 4.2 |
| None of the forms above | Compute the first few terms, guess, and prove by induction | Depends on the recurrence relation | Section 4.5 of Chapter 11 |

*Table 7. Forms of recurrence relations and solution methods*

Whichever method is used, finish by computing the two or three terms after the initial conditions both from the recurrence relation and from the formula and comparing them. The solutions in Table 7 are all in the form for initial conditions whose subscript is 0; for other subscripts, put those subscripts into the equations that fix the constants.

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Solution of a recurrence relation | An explicit formula that gives every term of a sequence defined by a recurrence relation and initial conditions. It is a solution only if it is shown to satisfy both the initial conditions and the recurrence relation. |
| Arithmetic and geometric sequences | The solution of $a_k = a_{k-1} + d$ is $a_0 + nd$, and the solution of $a_k = r a_{k-1}$ is $a_0 r^n$. |
| Iteration | Expand the recurrence relation down to the initial condition, write the pattern after $j$ substitutions, and close it with a sum formula. The resulting formula is a guess, so prove it by mathematical induction. |
| Second-order linear homogeneous recurrence relation with constant coefficients | The form $a_k = A a_{k-1} + B a_{k-2}$ for constants $A$ and $B \ne 0$. Two consecutive terms are needed as initial conditions. |
| Characteristic equation | $t^2 - At - B = 0$. For $t \ne 0$, the sequence $t^n$ satisfies the recurrence relation if, and only if, $t$ is a root of this equation. |
| Linear combination and uniqueness | A linear combination of two sequences that satisfy the recurrence relation also satisfies it. Two sequences that satisfy the same recurrence relation and have the same first two terms are equal. |
| Distinct-roots theorem | If the real roots of the characteristic equation are $r \ne s$, then $a_n = C r^n + D s^n$, and $C$, $D$ come from the system of equations given by the initial conditions. |
| Explicit formula for the Fibonacci numbers | With $F_0 = F_1 = 1$, $F_n = \frac{\varphi^{n+1} - \psi^{n+1}}{\sqrt{5}}$. $F_n$ is the integer closest to $\frac{\varphi^{n+1}}{\sqrt{5}}$ and is $\Theta(\varphi^n)$. |
| Single-root theorem | If the characteristic equation has the single real root $r$, then $a_n = (C + Dn) r^n$. The second sequence is $n r^n$. |
| First-order nonhomogeneous recurrence relation | The solution of $a_k = c a_{k-1} + d$, $c \ne 1$, is $a_n = p + c^n (a_0 - p)$ with the fixed point $p = \frac{d}{1 - c}$. |
| Substitution $n = 2^k$ | It turns a recurrence relation whose subscript is halved into a recurrence relation in the exponent. The result is proved only for powers of 2. |

---

<br>

## Self-Check Questions

1. **Iteration and the sum of a geometric sequence:** Solve $c_0 = 2$, $c_k = 3c_{k-1} + 4$ $(k \ge 1)$ by iteration, and prove the resulting formula by mathematical induction.

   <details>
   <summary>Answer</summary>

   Expanding gives $c_n = 3c_{n-1} + 4 = 3^2 c_{n-2} + 3 \cdot 4 + 4 = 3^3 c_{n-3} + 3^2 \cdot 4 + 3 \cdot 4 + 4$, and after $j$ substitutions $c_n = 3^j c_{n-j} + 4(3^{j-1} + \cdots + 3 + 1)$. The initial condition is $c_0$, so put in $j = n$. By Theorem 5.2.2, $1 + 3 + \cdots + 3^{n-1} = \frac{3^n - 1}{2}$, so $c_n = 2 \cdot 3^n + 2(3^n - 1) = 4 \cdot 3^n - 2$. Proof: for $n = 0$, $4 - 2 = 2 = c_0$. Supposing $c_k = 4 \cdot 3^k - 2$ gives $c_{k+1} = 3(4 \cdot 3^k - 2) + 4 = 4 \cdot 3^{k+1} - 2$. As a check, $c_1 = 10$ and $c_2 = 34$, and the formula also gives $12 - 2 = 10$ and $36 - 2 = 34$.

   </details>

2. **Iteration and the sum of an arithmetic sequence:** Find the explicit formula of $x_0 = 2$, $x_k = x_{k-1} + 3k$ $(k \ge 1)$ by iteration, and compute $x_4$ both from the recurrence relation and from the formula.

   <details>
   <summary>Answer</summary>

   $x_n = x_{n-1} + 3n = x_{n-2} + 3(n-1) + 3n$, and after $j = n$ substitutions $x_n = x_0 + 3(1 + 2 + \cdots + n) = 2 + \frac{3n(n+1)}{2}$. The recurrence relation gives $x_1 = 5$, $x_2 = 11$, $x_3 = 20$, $x_4 = 32$, and the formula gives $2 + \frac{3 \cdot 4 \cdot 5}{2} = 32$.

   </details>

3. **Recognition and the characteristic equation:** Choose the second-order linear homogeneous recurrence relations with constant coefficients among the following, and write the characteristic equation of each one chosen. (a) $a_k = 2a_{k-1} - 5a_{k-2}$ (b) $b_k = k b_{k-1} + b_{k-2}$ (c) $c_k = c_{k-1} + c_{k-2} + 3$ (d) $d_k = 4d_{k-2}$ (e) $e_k = (e_{k-1})^2$

   <details>
   <summary>Answer</summary>

   They are (a) and (d). For (a), $A = 2$ and $B = -5$, so the equation is $t^2 - 2t + 5 = 0$; for (d), $A = 0$ and $B = 4$, so it is $t^2 - 4 = 0$. In (b) the coefficient $k$ is not constant, in (c) the $+3$ makes it not homogeneous, and (e) has a square, so it is not linear, and it uses only one preceding term, so it is not second-order either. For (a) the discriminant is $4 - 20 = -16 < 0$, so there is no real root and the two theorems of this chapter cannot solve it.

   </details>

4. **Two distinct roots:** Solve $e_0 = 0$, $e_1 = 1$, $e_k = 5e_{k-1} - 6e_{k-2}$ $(k \ge 2)$ and check with $e_5$.

   <details>
   <summary>Answer</summary>

   The characteristic equation $t^2 - 5t + 6 = 0$ is $(t - 2)(t - 3) = 0$, so the roots are 2 and 3. From $e_n = C \cdot 3^n + D \cdot 2^n$, $C + D = 0$ and $3C + 2D = 1$, so $C = 1$, $D = -1$, and $e_n = 3^n - 2^n$. The recurrence relation gives $e_2 = 5$, $e_3 = 19$, $e_4 = 65$, $e_5 = 5 \cdot 65 - 6 \cdot 19 = 211$, and the formula gives $3^5 - 2^5 = 243 - 32 = 211$.

   </details>

5. **Double root:** Solve $b_0 = 1$, $b_1 = 6$, $b_k = 4b_{k-1} - 4b_{k-2}$ $(k \ge 2)$ and check with $b_4$.

   <details>
   <summary>Answer</summary>

   The characteristic equation $t^2 - 4t + 4 = 0$ is $(t - 2)^2 = 0$, so the only root is 2. By the single-root theorem $b_n = (C + Dn) \cdot 2^n$, with $C = 1$ and, from $(1 + D) \cdot 2 = 6$, $D = 2$. Hence $b_n = (1 + 2n) \cdot 2^n$. The recurrence relation gives $b_2 = 20$, $b_3 = 56$, $b_4 = 4 \cdot 56 - 4 \cdot 20 = 144$, and the formula gives $9 \cdot 16 = 144$.

   </details>

6. **The Fibonacci recurrence relation with other initial conditions:** Express the explicit formula of $L_0 = 2$, $L_1 = 1$, $L_k = L_{k-1} + L_{k-2}$ $(k \ge 2)$ with the $\varphi$ and $\psi$ of Section 3.5, compute $L_2$ from the formula, and compare it with the value from the recurrence relation.

   <details>
   <summary>Answer</summary>

   The recurrence relation is that of the Fibonacci numbers, so the characteristic equation and its roots are the same, and $L_n = C \varphi^n + D \psi^n$. Solving $C + D = 2$, $C\varphi + D\psi = 1$ with the formulas of step 1 of the proof in Section 3.3 gives $C = \frac{1 - 2\psi}{\varphi - \psi}$. Because $\varphi + \psi = 1$, $1 - 2\psi = \varphi - \psi$, and so $C = 1$ and $D = 1$. That is, $L_n = \varphi^n + \psi^n$. Because $\varphi^2 = \varphi + 1$ and $\psi^2 = \psi + 1$, $L_2 = \varphi + \psi + 2 = 3$, and the recurrence relation also gives $L_2 = 1 + 2 = 3$. Even for the same recurrence relation, different initial conditions give different constants $C$ and $D$.

   </details>

7. **The substitution $n = 2^k$:** For $n$ a power of 2, let $T_1 = 1$ and $T_n = T_{n/2} + n$ $(n \ge 2)$. Let $t_k = T_{2^k}$, set up and solve the recurrence relation for $t_k$, write $T_n$ in terms of $n$, and check with $T_8$.

   <details>
   <summary>Answer</summary>

   $t_0 = T_1 = 1$ and $t_k = t_{k-1} + 2^k$ $(k \ge 1)$. Expanding gives $t_k = 1 + 2 + 2^2 + \cdots + 2^k = 2^{k+1} - 1$ (Theorem 5.2.2). Because $n = 2^k$, $T_n = 2n - 1$. The recurrence relation gives $T_2 = 1 + 2 = 3$, $T_4 = 3 + 4 = 7$, $T_8 = 7 + 8 = 15$, and the formula gives $2 \cdot 8 - 1 = 15$. This formula is proved only for $n$ a power of 2.

   </details>

8. **Linear combination and the homogeneity condition:** For the recurrence relation $a_k = a_{k-1} + a_{k-2} + 1$ $(k \ge 2)$, check that the sequence whose terms are all $-1$ satisfies it. Does twice this sequence satisfy the recurrence relation? Explain why the result does not contradict Lemma 2.

   <details>
   <summary>Answer</summary>

   If every term is $-1$, the right-hand side is $(-1) + (-1) + 1 = -1$, which equals the left-hand side, so the recurrence relation is satisfied. Twice the sequence has every term $-2$, but the right-hand side is $(-2) + (-2) + 1 = -3 \ne -2$, so it is not satisfied. Lemma 2 is about the homogeneous recurrence relation $a_k = A a_{k-1} + B a_{k-2}$, and this recurrence relation is not homogeneous because of the $+1$, so there is no contradiction. The step of the proof that groups by $C$ and $D$ does not work for the term 1, which is unrelated to the terms of the sequence.

   </details>

---

<br>

## References

1. E. Lehman, F. T. Leighton, and A. R. Meyer, "Mathematics for Computer Science," MIT OpenCourseWare, 6.042J, revised May 18, 2015. [Online]. Available: https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/resources/mit6_042js15_textbook/
2. O. Levin, *Discrete Mathematics: An Open Introduction*, 3rd ed., 2019. [Online]. Available: https://discrete.openmathbooks.org/dmoi3/
