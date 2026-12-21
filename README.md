A. Current State
1. Stakeholders and Roles & Responsibilities
Mars' procurement, manufacturing, logistics and sustainability teams, along with suppliers and farmers, are responsible for managing supply chain activities and addressing their environmental impact.
2. Business Dynamics
Mars operates a global supply chain involving agricultural sourcing, manufacturing, packaging and distribution, generating greenhouse gas emissions across Scope 1, 2 and 3.
3. Actions
Mars is implementing renewable energy adoption, climate-smart agriculture, sustainable sourcing, manufacturing efficiency and lower-emission transportation to reduce its supply chain emissions.
B. Desired Future State
4. Stakeholders and Roles & Responsibilities
Internal teams, suppliers and logistics partners collaborate to integrate emissions reduction into supply chain operations and ensure accountability for sustainability performance.

5. Future Scenario
Mars aims to establish a low-carbon and resource-efficient supply chain by integrating sustainable practices across sourcing, manufacturing, packaging and logistics.
6. Goals
Achieve 50% full-value-chain emissions reduction by 2030 and Net Zero by 2050, against the 2015 baseline, while maintaining operational efficiency and business growth.




Business and operational teams should incorporate carbon intensity alongside production costs, productivity and operational performance when making supply chain decisions.



Establish a data-driven framework to balance emissions reduction, operational costs and supply chain efficiency.


Limited availability of primary supplier emissions data and reliance on estimates create challenges in improving the accuracy and granularity of Scope 3 emissions measurement.


Evaluating how carbon intensity can be integrated alongside cost, service and productivity metrics in procurement, manufacturing, packaging and logistics decisions.



Assessing the scalability and emissions reduction impact of climate-smart agriculture and sustainable sourcing practices across agricultural suppliers and farming partners.



Evaluating packaging material selection, product dimensions and pallet utilization to identify opportunities for reducing material consumption, transportation emissions and logistics costs.

Evaluating renewable energy and operational efficiency investments based on emissions reduction potential, implementation costs and impact on manufacturing and logistics performance.




Python Advanced Assessment – Complete Solutions

Assessment-oriented solutions for Questions 2–14

Dataset and imports
The solutions below assume the employee dataset is already loaded into a Pandas DataFrame named df. The column names used are: employee_id, name, department, city, age, years_experience, salary, projects_completed, rating, and joined_year.

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
Q2. NumPy array, transpose, and shape
Requirement: Convert salary, years_experience, and projects_completed into a 2D float64 NumPy array, transpose it, and print its shape.

arr = df[['salary', 'years_experience', 'projects_completed']].to_numpy(dtype=np.float64)
arr = arr.T
print(arr.shape)

Explanation:
• to_numpy(dtype=np.float64) converts the selected DataFrame columns into a two-dimensional NumPy array of float64 values.
• .T transposes rows and columns. If the original array has 100 employees and 3 columns, the transposed shape is (3, 100).
• .shape returns the dimensions of the array.
Q3. NumPy Boolean filtering
Requirement: Count employees whose salary is above the median salary AND whose years_experience is below the mean experience.

salary = df['salary'].to_numpy()
experience = df['years_experience'].to_numpy()

condition = (salary > np.median(salary)) & (experience < np.mean(experience))
print(np.sum(condition))

Explanation:
• np.median() calculates the median and np.mean() calculates the arithmetic mean.
• & means AND for NumPy Boolean arrays. Put each condition inside parentheses.
• np.sum(condition) counts True values because True is treated as 1 and False as 0.
Q4. NumPy slicing
Requirement: Create an array using age, salary, and projects_completed. Extract odd-indexed rows and reverse the column order.

arr = df[['age', 'salary', 'projects_completed']].to_numpy()
result = arr[1::2, ::-1]
print(result)

Explanation:
• The general format is array[rows, columns].
• 1::2 selects row indexes 1, 3, 5, ... (odd indexes).
• ::-1 reverses the selected columns.
Q5. NumPy broadcasting
Requirement: Create a 2D array from salary and projects_completed, then subtract the mean of each column from every value without using loops.

arr = df[['salary', 'projects_completed']].to_numpy(dtype=np.float64)
column_means = np.mean(arr, axis=0)
result = arr - column_means
print(result)

Explanation:
• axis=0 calculates one mean for each column.
• Broadcasting automatically subtracts the two column means from every row.
• For example, [[30000, 2], [40000, 4], [50000, 6]] has column means [40000, 4], producing [[-10000, -2], [0, 0], [10000, 2]].
Q6. Pandas loc filtering
Requirement: Select Engineering or Analytics employees with more than 5 years of experience and rating above the overall median rating. Display name, department, salary, and rating.

median_rating = df['rating'].median()

result = df.loc[
   (df['department'].isin(['Engineering', 'Analytics'])) &
   (df['years_experience'] > 5) &
   (df['rating'] > median_rating),
   ['name', 'department', 'salary', 'rating']
]
print(result)

Explanation:
• loc selects rows and columns using labels.
• isin([...]) checks whether department belongs to either listed department.
• The three conditions are combined using & (AND).
Q7. Pandas iloc selection
Requirement: Display the last 8 records and columns at positional indexes 1, 3, 5, and 7.

result = df.iloc[-8:, [1, 3, 5, 7]]
print(result)

Explanation:
• iloc uses integer positions rather than column names.
• -8: selects the final eight rows.
• [1, 3, 5, 7] selects the columns at those zero-based positions.
Q8. GroupBy aggregation and filtering
Requirement: For each department, calculate maximum salary and average projects_completed. Keep only departments whose maximum salary is greater than the overall median salary.

result = df.groupby('department').agg(
   max_salary=('salary', 'max'),
   avg_projects=('projects_completed', 'mean')
)

result = result[result['max_salary'] > df['salary'].median()]
print(result)

Explanation:
• groupby("department") divides the rows into department-wise groups.
• agg() performs multiple aggregations and assigns clear output column names.
• The final Boolean filter compares each department maximum with the median salary of the entire DataFrame.
• Useful related methods: sum(), mean(), min(), max(), count(), size(), transform(), and filter().
Q9. Pivot table
Requirement: Create a pivot table showing average salary for every combination of department and joined_year.

result = pd.pivot_table(
   df,
   values='salary',
   index='department',
   columns='joined_year',
   aggfunc='mean'
)
print(result)

Explanation:
• values specifies the numerical column to summarize.
• index specifies the row groups; columns specifies the column groups.
• aggfunc="mean" calculates the average for each department-year combination.
• Other common aggfunc values include sum, max, min, count, median, and std.
• Optional: fill_value=0 replaces missing combinations; margins=True adds All totals; aggfunc=["mean", "max"] calculates multiple summaries.
Q10. Matplotlib horizontal bar chart
Requirement: Plot average salary by department in descending order, with axis labels and a chart title.

result = df.groupby('department')['salary'].mean().sort_values(ascending=False)

plt.barh(result.index, result.values)
plt.xlabel('Average Salary')
plt.ylabel('Department')
plt.title('Average Salary by Department')
plt.gca().invert_yaxis()
plt.show()

Explanation:
• groupby() and mean() calculate average salary for each department.
• sort_values(ascending=False) orders the averages from highest to lowest.
• barh() creates a horizontal bar chart.
• invert_yaxis() places the highest value at the top.
Q11. OOP: class attributes and instance attributes
Requirement: Create an Employee class with company as a class attribute and employee_id, name, and salary as instance attributes. Create two objects.

class Employee:
   company = 'Analytics Corp'

   def __init__(self, employee_id, name, salary):
       self.employee_id = employee_id
       self.name = name
       self.salary = salary

emp1 = Employee(101, 'Aman', 50000)
emp2 = Employee(102, 'Rahul', 60000)

print(emp1.company, emp1.name, emp1.salary)
print(emp2.company, emp2.name, emp2.salary)

Explanation:
• A class attribute is shared by instances unless an instance overrides it.
• Instance attributes belong separately to each object.
• Employee.company accesses the class attribute directly.
Q12. Advanced Pandas task
Requirement: Create experience categories; summarize employees by department; filter departments; split and recombine the data; then merge employee ratings.

# (a) Create experience categories
df['experience_category'] = np.where(
   df['years_experience'] < 3, 'Beginner',
   np.where(df['years_experience'] <= 7, 'Intermediate', 'Expert')
)

# (b) Department summary
summary = df.groupby('department').agg(
   total_employees=('employee_id', 'count'),
   avg_salary=('salary', 'mean'),
   max_rating=('rating', 'max')
)

# (c) Keep departments meeting both conditions
filtered_summary = summary[
   (summary['avg_salary'] > df['salary'].mean()) &
   (summary['max_rating'] >= 4)
]
print(filtered_summary)

# (d) Split by joined year and concatenate
df_before = df[df['joined_year'] < 2020]
df_after = df[df['joined_year'] >= 2020]
combined = pd.concat([df_before, df_after], ignore_index=True)

# Prepare a separate rating DataFrame and merge it
rating_df = df[['employee_id', 'name', 'rating']]
final_df = pd.merge(
   combined.drop(columns=['name', 'rating']),
   rating_df,
   on='employee_id',
   how='left'
)

print(final_df)
print('Original records:', len(df))
print('Final records:', len(final_df))

Explanation:
• Beginner: experience below 3 years; Intermediate: 3 through 7 years inclusive; Expert: above 7 years.
• Named aggregation creates readable summary column names.
• The department filter uses AND, so both conditions must be true.
• concat() stacks the two DataFrames vertically. ignore_index=True resets row numbering.
• merge() joins the data using employee_id. The record count should remain the same when employee_id is unique in rating_df.
Q13. Advanced NumPy task: standardization
Requirement: Create a float64 array in the required column order, standardize each column, add 0.5 to the standardized salary column, filter positive salary and projects values, transpose, and print shape.

# (a) Create array in the specified order
arr = df[['salary', 'projects_completed', 'years_experience']].to_numpy(
   dtype=np.float64
)

# (b) Standardize each column: Z = (X - mean) / standard deviation
mean = np.mean(arr, axis=0)
std = np.std(arr, axis=0)
standardized = (arr - mean) / std

# (c) Add 0.5 to the standardized salary column
standardized[:, 0] += 0.5

# (d) Keep rows where standardized salary and projects are positive
condition = (standardized[:, 0] > 0) & (standardized[:, 1] > 0)
result = standardized[condition]

# (e) Transpose and display shape
result = result.T
print(result.shape)
print(result)

Explanation:
• The column order is salary (index 0), projects_completed (index 1), years_experience (index 2).
• axis=0 calculates mean and standard deviation separately for each column.
• Standardization uses Z = (X - mean) / standard deviation.
• standardized[:, 0] selects every row in the first column.
• np.std() uses population standard deviation by default (ddof=0).
Q14. Advanced OOP task: inheritance, encapsulation, overriding, and polymorphism
Requirement: Create Employee with a private salary and getter/setter; create Manager inheriting Employee with team_size; override calculate_bonus(); create objects using DataFrame records.

class Employee:
   def __init__(self, employee_id, name, department, salary):
       self.employee_id = employee_id
       self.name = name
       self.department = department
       self.__salary = salary  # private attribute

   def get_salary(self):
       return self.__salary

   def set_salary(self, salary):
       self.__salary = salary

   def calculate_bonus(self):
       return self.__salary * 0.05  # 5% bonus


class Manager(Employee):
   def __init__(self, employee_id, name, department, salary, team_size):
       super().__init__(employee_id, name, department, salary)
       self.team_size = team_size

   def calculate_bonus(self):
       return self.get_salary() * 0.10  # 10% bonus


# Create objects using two rows from df
emp1 = Employee(
   df.iloc[0]['employee_id'],
   df.iloc[0]['name'],
   df.iloc[0]['department'],
   df.iloc[0]['salary']
)

mgr1 = Manager(
   df.iloc[1]['employee_id'],
   df.iloc[1]['name'],
   df.iloc[1]['department'],
   df.iloc[1]['salary'],
   10  # illustrative team size if the dataset has no team_size column
)

print(emp1.name, emp1.calculate_bonus())
print(mgr1.name, mgr1.calculate_bonus())

Explanation:
• __salary is name-mangled to support encapsulation; access it through get_salary() and set_salary().
• Manager(Employee) means Manager inherits from Employee.
• super().__init__(...) calls the parent class constructor.
• Manager overrides calculate_bonus() to use 10% instead of the Employee 5%.
• Calling the same method name on different object types demonstrates polymorphism.
Quick revision: important concepts
Concept

Remember

NumPy array conversion

df[[columns]].to_numpy(dtype=np.float64)

Transpose and shape

arr.T and arr.shape

Boolean conditions

(condition1) & (condition2); use | for OR

Mean and median

np.mean(array), np.median(array); for a Series use .mean() and .median()

Slicing

arr[rows, columns]; arr[1::2, ::-1]

Broadcasting

arr - np.mean(arr, axis=0)

Pandas loc / iloc

loc uses labels; iloc uses integer positions

GroupBy

df.groupby('group').agg(...)

Pivot table

pd.pivot_table(df, values=..., index=..., columns=..., aggfunc=...)

Concatenation / merge

pd.concat([df1, df2], ignore_index=True); pd.merge(df1, df2, on='key', how='left')

Matplotlib bar chart

plt.barh(labels, values); add xlabel, ylabel, title, show

OOP

class, __init__, self, inheritance, encapsulation, overriding, polymorphism

 

Assessment note: Run the import cell first and ensure the DataFrame is named df. If your actual CSV uses different column spellings (for example, employee.id instead of employee_id), replace the names consistently in the code.













PROBABILITY & STATISTICS  |  INTERMEDIATE ASSESSMENT
Probability & Statistics
Formula Handbook

Intermediate Assessment • Sessions 1–6
How to use this handbook: Use the formula that matches the variable type and the wording of the question. Check assumptions and units before calculating.
Session 1 — Probability Foundations & Distributions
1. Basic probability
Classical probability: P(A) = favourable outcomes / total equally likely outcomes
Complement rule: P(Aᶜ) = 1 − P(A)
Addition rule: P(A ∪ B) = P(A) + P(B) − P(A ∩ B)
Mutually exclusive events: P(A ∪ B) = P(A) + P(B), when P(A ∩ B) = 0
Multiplication rule: P(A ∩ B) = P(A)P(B | A)
Independent events: P(A ∩ B) = P(A)P(B)
Conditional probability: P(A | B) = P(A ∩ B) / P(B), provided P(B) > 0
2. Discrete random variables and PMF
PMF: p(x) = P(X = x)
PMF validity: 0 ≤ p(x) ≤ 1 for every x, and Σₓ p(x) = 1
Expected value / mean: E(X) = μ = Σₓ x p(x)
Second moment: E(X²) = Σₓ x² p(x)
Variance: Var(X) = σ² = E(X²) − [E(X)]²
Standard deviation: σ = √Var(X)
Linear transformation: E(aX + b) = aE(X) + b;  Var(aX + b) = a²Var(X)
3. Continuous random variables and PDF
PDF validity: f(x) ≥ 0 for all x, and ∫₋∞⁺∞ f(x) dx = 1
Interval probability: P(a ≤ X ≤ b) = ∫ₐᵇ f(x) dx
Lower-tail probability: P(X ≤ a) = ∫₋∞ᵃ f(x) dx
Upper-tail probability: P(X > a) = ∫ₐ⁺∞ f(x) dx
Exact point probability: P(X = a) = 0 for a continuous random variable
CDF: F(x) = P(X ≤ x) = ∫₋∞ˣ f(t) dt
PDF from CDF: f(x) = F′(x), where the derivative exists
4. Common distributions
Bernoulli distribution
PMF: P(X = x) = pˣ(1 − p)¹⁻ˣ,  x ∈ {0, 1}
Mean: E(X) = p
Variance: Var(X) = p(1 − p)
Binomial distribution
PMF: P(X = x) = C(n, x) pˣ(1 − p)ⁿ⁻ˣ,  x = 0, 1, …, n
Combination: C(n, x) = n! / [x!(n − x)!]
Mean: E(X) = np
Variance: Var(X) = np(1 − p)
Standard deviation: σ = √[np(1 − p)]
Poisson distribution
PMF: P(X = x) = e⁻λ λˣ / x!,  x = 0, 1, 2, …
Mean and variance: E(X) = λ;  Var(X) = λ
Standard deviation: σ = √λ
Zero events: P(X = 0) = e⁻λ
Continuous uniform distribution
PDF: f(x) = 1 / (b − a), for a ≤ x ≤ b; otherwise 0
Interval probability: P(c ≤ X ≤ d) = (d − c) / (b − a), for a ≤ c ≤ d ≤ b
Mean: E(X) = (a + b) / 2
Variance: Var(X) = (b − a)² / 12
Standard deviation: σ = (b − a) / √12
Session 2 — Normal Distribution, Skewness & Z-score
5. Normal distribution
Notation: X ~ N(μ, σ²), where μ is the mean and σ² is the variance
Standardisation: Z = (X − μ) / σ
Convert Z back to X: X = μ + Zσ
Find mean: μ = X − Zσ
Find standard deviation: σ = (X − μ) / Z, when Z ≠ 0
Standard normal distribution: Z ~ N(0, 1)
Empirical rule
Approximate proportion
Central interval
Within 1 SD
68%
μ − σ to μ + σ
Within 2 SD
95%
μ − 2σ to μ + 2σ
Within 3 SD
99.7%
μ − 3σ to μ + 3σ
 
• Approximate upper-tail areas: above +1σ = 16%; above +2σ = 2.5%; above +3σ = 0.15%.
• By symmetry, the corresponding lower-tail areas below −1σ, −2σ and −3σ are approximately 16%, 2.5% and 0.15%.
Normal density: f(x) = [1 / (σ√(2π))] exp{−(x − μ)² / (2σ²)}
6. Skewness
Shape
Typical relationship
Interpretation
Positive / right-skewed
Mean > Median (often Median > Mode)
Long tail to the right; high values pull the mean upward.
Negative / left-skewed
Mean < Median (often Median < Mode)
Long tail to the left; low values pull the mean downward.
Symmetric
Mean = Median; for a normal curve, Mode also equals them
The two sides are mirror images.
 
Pearson's second coefficient of skewness: Sk = 3(Mean − Median) / Standard deviation
• The mean–median comparison suggests the direction of skewness; it does not, by itself, prove the exact distribution shape.
Session 3 — Central Limit Theorem & Standard Error
7. Sampling distribution of the sample mean
Mean of sample-mean distribution: μₓ̄ = μ
Standard error (population SD known): SE(x̄) = σ / √n
Estimated standard error (population SD unknown): SE(x̄) = s / √n
Rearrange to find population SD: σ = SE × √n
Rearrange to find sample size: n = (σ / SE)²
• As n increases, standard error decreases in proportion to 1/√n.
• If n is multiplied by 4, SE is divided by 2; if n is multiplied by 9, SE is divided by 3.
• CLT: under suitable conditions, the sampling distribution of the sample mean becomes approximately normal as sample size increases. The population itself does not have to be normal for this approximation to apply, provided conditions are met.
Session 4 — Confidence Interval & Margin of Error
8. Confidence intervals for a population mean
General form: Confidence interval = point estimate ± margin of error
Mean, population SD known (Z interval): x̄ ± z* (σ / √n)
Mean, population SD unknown (t interval): x̄ ± t* (s / √n)
Degrees of freedom for one-sample t interval: df = n − 1
9. Margin of error and sample size
Margin of error, Z interval: MOE = z* (σ / √n)
Margin of error, t interval: MOE = t* (s / √n)
Required sample size for a target MOE (known σ): n = (z*σ / MOE)²; round up to the next whole number
Two-sided confidence level
Critical Z value (z*)
90%
1.645
95%
1.960
99%
2.576
 
• For the same confidence level and population SD, MOE is proportional to 1/√n.
• If sample size is multiplied by 4, the margin of error is halved; if sample size is multiplied by 16, it is quartered.
• A 95% confidence level describes the long-run success rate of the interval method, not a 95% probability that a fixed population mean lies in one already-computed interval.
Session 5 — Hypothesis Testing
10. Hypotheses and test direction
Test
Alternative hypothesis
Right-tailed
H₁: μ > μ₀
Left-tailed
H₁: μ < μ₀
Two-tailed
H₁: μ ≠ μ₀
 
Typical null hypothesis: H₀: μ = μ₀ (the equality is placed in the null hypothesis)
11. Test statistics
One-sample Z statistic for a mean: z = (x̄ − μ₀) / (σ / √n)
One-sample t statistic for a mean: t = (x̄ − μ₀) / (s / √n)
One-sample t degrees of freedom: df = n − 1
• Use a Z test for a population mean when population SD σ is known, subject to the test assumptions.
• Use a one-sample t test when population SD is unknown and sample SD s is used; for small samples, check the population-normality assumption and other conditions.
12. P-value and decision rule
Reject the null hypothesis: Reject H₀ when p-value < α
Do not reject the null hypothesis: Fail to reject H₀ when p-value ≥ α
• A p-value is calculated assuming H₀ is true. It is the probability of a result at least as extreme as the observed result, in the direction(s) of H₁.
• A small p-value is evidence against H₀; it does not prove H₀ false, prove a claim is true, or measure the probability that H₀ is true.
Session 6 — Statistical Significance, Interpretation & Business Cases
13. Significance and decision errors
Statistical significance: A result is statistically significant at level α when p-value < α
Type I error probability: P(Type I error) = α
Type II error probability: P(Type II error) = β
Statistical power: Power = 1 − β
Term
Meaning
Type I error
Rejecting H₀ when H₀ is actually true (false positive).
Type II error
Failing to reject H₀ when H₀ is actually false (false negative).
Power
Probability of correctly rejecting a false H₀.
 
14. Interpretation reminders
• Statistical significance does not automatically mean the effect is large or commercially important.
• Practical significance asks whether the size of the effect matters in the real-world context.
• Write conclusions in context: state the decision, refer to the evidence, and avoid saying that a hypothesis has been proved.
Quick formula-selection guide
Question clue
Use
Countable outcomes; probability at each value
PMF
Continuous measurement; probability over an interval
PDF and integration
Exactly x successes in n independent trials
Binomial
Number of events in a fixed interval at average rate λ
Poisson
Equal density over [a, b]
Continuous uniform
Distance of one observation from its mean in SD units
Z-score
Sample mean precision / effect of sample size
Standard error
Estimate a mean with a range
Confidence interval
Test a mean; population SD known
One-sample Z test
Test a mean; population SD unknown
One-sample t test
Compare p-value with α
Hypothesis-test decision
 
Symbols and notation
Symbol
Meaning
X
Random variable
x
A particular observed value
μ
Population mean
x̄
Sample mean
σ
Population standard deviation
σ²
Population variance
s
Sample standard deviation
n
Sample size / number of trials
p
Success probability
q = 1 − p
Failure probability
λ
Poisson average event rate
e
Euler's number, approximately 2.71828
α
Significance level / Type I error probability
β
Type II error probability
z*
Critical standard-normal value
t*
Critical t value
df
Degrees of freedom
MOE
Margin of error
 
Assessment reminder: Show the formula, substitute the given values, calculate carefully, and finish with a one-sentence interpretation in the context of the question.
Formula Handbook  •  Six-session syllabus
