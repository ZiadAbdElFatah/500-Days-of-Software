#### Baselhamdy - 500 Days of Software

#### Week 3

`Day18 oct 4, 2026`

- Learned the confusion matrix
- Learned sensitivity and specificity
- Learned ROC and AUC
- Learned cross validation
- Ran code for the classification metrics (sections 5-8 of `sklearn_classification_reference.ipynb`) and changed the threshold to see how the results change

`Day19 oct 5, 2026`

1.Videos :

-Inria scikit-learn MOOC: "Validation of a model"
-Inria scikit-learn MOOC: "Visualizing scikit learn pipelines in Jupyter"

2.Credit Risk Project :

-Found special codes (96 and 98) in 269 rows of the late-payment columns. These rows default 54.6% of the time, so I kept a flag and replaced the codes with NaN
-Only 6.7% of the rows default, so accuracy is a bad metric. I did a stratified split to keep this rate in train and test

`Day20 oct 6, 2026`

Credit Risk Project:
- Add pipeline (median imputer, scaler, logistic regression)
- Add baseline (most frequent class)
- Add 5-fold stratified CV with ROC AUC, recall, precision
- Add HistGradientBoosting and compare on the same folds
- Choose threshold 0.136 on out-of-fold probabilities (recall target 0.60)
- Run final test once on X_test (ROC AUC 0.8676, recall 0.611, precision 0.326)
- Add README

`Day21 oct 7, 2026`

GSoC Research :
- Read the NumFOCUS GSoC 2026 list. PyMC, Matplotlib, sbi, SciML and PyTorch-Ignite are all on it
- Read the ideas pages of PyMC, sbi and PyTorch-Ignite
- sbi and PyMC fit best. Both need a small PR to apply
- PyTorch skills must come earlier for sbi

`Day22 oct 8, 2026`
BREAK

`Day23 oct 9, 2026`
BREAK

#### Week 4

`Day 24 Oct 10, 2026`
BREAK

`Day 25 Oct 11, 2026`

Videos :
- Neural networks started from the idea of copying the brain, but they are only loosely related to it
- Inputs go through hidden units, and each unit computes one new feature
- Early layers find simple things like edges, and later layers find bigger things like faces
- A layer is a group of neurons, and it outputs a vector a
- Each neuron computes a = sigmoid(w·x + b)
- a[l] is the output of layer l, and it is the input of layer l+1
- Forward propagation moves data from x to the output, one layer at a time
- In the lab, I built single neurons and layers in code

`Day26 oct 12, 2026`

1.Videos :

-Andrew Ng ML Specialization: "Inference in Code"
-Andrew Ng ML Specialization: "Data in TensorFlow"
-Andrew Ng ML Specialization: "Building a Neural Network"

2.What I Learned :

-I can build a layer with `Dense(units=3, activation='sigmoid')`, call it on `x` to get `a1`, and pass `a1` to the next layer. TensorFlow uses matrices, so one example is `[[200.0, 17.0]]`, and `.numpy()` converts a tensor to a NumPy array
-`Sequential([layer_1, layer_2])` joins the layers. Then `compile` sets the loss, `fit` trains, and `predict` does inference

`Day27 oct 13, 2026`

Videos:
- Forward prop in a single layer
- General implementation of forward propagation

`Day28 oct 14, 2026`

1.Machine Learning 

-Completed the Coffee Roasting neural network lab using NumPy implementing forward propagation and backpropagation from scratch.

-Reimplemented the Coffee Roasting model using TensorFlow to build and train a neural network.

-Completed the Neural Networks for Binary Classification practice lab.

-Practiced neural network training, binary classification, model predictions, and understanding how neural networks learn from data.

2.Gsoc

-Reviewed 5 GSoC organizations: sbi, PyMC, PyTorch-Ignite, Matplotlib, and SciML.

-Eliminated Matplotlib and SciML due to project mismatch and language requirements.

-Completed Coffee Roasting labs using NumPy and TensorFlow, plus the Neural Networks for Binary Classification practice lab in Andrew Ng’s ML Specialization.

-Chose sbi as my main GSoC 2027 target and will start looking for a good first issue.

`Day29 oct 15, 2026`

MIT Intro to algorithms:

Lecture 1 "Algorithms and Computation"

`Day30 oct 16, 2026`

MIT Intro to algorithms:

Lecture 2 "Data Structures and Dynamic Arrays"

#### Week 5

`Day31 oct 17, 2026`

Break

`Days 32 to 58 `

Midterm Break

#### Week 9

`Day59 Nov 14, 2026`

Gsoc:
-forked sbi repo, created a virtual env

-downloaded sbi in editable mode

-read the contribution guide

`Day60 Nov 15, 2026`

Break

`Day61 Nov 16, 2026`

ML:

-Learned about neural network trainig and how to implement in tensor flow

-New activation functions for neural network(ReLU,Linear Activation Function)

-Softmax regression that is a generilization of logistic regression, how to use it to implemet Multiclass classification

`Day62 Nov 17, 2026`

ML:

-learned about best practices for implementing neural networks

-did Softmax, multilabel classification label

-did week 2 programming assignment from Adv learning algorithms course

Gsoc:

-looked at new orgs (kubeflow, ML4SCI, openvino)

-Watched 3Blue1Brown "Bayes theorem, the geometry of changing beliefs" to understand idea behind sbi

`Day63 Nov 18, 2026`

gsoc:

-started working on issue#200 pytorch ignite

`Day64 Nov 19, 2026`

ML:
-learned about lasso and ridge regularization, their penalties, implementation

`Day65 Nov 20, 2026`

Break

#### Week 10

`Day66 Nov 21, 2026`

ML:

-Finished week 3 from adv learning algorithm

-learned about model evaluation, selection, cross validation

-bias, variance, learning curves

-error analysis, adding data, full ml model dev cycle

-did week 3 programming assignment

`Day67 Nov 22, 2026`

Midterm COntrol 1 ˙◠˙ 

`Day68 Nov 23, 2026`

Break

`Day69 Nov 24, 2026`

CS:

-Finished Bash scripting basics

`Day70 Nov 25, 2026`

ML:

-Started learning decision tress

gsoc:

-looked at new orgs like mesa, ML4SCI

`Day71 Nov 26, 2026`

gsoc:

-read the cont. guide of mesa and joined discord

-went through the tutorials and built my first agent

-looked at open issues and labeled some good first issues

`Day72 Nov 27, 2026`

Break

#### Week 11

`Day73 Nov 28, 2026`

CS:

-Missing Semster Lecture 1

`Day74 Nov 29, 2026`

CS:

-Missing Semster Lecture 2

`Day75 Nov 30, 2026`

ML:

-Finished week 4 and the whole adv learning algorithm course

-learned about decision tress, random forest, XGBoost

-did this project where i applied decision trees,randomforest with XGBoost [https://github.com/BaselHamdy1/Heart-stopping]

`Day76 Dec 1, 2026`

Break

`Day77 Dec 2, 2026`

Break

`Day78 Dec 3, 2026`

ML:

-Studied pipelines and their implementation in scikitlearn

`Day79 Dec 4, 2026`

Gsoc:

-completed the mesa tutorials and found an issue and opened a pr [https://github.com/mesa/mesa/issues/4339]

#### Week 12

`Day80 Dec 5, 2026`

GSoc:

-worked on issue #4339 for mesa and opened a pr 

`Day81 Dec 6, 2026`

GSoc:

-made some modifications and got merged (my first merge)

ML:

-started course 3 of ml specialization and finished week 1 "unsupervised learning"

`Day82 Dec 7, 2026`

CS:

-Watched missing semster [lec3](https://www.youtube.com/watch?v=QnM1nVzrkx8&list=PLyzOVJj3bHQunmnnTXrNbZnBaCA-ieK4L&index=3)

`Day83 Dec 8, 2026`

Gsoc:

-looked for a small feature to add to mesa and picked the csv export one

`Day84 Dec 9, 2026`

Break

`Day85 Dec 10, 2026`

Break

`Day86 Dec 11, 2026`

Gsoc:

-opened an issue about csv output from the data recorders [https://github.com/mesa/mesa/issues/4530]

#### Week 13

`Day87 Dec 12, 2026`

Break

`Day88 Dec 13, 2026`

ML:

-did the kmeans videos and the sklearn page for week 8

`Day89 Dec 14, 2026`

Break

`Day90 Dec 15, 2026`

Gsoc:

-found a bug in the boltzmann streamlit example where cells with 2 or 3 agents come out white, and asked to take it [https://github.com/mesa/mesa/issues/4675]

`Day91 Dec 16, 2026`

Gsoc:

-changed the color scale in st_app.py so cells from 0 to 4 agents all show, and opened a pr [https://github.com/mesa/mesa/pull/4739]

`Day92 Dec 17, 2026`

Gsoc:

-added the before and after screenshots when the maintainer asked for them
-got merged (my second merge)
