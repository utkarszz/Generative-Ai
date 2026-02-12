A NEURAL NETWORK IS A MATHEMATICAL FUNCTION THAT:-

Input->Weighted sum->Activation->OutPut

IMAGINE A SINGLE NEURON:-
>it receives inputs:
x1,x2,x3

>each input has a weight:
w1,w2,w3

The neuron computes:
z=(x1w1+x2w2+x3w3) + bias

THIS IS THE CORE OF DEEP LEARNING

if we stack many neurons -> we get layers
if we stack many layers -> we get deep networks
if we train on massive data -> we get LLMs

So LLms are just very large neural networks 

How does a neural network improve its weights?
It uses:
Loss function
Backpropagation
Gradient Descent
Let’s understand step-by-step.
Step 1: Forward Pass
Input → Network → Output
Example:
You give an image of a cat.
Model predicts: 0.3 probability cat
Correct answer: 1 (cat)
Prediction is wrong.
Step 2: Calculate Loss (Error)
We measure how wrong the model is.
Loss = difference between prediction and actual answer.
If prediction = 0.3
Actual = 1
Loss is high.
Loss function is just a mathematical formula that measures error.
Example:
Mean Squared Error
Cross Entropy
This gives a number.
Bigger number = worse prediction.
Step 3: Backpropagation (The Real Magic)
Now we ask:
“How should we adjust weights to reduce error?”
This is where calculus comes in.
We compute:
How much did each weight contribute to the error?
We calculate something called:
Gradient
Gradient tells us:
Which direction to move the weight
How much to change it
If gradient is positive → decrease weight
If gradient is negative → increase weight
This is done using derivatives.
Step 4: Gradient Descent
We update weights like this:
new_weight = old_weight − learning_rate × gradient
Learning rate controls: How big the step is.
Too big → unstable
Too small → slow learning
Repeat this process thousands/millions of times.
Over time: Loss decreases
Predictions improve
Model “learns”
Now understand something powerful:
An LLM is just this process at massive scale.
Instead of: Cat vs Dog
It predicts:
Next word in a sentence.
Example:
Input: “The sky is”
Correct next word: “blue”
Model predicts: “green”
Loss calculated.
Weights adjusted.
Billions of times.
That’s how GPT is trained.
No magic. Just math + data + compute.

What happens if learning rate is extremely high?
Remember the update rule:
new_weight = old_weight − learning_rate × gradient
If learning rate is very high:
The weight updates become HUGE.
Instead of gradually moving toward minimum loss, the model will:
• Overshoot the optimal point
• Bounce around wildly
• Possibly diverge completely
• Loss may increase instead of decrease
It becomes unstable.
Think of it like this:
You’re trying to reach the bottom of a valley.
Small steps → slowly reach bottom
Huge jumps → jump over the valley repeatedly
You never settle.
So:
High learning rate ≠ faster good learning
High learning rate = unstable training
Important concept:
There are 3 possible outcomes during training:
Good convergence
Loss steadily decreases.
Slow convergence
Learning rate too small.
Divergence
Learning rate too high.