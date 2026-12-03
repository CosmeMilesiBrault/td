# TD 5 — Solutions: Rotation of a Molecule, Measurement of the Electron Spin

*Course: Quantum Physics (end of Bachelor in Physics)*

---

## Part 13.1 — Rotational spectrum of the CO molecule

In the rigid rotor model the bond length $d_0$ is fixed and the molecule is a dumbbell of masses
$m_{\rm C}$ and $m_{\rm O}$ separated by $d_0$, with moment of inertia about the centre of mass

$$I=\mu d_0^2,\qquad \mu=\frac{m_{\rm C}m_{\rm O}}{m_{\rm C}+m_{\rm O}}.$$

---

### Question 1 — Rotational Hamiltonian, eigenvalues and degeneracy

**Hamiltonian.** For a rigid rotation about the centre of mass the kinetic energy is purely rotational,

$$\hat H_{\rm rot}=\frac{\hat{\mathbf L}^2}{2I}=\frac{\hat{\mathbf L}^2}{2\mu d_0^2}.$$

Since $\hat H_{\rm rot}$ depends only on $\hat{\mathbf L}^2$, it commutes with $\hat{\mathbf L}^2$ and $\hat L_z$;
the common eigenbasis is the angular-momentum basis $\{|\ell,m\rangle\}$ with wavefunctions the spherical harmonics $Y_\ell^m(\theta,\varphi)$.

**Eigenvalues.** Using $\hat{\mathbf L}^2\,|\ell,m\rangle=\hbar^2\ell(\ell+1)\,|\ell,m\rangle$ with $\ell=0,1,2,\dots$,

$$\boxed{\,E_\ell=\frac{\hbar^2}{2I}\,\ell(\ell+1)\,}$$

It is customary to write the energies in wavenumbers, $E_\ell/hc = B\,\ell(\ell+1)$, with the **rotational constant**

$$B=\frac{h}{8\pi^2 cI}=\frac{\hbar^2}{2Ihc}\qquad (\text{in cm}^{-1}).$$

Successive levels are separated by $E_{\ell+1}-E_\ell=\dfrac{\hbar^2}{I}(\ell+1)$: the ladder is *not* equally spaced.

**Degeneracy.** For a given $\ell$, the quantum number $m$ takes the $2\ell+1$ values $m=-\ell,\dots,+\ell$, and $E_\ell$ does not depend on $m$:

$$\boxed{\,g_\ell=2\ell+1\,}$$

(This degeneracy is lifted only if the molecule is placed in an external field.)

---

### Question 2 — Interpretation of the peaks: rotation–vibration transitions

**Total energy.** To first approximation vibration and rotation are separable (Born–Oppenheimer):

$$E(n,\ell)=\hbar\omega_0\Big(n+\tfrac12\Big)+hc\,B_n\,\ell(\ell+1),\qquad n=0,1,2,\dots$$

where $n$ is the vibrational quantum number and $B_n$ the rotational constant in the vibrational level $n$
(in the *strictly* rigid model $B_n=B$ for all $n$; we keep the index for later discussion).

In wavenumbers: $\tilde E(n,\ell)=\tilde\nu_0\left(n+\tfrac12\right)+B_n\,\ell(\ell+1)$, with $\tilde\nu_0=1/\lambda_0=2141.3\ {\rm cm^{-1}}$.

**Selection rules.** The molecule absorbs IR radiation through its electric dipole $\hat{\mathbf d}=q\,\hat x\,\mathbf e_r$ (CO is heteronuclear, so it has a permanent dipole). The transition amplitude factorises:

* **Vibrational part** ($\hat x$ = displacement along the bond). With the harmonic-oscillator operator
  $\hat x=\sqrt{\hbar/2\mu\omega_0}\,(\hat a+\hat a^\dagger)$,
  $$\langle 1|\hat x|0\rangle=\sqrt{\tfrac{\hbar}{2\mu\omega_0}}\neq 0,\qquad \langle n'|\hat x|n\rangle=0 \text{ unless } n'=n\pm1.$$
  Hence $\Delta n=\pm 1$; for absorption from the (populated) ground state, $\Delta n=+1$.

* **Rotational part.** The angular factor is $\langle \ell',m'|\cos\theta\,|\ell,m\rangle$ (dipole along the bond axis, rank 1).
  Using the recurrence relation of the spherical harmonics,
  $$\cos\theta\,Y_\ell^m=\sqrt{\frac{(\ell+1)^2-m^2}{(2\ell+1)(2\ell+3)}}\,Y_{\ell+1}^m
  +\sqrt{\frac{\ell^2-m^2}{(2\ell-1)(2\ell+1)}}\,Y_{\ell-1}^m,$$
  the matrix element is non-zero **only for $\Delta\ell=\pm1$**.

So an absorption line corresponds to $(n=0,\ \ell)\ \to\ (n=1,\ \ell+1)$ or $(n=1,\ \ell-1)$ — exactly the statement to be shown.

**Line positions.** The absorbed wavenumber is $\tilde\nu=\tilde E(1,\ell')-\tilde E(0,\ell)$:

* **R branch** ($\Delta\ell=+1$, $\ell'= \ell+1$):
  $$\tilde\nu_R(\ell)=\tilde\nu_0+B_1(\ell+1)(\ell+2)-B_0\,\ell(\ell+1),\qquad \ell=0,1,2,\dots$$
* **P branch** ($\Delta\ell=-1$, $\ell'=\ell-1$):
  $$\tilde\nu_P(\ell)=\tilde\nu_0+B_1(\ell-1)\ell-B_0\,\ell(\ell+1),\qquad \ell=1,2,3,\dots$$

In the rigid approximation $B_0=B_1\equiv B$ these simplify to

$$\boxed{\ \tilde\nu_R(\ell)=\tilde\nu_0+2B(\ell+1),\qquad \tilde\nu_P(\ell)=\tilde\nu_0-2B\ell\ }$$

**Comparison with Figure 13.1.** The model predicts:

1. two combs of lines on either side of the band centre $\tilde\nu_0$;
2. equal spacing $2B$ between neighbouring lines within each branch;
3. **no line at the centre**: the gap between $\tilde\nu_P(1)=\tilde\nu_0-2B$ and $\tilde\nu_R(0)=\tilde\nu_0+2B$ has width $4B$, because $\ell\ge0$ (the $\Delta\ell=0$ "Q branch" is forbidden for a $\Sigma$ diatomic molecule).

This is precisely what the figure shows: a series of peaks on both sides of $\tilde\sigma_0$, a central gap between
$2139.39$ and $2147.04\ {\rm cm^{-1}}$, and near-equidistant peaks. The peaks are therefore *combined rotation–vibration* transitions: the band $\tilde\sigma_0$ was in fact the *envelope* of the whole rotational structure, resolved here.

---

### Question 3 — Bond length $d_0$, and discussion of the rigid rotor model

**Reading the data.** Assigning $J\equiv\ell$: the R-branch lines are $2147.04$ ($\ell=0$), $2150.81$ ($\ell=1$), … and the P-branch lines are $2139.39$ ($\ell=1$), $2135.51$ ($\ell=2$), … down to $2081.96$ ($\ell=15$).

**Rigid estimate.** Mean spacing between adjacent lines:

$$\overline{\Delta\tilde\nu}=\tfrac12(4.10+3.54)\simeq 3.8\ {\rm cm}^{-1}=2B \ \Rightarrow\ B\simeq1.9\ {\rm cm}^{-1}.$$

(Equivalently, the central gap $2147.04-2139.39=7.65\ {\rm cm}^{-1}=4B$ gives $B\simeq1.91\ {\rm cm}^{-1}$.)

**Moment of inertia.**

$$I=\frac{h}{8\pi^2 cB}=\frac{6.626\times10^{-34}}{8\pi^2(2.998\times10^{10})(1.91)}\simeq1.46\times10^{-46}\ {\rm kg\,m^2}.$$

**Reduced mass** (using $^{12}{\rm C}$ and $^{16}{\rm O}$, $m_{\rm C}=12\,u$, $m_{\rm O}\simeq16\,u$):

$$\mu=\frac{12\times16}{28}\,u=6.857\,u=1.139\times10^{-26}\ {\rm kg}.$$

**Bond length:**

$$\boxed{\ d_0=\sqrt{\frac{I}{\mu}}=\sqrt{\frac{1.46\times10^{-46}}{1.139\times10^{-26}}}\simeq1.13\,{\rm \AA}=113\ {\rm pm}\ }$$

in excellent agreement with the tabulated equilibrium distance of CO ($1.128$ Å).

**Discussion — is the rigid rotor a good model?** The rigid model assumes a *fixed* $d_0$ and predicts strictly equidistant lines. The high-resolution data show two systematic deviations:

1. **The spacing is not constant.** In the P branch it grows from $3.88$ to $4.32\ {\rm cm}^{-1}$; in the R branch it shrinks from $3.77$ to $3.30\ {\rm cm}^{-1}$ (which ultimately produces the R-branch "band head" just beyond the plotted range). The refined analysis by **combination differences**,
   $$R(\ell-1)-P(\ell+1)=2B_0(2\ell+1),\qquad R(\ell)-P(\ell)=2B_1(2\ell+1),$$
   applied to the measured lines gives *constants*
   $$B_0\simeq1.922\ {\rm cm}^{-1},\qquad B_1\simeq1.904\ {\rm cm}^{-1}.$$
   $B_1<B_0$ means the molecule rotates *more slowly* in the excited vibrational state: in the anharmonic potential the mean bond length $\langle d\rangle$ increases with $n$ (vibration–rotation coupling). The "bond length" deduced from $B_0$, $\sqrt{I_0/\mu}\simeq1.131$ Å, is the average length in $n=0$, slightly larger than the equilibrium value — the rigid rotor with a single $d_0$ is only an approximation.

2. **Centrifugal distortion.** At large $\ell$ the centrifugal force stretches the bond, adding the correction $-D\,\ell^2(\ell+1)^2$ to the energy (with $D\ll B$). This is the ultimate origin of the R-branch band head.

3. **Band centre.** The measured centre, $(2139.39+2147.04)/2\simeq2143.2\ {\rm cm}^{-1}$, differs slightly from $\tilde\sigma_0=2141.3\ {\rm cm}^{-1}$ inferred from the rounded value $\lambda_0=4.67\ \mu{\rm m}$; moreover anharmonicity makes the true $n=0\to1$ interval differ from the harmonic $\hbar\omega_0$.

**Conclusion:** the rigid rotor + harmonic oscillator model captures the physics (two branches, spacing $2B$, central gap, correct $d_0$ to ~1%), but high-resolution data reveal the non-rigidity of the bond, the $n$-dependence of $B$, and anharmonicity.

---

## Part 13.2 — Measurement of the electron spin

Notation: $\hat{\boldsymbol\sigma}=\frac{2}{\hbar}\hat{\mathbf S}$, so $\hat\sigma_{x,y,z}=\frac{2}{\hbar}\hat S_{x,y,z}$; hats are dropped below.
Basis $\{|u\rangle,|d\rangle\}$ of eigenvectors of $\sigma_z$, and

$$\sigma_z=\begin{pmatrix}1&0\\0&-1\end{pmatrix},\quad
\sigma_x=\begin{pmatrix}0&1\\1&0\end{pmatrix},\quad
\sigma_y=\begin{pmatrix}0&-i\\i&0\end{pmatrix},\qquad
|r\rangle=\tfrac{1}{\sqrt2}(|u\rangle+|d\rangle),\quad
|l\rangle=\tfrac{1}{\sqrt2}(|u\rangle-|d\rangle).$$

### 13.2.1

**Question 1 — Eigenvalues of $\hat S^2$ and $\hat S_z$.**
For a spin $s=\tfrac12$ electron:

$$\hat S^2\,|s,m_s\rangle=\hbar^2 s(s+1)\,|s,m_s\rangle
\;\Rightarrow\;
\boxed{\langle \hat S^2\rangle=\hbar^2\cdot\tfrac12\cdot\tfrac32=\tfrac34\hbar^2}$$

$$\hat S_z\,|s,m_s\rangle=\hbar m_s\,|s,m_s\rangle,\quad m_s=\pm\tfrac12
\;\Rightarrow\;
\boxed{\ \hat S_z=\pm\tfrac{\hbar}{2}\ }$$

Correspondingly the *reduced* operator has $\sigma_z|u\rangle=+|u\rangle$, $\sigma_z|d\rangle=-|d\rangle$ (eigenvalues $\pm1$), and
$\sigma_x^2=\sigma_y^2=\sigma_z^2=\mathbb 1$, so $\sigma^2=\sigma_x^2+\sigma_y^2+\sigma_z^2=3\,\mathbb 1$ (eigenvalue $3$, consistently with $\tfrac{4}{\hbar^2}\cdot\tfrac34\hbar^2=3$).

*Derivation of the matrices from the ladder operators.* With $s=\tfrac12$, the given relations $\hat S_\pm|s,m_s\rangle=\hbar\sqrt{s(s+1)-m_s(m_s\pm1)}\,|s,m_s\pm1\rangle$ give, in reduced form $\sigma_\pm=\sigma_x\pm i\sigma_y=(2/\hbar)S_\pm$:

$$\sigma_+|d\rangle=2|u\rangle,\quad \sigma_+|u\rangle=0,\qquad
\sigma_-|u\rangle=2|d\rangle,\quad \sigma_-|d\rangle=0,$$

i.e. $\sigma_+=\begin{pmatrix}0&2\\0&0\end{pmatrix}$, $\sigma_-=\begin{pmatrix}0&0\\2&0\end{pmatrix}$, hence

$$\sigma_x=\tfrac12(\sigma_++\sigma_-)=\begin{pmatrix}0&1\\1&0\end{pmatrix},\qquad
\sigma_y=\tfrac{1}{2i}(\sigma_+-\sigma_-)=\begin{pmatrix}0&-i\\i&0\end{pmatrix},$$

and $\sigma_z$ is diagonal with entries $(+1,-1)$ by definition of $|u\rangle,|d\rangle$. One checks
$|r\rangle,|l\rangle$ are the $\pm1$ eigenvectors of $\sigma_x$.

---

### 13.2.2 — The apparatus

The device measures $\sigma$ along the direction of its arrow and displays the result on a dial; each press of the button performs **one** projective measurement. Initially the spin state is arbitrary.

**Question 2 — Arrow along $+z$.**
The measured observable is $\sigma_z$, whose spectrum is $\{+1,-1\}$. The dial can only display

$$\boxed{\ +1\ \text{or}\ -1\ }$$

(i.e. $S_z=\pm\hbar/2$). No other value can ever appear — the outcome is quantised. The respective probabilities $|\langle u|\psi\rangle|^2$ and $|\langle d|\psi\rangle|^2$ depend on the (arbitrary) initial state $|\psi\rangle$.

**Question 3 — The dial reads $+1$.**
By the collapse (projection) postulate, immediately after the measurement the state is the eigenvector of $\sigma_z$ with eigenvalue $+1$:

$$\boxed{\ |\psi\rangle=|u\rangle\ }$$

**Question 4 — Second measurement, same orientation.**
$|u\rangle$ is an eigenstate of the measured observable: repeating the measurement yields the *same* eigenvalue with certainty ( Born rule, $P(+1)=|\langle u|u\rangle|^2=1$):

$$\boxed{\ \text{dial reads } +1 \text{ with probability } 1.\ }$$

This illustrates that a first measurement *prepares* an eigenstate and destroys the initial superposition.

**Question 5 — Arrow flipped by 180° (along $-z$).**
Measuring along $-z$ means measuring the observable $-\sigma_z$. Since $\sigma_z|u\rangle=+|u\rangle$, we have $(-\sigma_z)|u\rangle=-|u\rangle$: the state is still an eigenstate, with eigenvalue $-1$:

$$\boxed{\ \text{dial reads } -1 \text{ with probability } 1\ }$$

and the spin remains $|u\rangle$ (it was an eigenstate of the measured observable; nothing is changed). *Physically:* the spin of $\hbar/2$ along $+z$ is indeed "down" with respect to the new axis.

**Question 6 — Arrow along $+x$ (rotated by 90°).**
The measured observable is $\sigma_x$, with eigenstates $|r\rangle$ (eigenvalue $+1$) and $|l\rangle$ (eigenvalue $-1$). Expand the current state:

$$|u\rangle=\tfrac{1}{\sqrt2}\big(|r\rangle+|l\rangle\big).$$

By the Born rule:

$$\boxed{\ P(+1)=|\langle r|u\rangle|^2=\tfrac12,\qquad P(-1)=|\langle l|u\rangle|^2=\tfrac12\ }$$

The dial displays $+1$ or $-1$, each with probability $\tfrac12$ (never $0$). After the measurement the state has collapsed onto the corresponding eigenvector:

$$\text{outcome } +1 \Rightarrow |\psi\rangle=|r\rangle=\tfrac{1}{\sqrt2}(|u\rangle+|d\rangle),\qquad
\text{outcome } -1 \Rightarrow |\psi\rangle=|l\rangle=\tfrac{1}{\sqrt2}(|u\rangle-|d\rangle).$$

(Check: the mean of many runs is $\tfrac12(+1)+\tfrac12(-1)=\langle u|\sigma_x|u\rangle=0$.)

**Question 7 — Protocol to prepare $|u\rangle$.**
A projective measurement *prepares* the eigenstate associated with the observed result. Protocol:

1. Orient the apparatus along $+z$ and press the button (measure $\sigma_z$).
2. **If the dial reads $+1$**: the spin is now $|u\rangle$ — done.
3. **If the dial reads $-1$**: the spin is in $|d\rangle$ and, crucially, simply repeating the measurement will *never* help ($|d\rangle$ is an eigenstate: the dial will keep reading $-1$). One must either
   * discard this copy, take a fresh spin from the source and go back to step 1 (success probability $1/2$ per trial; after $N$ rounds, $1-2^{-N}$), **or**
   * apply an operation that flips the spin — e.g. let it undergo a resonant $\pi$-pulse (a $180°$ rotation of the spin, realisable with an oscillating magnetic field) — which maps $|d\rangle\to|u\rangle$.

The resulting state is the $\sigma_z$ eigenstate with eigenvalue $+1$, i.e. $|u\rangle$, with certainty. (The spin prepared in Question 3 is already in this state.)

**Question 8 — Measurement along $\hat{\mathbf n}$ at angle $\theta$ from $z$ (in the $xz$ plane).**
The unit vector is $\hat{\mathbf n}=(\sin\theta,\,0,\,\cos\theta)$ and the measured observable is

$$\sigma_n=\boldsymbol\sigma\cdot\hat{\mathbf n}=\sigma_x\sin\theta+\sigma_z\cos\theta
=\begin{pmatrix}\cos\theta&\sin\theta\\ \sin\theta&-\cos\theta\end{pmatrix}.$$

*Spectrum.* $\sigma_n^2=(\sigma_x\sin\theta+\sigma_z\cos\theta)^2=\sin^2\theta+\cos^2\theta= \mathbb 1$ (the cross term vanishes because $\{\sigma_x,\sigma_z\}=0$), so both eigenvalues are $\pm1$ — the dial can only ever display $\pm1$, whatever the orientation.

*Eigenvectors.* Solving $(\sigma_n-\lambda)\binom{a}{b}=0$ for $\lambda=\pm1$:

$$|+n\rangle=\cos\tfrac{\theta}{2}\,|u\rangle+\sin\tfrac{\theta}{2}\,|d\rangle,\qquad
|-n\rangle=\sin\tfrac{\theta}{2}\,|u\rangle-\cos\tfrac{\theta}{2}\,|d\rangle,$$

(which reduce to $|u\rangle,|d\rangle$ for $\theta=0$ and to $|r\rangle,|l\rangle$ for $\theta=90°$, as they must).

*Probabilities from the state $|u\rangle$* (prepared with the protocol of Question 7):

$$\boxed{\ P(+1)=|\langle +n|u\rangle|^2=\cos^2\tfrac{\theta}{2}=\frac{1+\cos\theta}{2},\qquad
P(-1)=|\langle -n|u\rangle|^2=\sin^2\tfrac{\theta}{2}=\frac{1-\cos\theta}{2}\ }$$

*Mean value:*

$$\langle\sigma_n\rangle=(+1)\cos^2\tfrac{\theta}{2}+(-1)\sin^2\tfrac{\theta}{2}
=\boxed{\ \cos\theta\ }$$

(consistently with the direct computation $\langle u|\sigma_n|u\rangle=\cos\theta\,\langle u|\sigma_z|u\rangle=\cos\theta$).

*Conclusion.*
The mean result $\langle\sigma_n\rangle=\cos\theta=\hat{\mathbf n}\cdot\hat{\mathbf z}$ behaves **as if the spin carried a classical unit vector along $+z$ whose projection on the measurement axis is being averaged** — the *average* of many measurements follows the classical picture. But each *individual* measurement only ever yields $+1$ or $-1$, with probabilities $(1\pm\cos\theta)/2$: the outcome is quantised, and for $\theta=90°$ the mean is $0$ although $0$ is never a possible reading. Quantum measurement thus reconciles two-level discreteness with a continuous angular response through statistics. This recovers Question 6 ($\theta=90°$: $\cos^2 45°=1/2$) and Question 5 ($\theta=180°$: $P(+1)=0$, certain $-1$).

---

## Appendix — numerical values used

| Quantity | Value |
|---|---|
| $\lambda_0$, $\tilde\sigma_0$ | $4.67\ \mu{\rm m}$, $2141.3\ {\rm cm}^{-1}$ |
| Band centre from data $\tfrac12(P(1)+R(0))$ | $2143.2\ {\rm cm}^{-1}$ |
| Central gap $R(0)-P(1)$ | $7.65\ {\rm cm}^{-1}=4B$ |
| Mean line spacing $2B$ | $\approx 3.8\ {\rm cm}^{-1}$ |
| $B_0$, $B_1$ (combination differences) | $1.922,\ 1.904\ {\rm cm}^{-1}$ |
| $\mu\,(^{12}{\rm C}^{16}{\rm O})$ | $6.857\ u=1.139\times10^{-26}\ {\rm kg}$ |
| $I=h/(8\pi^2cB)$ | $1.46\times10^{-46}\ {\rm kg\,m^2}$ |
| $d_0=\sqrt{I/\mu}$ | $1.13\ \text{Å}=113\ {\rm pm}$ (lit. $1.128$ Å) |
| $h$, $c$ | $6.626\times10^{-34}\ {\rm J\,s}$, $2.998\times10^{10}\ {\rm cm/s}$ |
