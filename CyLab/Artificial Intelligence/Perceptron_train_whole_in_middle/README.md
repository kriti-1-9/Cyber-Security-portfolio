# Perceptron Train Hole in Middle

## Challenge Information

| Field | Details |
|---|---|
| Challenge | Perceptron Train Hole in Middle |
| Category | Artificial Intelligence |
| Difficulty | Easy |
| Author | LT 'syreal' Jones |
| Track | AI Foundations I |
| Objective | Reach 88.9% accuracy |

## 1. Executive Summary

This challenge demonstrates a fundamental limitation of a single-layer perceptron: it cannot correctly classify a dataset that is not linearly separable.

The dataset consists of positive points arranged in a ring surrounding a single negative point at the center. The objective was to train the perceptron using its standard update rule and reach the required accuracy of 88.9%.

The challenge was successfully completed, and the flag was revealed after reaching the target accuracy.

## 2. Understanding the Challenge

The challenge presents a single-layer perceptron trained on a ring-with-center dataset.

The dataset contains:
- Positive samples (+1) surrounding the center.
- One negative sample (-1) located at the center.

The perceptron uses the standard update rule:
- Updates occur only when a sample is misclassified.
- No weight decay is applied.
- Training stops after 16 updates.

### What is a Perceptron?

A perceptron is a basic binary classification model that calculates a weighted sum of its input features.

Its mathematical representation is:

\[
z=w_1x_1+w_2x_2+b
\]

The prediction is determined using a threshold:

\[
\hat y =
\begin{cases}
+1 & z\geq 0\\
-1 & z<0
\end{cases}
\]

Where:
- \(w_1,w_2\): Model weights.
- \(x_1,x_2\): Input features.
- \(b\): Bias.
- \(z\): Weighted sum.

### Linear Separability

A single-layer perceptron creates a linear decision boundary.

However, in this challenge, positive points surround a negative point. A single straight line cannot isolate the negative center point while correctly classifying all surrounding positive points.

This makes the dataset non-linearly separable.

## 3. Approach and Experimentation

The challenge provided an interactive training interface with:

- A learning-rate slider.
- A Run Training button.
- A graphical representation of the dataset.
- A visualization of the decision boundary.
- Training progress and model parameters.
- A status panel displaying classification accuracy.

The successful training configuration displayed a learning rate of **7.02**.

The interface showed the following model parameters during training:

| Parameter | Displayed value |
|---|---:|
| Learning rate | 7.02 |
| Weight 1 | -6.02 |
| Weight 2 | 6.02 |
| Bias | 28.08 |
| Training progress | Step 10/16 |

The training process applied perceptron updates when samples were misclassified.

## 4. Results

The model reached the required accuracy.

| Metric | Result |
|---|---:|
| Final accuracy | 88.9% |
| Target accuracy | 88.9% |
| Training updates | 16 |
| Status | Successful |

The challenge accepted the result and displayed the flag.

## 5. Key Machine Learning Concepts

**1. Linear Classification**

A linear classifier separates data using a straight-line decision boundary in two dimensions.

**2. Non-Linear Separability**

Some datasets cannot be perfectly classified using a single linear decision boundary. The ring-with-center pattern is a classic example.

**3. Learning Rate**

The learning rate controls the magnitude of weight updates during training. A larger learning rate can produce larger changes in model parameters.

**4. Perceptron Learning Rule**

The perceptron updates its weights when it misclassifies a training sample. It does not necessarily converge on non-linearly separable datasets.

**5. Model Limitations**

A single-layer perceptron cannot represent every possible classification boundary. More expressive models, such as multilayer neural networks, can learn non-linear decision boundaries.

## 6. Flag

```text
academy{h0l3_1n_m1dd13_unl34rn4bl3_l1n34rly_4de85a98}
```

## 7. Key Takeaways

- Understood the basic architecture of a single-layer perceptron.
- Explored how learning rate affects model updates.
- Learned the difference between linearly separable and non-linearly separable datasets.
- Observed why a perceptron may fail to converge on certain data distributions.
- Connected theoretical machine learning limitations with an interactive experiment.

## 8. Conclusion

This challenge provided a practical demonstration of the limitations of linear classification.

The important lesson is that training a model is not simply about adjusting its parameters. The model architecture itself determines which patterns it can represent.

A single-layer perceptron is useful for linearly separable problems, but more complex patterns require more expressive models.

**Challenge Status: Successfully Completed.**