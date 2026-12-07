# AI Use-Case Brief and NumPy Assignment

## Part A – AI Use-Case Brief

### Project Title: AI-Based Youth Employment Prediction System in Kakuma

### 1. The Problem
- Many educated youths in Kakuma Refugee Camp and surrounding communities remain unemployed.
- This affects young people who lack practical skills, work experience, and job opportunities.
- Unemployment contributes to poverty and limits economic opportunities.

### 2. The Prediction
- AI will predict which young people may need additional skills training to improve their chances of getting employment.
- It will recommend suitable skills and training opportunities based on their education, interests, and existing skills.

### 3. The Data

The system will require the following data:
- Education levels.
- Practical skills and qualifications.
- Previous work experience.
- Training history.
- Employment status.

**Sources of Data:**
- Youth registration forms.
- Training institutions.
- NGOs and employment organizations.
- Voluntary surveys from young people.

### 4. The AI Paradigm

**Supervised Learning – Classification**

- The model will learn from historical youth training and employment data.
- It will classify employment outcomes into categories such as employed and unemployed.
- This approach can help identify young people who may benefit from additional training.

### 5. The Risks
- The AI may produce unfair predictions if the training data does not represent all young people equally.
- Refugees with limited access to education or technology might receive fewer opportunities.
- Personal information must be protected, and the system must avoid discrimination.

---

## Part B – NumPy Notebook

**File name:** `week1_numpy.ipynb`

### 1. Import NumPy and Create the Dataset

```python
import numpy as np

hours = np.array([1, 3, 2, 5, 7, 4, 8, 6, 9, 2])

scores = np.array([40, 55, 48, 66, 80, 60, 88, 72, 93, 45])
```

### 2. Calculate Mean, Median, Standard Deviation, Minimum and Maximum

```python
print("Mean:", np.mean(scores))
print("Median:", np.median(scores))
print("Standard Deviation:", np.std(scores))
print("Minimum:", np.min(scores))
print("Maximum:", np.max(scores))
```

### 3. Print Scores of Students Who Passed

```python
passed_scores = scores[scores >= 50]

print("Students who passed:", passed_scores)
```

### 4. Count the Number of Students Who Passed

```python
passed_count = np.sum(scores >= 50)

print("Number of students who passed:", passed_count)
```

### 5. Add 5 Bonus Marks to Every Score

```python
new_scores = scores + 5

print("New scores after bonus marks:", new_scores)
```

### 6. Calculate Correlation Between Study Hours and Scores

```python
correlation = np.corrcoef(hours, scores)[0, 1]

print("Correlation:", correlation)
```

**Explanation:**

There is a strong positive correlation between study hours and scores. This means that students who study for more hours generally achieve higher marks.

---

## Expected Output

```text
Mean: 64.7
Median: 63.0
Standard Deviation: 17.8
Minimum: 40
Maximum: 93

Students who passed: [55 66 80 60 88 72 93]

Number of students who passed: 7

New scores after bonus marks:
[45 60 53 71 85 65 93 77 98 50]

Correlation: approximately 0.97
```

---

## Technologies Used
- Python
- NumPy
- Jupyter Notebook
- Artificial Intelligence
- Supervised Machine Learning

## Conclusion

This assignment demonstrates how Artificial Intelligence can help address unemployment challenges in Kakuma through data-driven predictions and recommendations. It also demonstrates how NumPy can be used to perform statistical calculations, filter data, count values, and calculate correlations.

## Author
**Aguer Alnu**

## Project Files
- `README.md` – AI Use-Case Brief and assignment documentation.
- `week1_numpy.ipynb` – NumPy practical exercises and solutions.