# Perceptron Train Classic 2 Alpha – CTF Writeup

## Challenge Information

- **Challenge:** Perceptron Train Classic 2 Alpha
- **Category:** Artificial Intelligence
- **Difficulty:** Easy
- **Author:** LT 'syreal' Jones
- **Track:** AI Foundations I
- **Concepts:** Perceptron, supervised learning, learning rate, linear classification

## 1. Executive Summary

This challenge explored how a single-layer perceptron learns to classify data points using the classic perceptron update rule.

The objective was to identify five successful learning rates that allowed the model to reach 100% classification accuracy.

Unlike a simple demonstration, this challenge used a less obvious but still linearly separable dataset. The model updated its weights only when it misclassified a point, without applying weight decay.

By experimenting with the learning rate and running training sessions, I achieved 100% accuracy and unlocked the flag.

## 2. Understanding the Challenge

The challenge provided an interactive perceptron training interface.

The main controls and information included:

- **Learning rate:** Controls the magnitude of weight updates.
- **Run training:** Starts the training process.
- **Training steps:** Shows the number of updates performed.
- **Decision boundary:** Displays the model's classification boundary.
- **Status:** Shows final accuracy and successful learning rates.

The challenge required five successful learning rates, with each successful run reaching 100% accuracy.

## 3. Reconnaissance and Initial Analysis

The challenge description provided several important clues:

1. It used a single-layer perceptron.
2. It followed the classic update rule.
3. Only misclassified points triggered updates.
4. No weight decay was applied.
5. The dataset was linearly separable.

This meant that a straight decision boundary could separate the two classes.

The primary variable to experiment with was the learning rate.

## 4. Technical Background

### What is a Perceptron?

A perceptron is a simple artificial neuron used for binary classification.

It calculates a weighted sum of input features:

\[
z = w_1x_1 + w_2x_2 + b
\]

Where:

- \(x_1,x_2\): Input features
- \(w_1,w_2\): Model weights
- \(b\): Bias
- \(z\): Weighted sum

The model uses an activation function to determine the predicted class.

For a step activation function:

\[
\hat{y} =
\begin{cases}
1 & z \geq 0\\
0 & z < 0
\end{cases}
\]

### Perceptron Learning Rule

When the model misclassifies a training example, it updates its weights.

A common form of the perceptron update rule is:

\[
w_i \leftarrow w_i + \eta(y-\hat{y})x_i
\]

\[
b \leftarrow b + \eta(y-\hat{y})
\]

Where:

- \(\eta\): Learning rate
- \(y\): Actual class
- \(\hat{y}\): Predicted class
- \(x_i\): Input feature

The learning rate determines how large each update will be.

### Understanding the Learning Rate

- A very small learning rate can result in slow learning.
- A larger learning rate produces larger updates.
- An unsuitable learning rate can make training less stable or prevent convergence within the available training process.

The goal was to find rates that allowed the perceptron to classify every data point correctly.

## 5. Solving the Challenge

I experimented with the learning-rate control and used the **Run training** button to evaluate the model.

The interface displayed the training progress and updated decision boundary.

The successful configuration visible in my final screenshot was:

| Parameter | Result |
|---|---:|
| Learning rate | 0.86 |
| Training steps | 16 |
| Final accuracy | 100% |
| Weight 1 | 1.86 |
| Weight 2 | 2.44 |
| Bias | -1.72 |

The final decision boundary successfully separated the two classes.

The challenge required five successful learning rates. After satisfying the requirement, the interface revealed the flag.

*Note: The screenshot documents the final successful configuration. It does not contain the complete list of all five learning rates.*

## 6. Understanding the Decision Boundary

The perceptron uses the equation:

\[
w_1x_1+w_2x_2+b=0
\]

Using the final displayed parameters:

\[
1.86x_1+2.44x_2-1.72=0
\]

This equation represents the decision boundary separating the two predicted classes.

The points on one side of the line belong to one class, while points on the other side belong to the other class.

The final 100% accuracy indicated that all evaluated data points were classified correctly.

## 7. Final Flag

**Flag:**

```text
academy{perceptron_classic_2_alpha_5rates_11934bdb}
```

## 8. Key Learnings

1. A perceptron is a linear binary classifier.
2. The learning rate controls the magnitude of model updates.
3. The classic perceptron rule updates weights when a point is misclassified.
4. A linearly separable dataset can be classified using a linear decision boundary.
5. Training accuracy indicates how many evaluated data points were classified correctly.
6. Experimentation with hyperparameters is an important part of machine learning.

## 9. Conclusion

This challenge provided practical experience with the classic perceptron learning algorithm.

By experimenting with learning rates and observing the decision boundary, I understood how a simple machine-learning model adjusts its weights to classify data.

The challenge reinforced the relationship between learning rate, weight updates, convergence, and classification accuracy.

## 10. References

- [Perceptron – Wikipedia](https://en.wikipedia.org/wiki/Perceptron)
- [Scikit-learn – Perceptron](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Perceptron.html)