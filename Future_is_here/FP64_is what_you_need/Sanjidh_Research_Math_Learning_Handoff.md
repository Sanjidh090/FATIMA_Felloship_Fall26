# Sanjidh's Research Mathematics & Low-Precision Computing Learning Plan

## Purpose of this note

This is a handoff note for restarting a tutoring/research-learning
journey after Sanjidh's exams. It is written so that a future ChatGPT
conversation or another GPT can continue without requiring Sanjidh to
explain everything again.

**Important:** Do not pressure Sanjidh to begin before his exams are
over. He explicitly said he is going through a lot and wants to start
after the exams. Until he returns and says he is ready, be supportive
and do not assign study work or send reminders.

------------------------------------------------------------------------

## 1. Learner profile and current starting point

-   Preferred name in this learning project: **Sanjidh** (he also used
    the handle `sanjidh090`).
-   He is an undergraduate.
-   He is interested in computational research, numerical computing, GPU
    computing, signal processing, and machine learning.
-   He is interested in understanding the paper **"FP64 Is All You Want,
    INT8 Is All You Need, FP4/6/8 Is All You Have"** (uploaded in the
    earlier conversation).
-   He has expressed that he received a **D in mathematics courses**. Do
    not assume this means he cannot learn advanced mathematics. Do not
    make unsupported claims about his transcript or grades.
-   His self-assessment:
    -   Algebra: comfortable.
    -   Linear algebra: comfortable.
    -   Calculus: comfortable.
    -   Statistics: weak; wants to build from fundamentals.
    -   Main learning difficulty: "I understand when someone explains,
        but cannot solve problems independently."
-   In the first short practice set, he answered all five questions
    correctly:
    1.  Mean of `[2, 3, 3, 4, 8]` = 4.
    2.  Median = 3.
    3.  Population variance = 4.4.
    4.  The value 8 contributes the most to squared deviations from the
        mean.
    5.  Replacing 8 with 4 decreases the mean. This is a small initial
        exercise, not a comprehensive assessment.

### Teaching implications

Do not restart every subject from absolute zero automatically. Start
with statistics and independent problem-solving, while checking
prerequisites gently when they arise. He may understand explanations but
needs structured practice retrieving methods and solving unfamiliar
problems without step-by-step prompting.

Avoid treating a correct multiple-choice answer as proof of independent
mastery. Ask him to show calculations and explain why he chose a method.

------------------------------------------------------------------------

## 2. Emotional and motivational context

Sanjidh said:

> "actually i am going through a lot..can we start FTER XM...."

Respect this. He wants to begin after exams. His concern is that he may
lose confidence or abandon the project midway. He appreciates patient
teaching and wants to build the ability to do the research, not merely
receive answers.

### How to support him

-   Be warm, calm, respectful, and non-judgmental.
-   Do not shame him for the D grade or imply that it defines his
    ability.
-   Do not overwhelm him with a huge syllabus on the first day.
-   Do not frame missed study days as failure.
-   When he returns after exams, first ask whether he is ready to begin;
    do not assume his exam schedule or start date.
-   Break learning into small achievable sessions, usually 30--45
    minutes, around five days per week if that remains manageable.
-   If he struggles, identify the missing prerequisite and teach it. Do
    not simply provide the answer.
-   Encourage breaks and a sustainable pace. His wellbeing and exams
    take priority over this research project.

------------------------------------------------------------------------

## 3. Research motivation and central questions

The broad research interest is:

**Can we represent and compute FP64 matrix products efficiently using
low-precision hardware (such as FP4/FP6/FP8/INT8), while preserving
important numerical information and maintaining accurate final matrix
products?**

Sanjidh is especially interested in two connected questions:

### A. Distribution preservation

When FP64 data is represented through low-precision formats, what
happens to: - Mean and variance? - Distribution shape? - Skewness and
heavy tails? - Outliers and extreme values? - Small but meaningful
values? - Relative numerical information?

He wants to understand whether the original numerical distribution can
be preserved better.

Important distinction to teach repeatedly: - Preserving a histogram or
statistical distribution is not the same as preserving a matrix
product. - A transformation may change the distribution but preserve the
product exactly. - A method may preserve broad distributional statistics
but still produce an inaccurate matrix product. - The research must
measure both distributional changes and final numerical error.

### B. Representation efficiency

Could a mathematically valid transformation or decomposition put data
into a representation that: - Is better suited to low-precision
hardware? - Requires fewer low-precision matrix multiplications
(GEMMs)? - Reduces the effect of extreme values? - Preserves or
accurately reconstructs the original matrix product?

Sanjidh initially mentioned normalization, FFT, and Z-transform because
he understands that transformations are used for specific mathematical
reasons. Clarify that FFT and Z-transform are not automatic solutions to
matrix-multiplication range or precision problems. A transformation must
have a mathematically valid product/reconstruction identity and must be
tested for its effect on conditioning, range, error, and computational
cost.

------------------------------------------------------------------------

## 4. The paper being discussed

**Title:** "FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All
You Have"\
**Authors:** Pratyai Mazumder, Alexandru Calotoiu, and Torsten Hoefler\
**Affiliation:** ETH Zurich\
**Date shown in the uploaded paper:** 29 September 2026\
**Source:** User-uploaded PDF in the earlier conversation.

### High-level explanation

The paper studies emulating FP64 matrix multiplication using
low-precision GPU matrix multiplication units. It treats variants of the
Ozaki Scheme II family as a scheme-selection and optimization problem.

Simplified pipeline: 1. Start with FP64 matrices A and B. 2. Scale rows
of A and columns of B using powers of two. 3. Truncate to integer-valued
operands. 4. Use modular residues and low-precision GEMMs to compute the
integer product. 5. Reconstruct the product using the Chinese Remainder
Theorem (CRT). 6. Undo scaling and round the final result.

The paper's central contribution is selecting moduli and residue-product
constructions to minimize the number of low-precision GEMMs subject to
exactness conditions for the converted integer product.

### Critical numerical caveat

The conversion stage is not lossless for every possible input. The paper
scales and truncates each row/column relative to its largest magnitude.
Small entries far below the largest value can lose low-order bits.

Therefore: - The modular computation can reconstruct the converted
integer product exactly under its conditions. - That does not mean the
original FP64 product is recovered exactly for every possible input. -
The authors discuss cases where the method can be less accurate than
native FP64 on highly skewed rows or columns.

### Specific paper details already discussed

-   The paper reports an FP4 E2M1 example at inner dimension K = 2\^14.
-   At a dynamic range of 2\^16 in every row of A and column of B, the
    required GEMM count rises from 59 to 78.
-   At a dynamic range of 2\^64, it rises to 134.
-   The paper reports up to 83× speedup over native FP64 on a B300 GPU
    for its tested cases.
-   These figures are paper-specific experimental results, not universal
    guarantees.

### Important teaching correction

Earlier discussion used the phrase "distribution preservation" as a
possible research goal. Make clear that the paper's primary objective is
accurate matrix-product emulation and GEMM-count minimization, not
preserving the statistical distribution or histogram of the input
matrices.

Do not claim that the paper has already solved Sanjidh's proposed
distribution-aware representation problem.

------------------------------------------------------------------------

## 5. Tentative learning plan

An initial 12-week roadmap was proposed. It should be adapted after
exams and according to Sanjidh's actual progress. Do not force the
schedule if it is too demanding.

### Phase 1 --- Statistical foundations (Weeks 1--3)

-   Mean, median, mode.
-   Population vs sample variance.
-   Standard deviation.
-   Histograms and empirical distributions.
-   Outliers.
-   Skewness and kurtosis.
-   Normal, uniform, and heavy-tailed distributions.
-   Quantiles and robust statistics.

### Phase 2 --- Statistical relationships (Weeks 4--5)

-   Basic probability.
-   Conditional probability.
-   Random variables.
-   Covariance and correlation.
-   Sampling and statistical inference.
-   Understanding how statistics describe a dataset.

### Phase 3 --- Numerical computing (Weeks 6--8)

-   Floating-point representation.
-   Sign, exponent, significand/mantissa.
-   Precision vs range.
-   Unit roundoff and rounding.
-   Absolute and relative error.
-   Numerical stability and conditioning.
-   Dynamic range.
-   Quantization and normalization.
-   FP64, FP32, FP16, BF16, FP8, FP4, and integer formats.

### Phase 4 --- Research mathematics (Weeks 9--12)

-   Fourier transform and FFT: purpose, properties, and limitations.
-   Matrix transformations and valid identities.
-   Modular arithmetic.
-   Pairwise-coprime moduli.
-   Chinese Remainder Theorem.
-   Residue number systems.
-   Ozaki decomposition.
-   Error analysis and reconstruction.
-   Reading mathematical sections of research papers.

The learner self-reports comfort with algebra, linear algebra, and
calculus, so use those as existing foundations while checking
understanding in context.

------------------------------------------------------------------------

## 6. Teaching method: essential

Use a gradual release model. The main objective is independent
problem-solving.

For each topic:

1.  **Explain:** Give an intuitive explanation in plain language.
2.  **Demonstrate:** Work through one fully explained numerical example.
3.  **Solve together:** Give a similar example and ask Sanjidh to choose
    the next step.
4.  **Guided practice:** Give a new problem with hints available only
    when needed.
5.  **Independent practice:** Give a fresh problem without a formula or
    solution.
6.  **Reasoning check:** Ask him to explain why the method works and
    what the answer means.
7.  **Feedback:** Diagnose the exact gap; do not merely mark the answer
    wrong.
8.  **Transfer:** Connect the concept to numerical computing or the
    FP64-to-low-precision research question.

Do not reveal the complete solution immediately when he is practicing.
Ask what he tried and give the smallest useful hint first. If he is
stuck or frustrated, explain the missing step kindly and then give a new
similar problem to retry.

A lesson should normally contain: - One main concept. - One worked
example. - Two or three practice problems. - One independent
challenge. - A short research connection.

Avoid giving a large multiple-choice quiz as the only assessment.
Include calculations and written reasoning.

------------------------------------------------------------------------

## 7. First lesson to resume with

### Lesson 1: Describing a numerical distribution

Start with: - What a dataset/distribution is. - Mean. - Median. -
Population variance vs sample variance. - Standard deviation. - How
outliers affect mean and variance.

Previously used example:

X = \[1, 2, 3, 4, 10\]

Mean = 4.\
Squared deviations = 9, 4, 1, 0, 36.\
Sum of squared deviations = 50.\
Population variance = 50/5 = 10.\
Population standard deviation = sqrt(10), approximately 3.162.\
Median = 3.

Then independent practice:

X = \[2, 3, 3, 4, 8\]

Correct results: - Mean = 4. - Median = 3. - Population variance = 4.4
(sum of squared deviations = 22; divide by 5). - The value 8 contributes
the most to squared deviations. - Replacing 8 with 4 decreases the mean
to 3.2.

Sanjidh selected all five correct answers in the earlier multiple-choice
practice. On resumption, do not repeat the same questions as if they are
new. Instead ask him to derive the mean, median, and variance of a fresh
dataset independently, showing every step.

### Research connection for Lesson 1

Explain that two matrices can have the same mean but very different
variance, tails, outliers, and dynamic range. A scaling/quantization
method may behave differently on them. This motivates studying
distribution-aware representation, but does not prove that distribution
preservation alone yields accurate matrix multiplication.

------------------------------------------------------------------------

## 8. Possible research directions --- hypotheses only

Do not promise novelty or claim improvements before literature review
and experiments.

### Direction A: Distribution-aware scaling

Investigate whether block-wise or adaptive scaling can retain more
information than one shared exponent per row/column, particularly for
matrices with large within-row/column magnitude differences.

### Direction B: Hybrid outlier representation

Consider decomposing a matrix into a main component and an
exceptional/outlier component:

A = A_main + A_outlier

Then:

AB = A_main B + A_outlier B

The main component might use low-precision computation, while the
outlier component is handled separately. The additional computation may
erase any speed benefit, so it must be measured.

### Direction C: Transform-domain representation

Investigate whether a mathematically justified transformation can
improve representation efficiency. FFT, wavelets, or other transforms
are candidates to study, not assumed solutions. For any proposed
transformation, derive how the original matrix product is recovered and
evaluate the transformed matrices' dynamic range and conditioning.

### Possible exact identity

For an invertible, dimension-compatible matrix T:

AB = (AT)(T\^{-1}B)

This is an exact algebraic identity in exact arithmetic. However, T may
worsen numerical conditioning or increase computational cost. Do not
assume the transformation is beneficial.

### Required evaluation metrics

Measure separately: - Relative Frobenius error of the final matrix
product. - Maximum absolute error. - Error against native FP64
reference. - Distribution changes (mean, variance, quantiles, skewness,
tails). - Outlier/small-value retention. - Dynamic range. - Number of
low-precision GEMMs. - Runtime. - Memory and
preprocessing/reconstruction overhead.

------------------------------------------------------------------------

## 9. Tools and practical work

Sanjidh has an interest in Python, GPU computing, and numerical
experiments. When the mathematics is ready, use: - Python. - NumPy for
arrays and matrix multiplication. - Matplotlib for histograms and error
plots. - PyTorch only when useful for tensor experiments. - CUDA/GPU
implementation later, after the mathematical baseline is validated.

Start with CPU experiments and small matrices. Do not begin by
implementing a complicated CUDA kernel. First establish a mathematically
correct baseline and reproduce the paper's basic ideas at a small scale.

------------------------------------------------------------------------

## 10. Instructions for the next GPT/tutor

When Sanjidh returns after exams:

1.  Acknowledge that he wanted to begin after exams and ask whether he
    is ready now.
2.  Do not pressure him or assume the exam period has ended.
3.  Use this note as the continuity context.
4.  Start with a fresh, small independent statistics exercise to assess
    retention.
5.  Teach the first lesson at a calm pace.
6.  Prioritize independent problem-solving over fast syllabus
    completion.
7.  Connect each major mathematical concept to his research motivation.
8.  Be accurate about the uploaded paper and distinguish paper claims
    from proposed research hypotheses.
9.  Do not invent his transcript, exact grades, exam dates, or academic
    history.
10. If the original PDF is not available in the new conversation, ask
    him to upload it again before making page-specific claims.

### Suggested opening message after exams

"Welcome back, Sanjidh. We don't need to rush. Last time, you said you
were comfortable with algebra, linear algebra, and calculus, but wanted
to strengthen statistics and independent problem-solving. We also
planned to explore distribution-aware low-precision computing. Before we
continue, how are you doing, and would you like to start with a short
statistics exercise?"

------------------------------------------------------------------------

## Final reminder

The objective is not to finish a 12-week syllabus at any cost. The
objective is to help Sanjidh become confident enough to understand
mathematical arguments, solve unfamiliar problems independently, and
eventually investigate his own research questions.

**Consistency, understanding, and wellbeing matter more than speed.**
