Section 2: Real-Time Application Questions
Q6. Manufacturing
Question: A company produces electronic chips. The probability of a chip being defective is 0.04. Find the probability of defective and non-defective chips.

Solution:

Given:
- Probability of defective chip = 0.04
- Probability of non-defective chip = 1 - 0.04
Formula:
\[
P(X=0)=1-p
\]

\[
P(X=1)=p
\]

Calculation:
\[
P(Defective)=0.04
\]

\[
P(Non-defective)=1-0.04=0.96
\]

Final Answer:
- Defective = 0.04 (4%)
- Non-defective = 0.96 (96%)
Q7. Healthcare
Question: The probability of a patient recovering after treatment is 0.9. Calculate the mean and variance.

Solution:

Given:
\[
p=0.9,\quad q=1-0.9=0.1
\]

Mean formula:
\[
Mean=p=0.9
\]

Variance formula:
\[
Variance=p(1-p)
\]

\[
=0.9(0.1)=0.09
\]

Final Answer:
- Mean = 0.9
- Variance = 0.09
Q8. E-commerce
Question: The probability of a customer clicking an advertisement is 0.35. Find the probability of not clicking.

Solution:

Given:
\[
p=0.35
\]

Formula:
\[
P(X=0)=1-p
\]

Calculation:
\[
P(X=0)=1-0.35=0.65
\]

Final Answer:

Probability of not clicking = 0.65 (65%)
Q9. Education
Question: A student has a probability of 0.7 of answering a question correctly. Find the probability of giving a wrong answer and calculate the variance.

Solution:

Given:
\[
p=0.7
\]

Probability of wrong answer:
\[
q=1-p=1-0.7=0.3
\]

Variance:
\[
Variance=p(1-p)
\]

\[
=0.7(0.3)=0.21
\]

Final Answer:
- Probability of wrong answer = 0.3
- Variance = 0.21
Q10. Machine Learning
Question: An ML model predicts whether an email is spam. The probability of spam is 0.65. Find P(X=1), P(X=0), mean and variance.

Solution:

Given:
\[
p=0.65
\]

Probability of spam:
\[
P(X=1)=0.65
\]

Probability of not spam:
\[
P(X=0)=1-0.65=0.35
\]

Mean:
\[
Mean=p=0.65
\]

Variance:
\[
Variance=p(1-p)
\]

\[
=0.65(0.35)=0.2275
\]

Final Answer:
- P(X=1) = 0.65
- P(X=0) = 0.35
- Mean = 0.65
- Variance = 0.2275

Section 3: Advanced Questions
Q11. Find the possible values of p
Question: If the variance of a Bernoulli distribution is 0.21, find the possible values of p.

Solution:

Given:
\[
Variance=0.21
\]

Formula:
\[
p(1-p)=0.21
\]

Expanding:
\[
p-p^2=0.21
\]

Rearranging:
\[
p^2-p+0.21=0
\]

Using the quadratic formula:
\[
p=\frac{-b\pm\sqrt{b^2-4ac}}{2a}
\]

Substituting:
\[
p=\frac{1\pm\sqrt{1-4(0.21)}}{2}
\]

\[
p=\frac{1\pm\sqrt{0.16}}{2}
\]

\[
p=\frac{1\pm0.4}{2}
\]

Therefore:
\[
p_1=0.7,\quad p_2=0.3
\]

Final Answer: p = 0.7 or p = 0.3.
Q12. Calculate variance and standard deviation
Question: If the mean of a Bernoulli distribution is 0.6, calculate its variance and standard deviation.

Solution:

Given:
\[
Mean=p=0.6
\]

Variance:
\[
Variance=p(1-p)
\]

\[
=0.6(0.4)=0.24
\]

Standard deviation:
\[
SD=\sqrt{Variance}
\]

\[
SD=\sqrt{0.24}=0.4899
\]

Final Answer:
- Mean = 0.6
- Variance = 0.24
- Standard deviation = 0.4899
Q13. Construct probability distribution
Question: If the probability of failure is 0.25, construct the probability distribution and calculate its mean.

Solution:

Given:
\[
P(Failure)=0.25
\]

Probability of success:
\[
P(Success)=1-0.25=0.75
\]

Probability distribution:
X	Outcome	Probability
0	Failure	0.25
1	Success	0.75

Mean:
\[
Mean=p=0.75
\]

Final Answer: Mean = 0.75.
Q14. Website Server Failure
Question: A website has a 20% probability of experiencing a server failure on a particular day. Calculate the probability distribution, mean and variance.

Solution:

Given:
\[
P(Failure)=0.20
\]

\[
P(No\ Failure)=1-0.20=0.80
\]

Probability distribution:
X	Outcome	Probability
0	No failure	0.80
1	Server failure	0.20

Mean:
\[
Mean=p=0.20
\]

Variance:
\[
Variance=p(1-p)
\]

\[
=0.20(0.80)=0.16
\]

Final Answer:
- Mean = 0.20
- Variance = 0.16
Q15. Find probability of success and failure
Question: If the mean of a Bernoulli distribution is 0.8, find the probability of success and failure.

Solution:

Given:
\[
Mean=p=0.8
\]

In a Bernoulli distribution:
\[
Mean=p
\]

Therefore:
\[
P(Success)=0.8
\]

\[
P(Failure)=1-0.8=0.2
\]

Final Answer:
- Probability of success = 0.8
- Probability of failure = 0.2

Section 4: Python Programming Questions
Q16. Generate a Bernoulli random variable using NumPy
Question: Generate a Bernoulli random variable using NumPy with probability 0.7.

Python Code:
import numpy as np
p = 0.7
x = np.random.binomial(n=1, p=p)
print("Bernoulli Random Variable:", x)

Sample Output:
Bernoulli Random Variable: 1

Explanation:
- n=1 represents one trial.
- p=0.7 represents the probability of success.
- Output is either 0 or 1.

Q17. Generate 100 Bernoulli trials and count the number of successes
Question: Generate 100 Bernoulli trials and count the number of successes.

Python Code:
import numpy as np
p = 0.7
trials = np.random.binomial(n=1, p=p, size=100)
success = np.sum(trials)
failure = len(trials) - success
print("Total Trials:", len(trials))
print("Number of Successes:", success)
print("Number of Failures:", failure)

Sample Output:
Total Trials: 100
Number of Successes: 68
Number of Failures: 32


Explanation:
- size=100 generates 100 random trials.
- np.sum() counts the successes because success is represented by 1.
- Total trials minus successes gives the number of failures.
Note: The output may change each time because the values are randomly generated.
Q18. Calculate PMF using SciPy
Question: Use SciPy to calculate PMF for X = 0 and X = 1 when p = 0.4.

Python Code:
from scipy.stats import bernoulli
p = 0.4
px0 = bernoulli.pmf(0, p)
px1 = bernoulli.pmf(1, p)
print("P(X=0):", px0)print("P(X=1):", px1)



Output:
P(X=0): 0.6
P(X=1): 0.4


Explanation:
- bernoulli.pmf() calculates the probability of a particular outcome.
- bernoulli.pmf(0, p) calculates failure probability.
- bernoulli.pmf(1, p) calculates success probability.
Q19. Plot a Bernoulli distribution using Matplotlib
Question: Plot a Bernoulli distribution using Matplotlib when p = 0.6.

Python Code:
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import bernoulli

p = 0.6

x = [0, 1]

y = bernoulli.pmf(x, p)

plt.bar(x, y)

plt.xlabel("Outcome")
plt.ylabel("Probability")
plt.title("Bernoulli Distribution (p=0.6)")

plt.xticks([0, 1])

plt.show()


Explanation:
- x = [0, 1] represents failure and success.
- bernoulli.pmf() calculates the probabilities.
- plt.bar() creates a bar chart.
- plt.show() displays the graph.



Q20. Compare two Bernoulli distributions using a graph
Question: Compare two Bernoulli distributions with p = 0.3 and p = 0.8 using a graph.

Python Code:
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import bernoulli

x = [0, 1]

p1 = 0.3
p2 = 0.8

y1 = bernoulli.pmf(x, p1)
y2 = bernoulli.pmf(x, p2)

width = 0.35

plt.bar(np.array(x) - width/2, y1, width, label="p = 0.3")
plt.bar(np.array(x) + width/2, y2, width, label="p = 0.8")

plt.xlabel("Outcome")
plt.ylabel("Probability")

plt.title("Comparison of Bernoulli Distributions")

plt.xticks(x, ["Failure (0)", "Success (1)"])

plt.legend()

plt.show()


Explanation:
- First distribution uses p = 0.3.
- Second distribution uses p = 0.8.
- plt.bar() displays both distributions.
- width controls the width of the bars.
- plt.legend() identifies both distributions.
