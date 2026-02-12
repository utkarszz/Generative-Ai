Why LLMs are different from normal neural networks
Before 2017, most NLP models used:
• RNNs
• LSTMs
But in 2017, a paper changed everything:
“Attention Is All You Need”
It introduced:
Transformer architecture.
LLMs like GPT are based on Transformers.
Core idea behind Transformers:
Instead of reading text one word at a time sequentially, they use something called:
Self-Attention
Self-attention allows the model to:
Look at ALL words in a sentence at the same time
Understand relationships between words
Capture long-range dependencies
Example:
“The animal didn’t cross the road because it was too tired.”
What does “it” refer to?
Self-attention helps the model understand that.
Why is this powerful?
RNNs struggle with long sequences.
Transformers handle them much better.
That’s why:
• GPT
• Claude
• Gemini
• LLaMA
All use Transformers.

If GPT predicts one word at a time, how does it understand the full sentence?
Here’s the real answer:
It uses Self-Attention inside a Transformer architecture.
Now I’ll explain this clearly.
Imagine the sentence:
“The animal didn’t cross the road because it was too tired.”
When predicting the word “tired”, GPT does NOT just look at the previous word.
It looks at all previous words at once.
This happens because of self-attention.
Self-attention does this:
For each word, the model calculates:
How important is every other word in the sentence?
It assigns attention scores.
Example (simplified):
Word: “it”
The model checks:
animal
didn’t
cross
road
because
It gives high attention to “animal”
Low attention to “road”
That’s how it understands that “it” refers to “animal”.
So the key insight:
GPT predicts next word one-by-one
BUT
Each prediction is based on the entire previous context.
It doesn’t forget earlier words.
That’s the power of Transformers.
Let’s simplify further.
Traditional RNN: Reads word by word sequentially. Memory fades over long sentences.
Transformer: Looks at all words in parallel. Builds relationships between them using attention.
That’s why GPT handles long context much better.
Now I’ll push you a little deeper.
Inside self-attention, there are 3 important components:
Query (Q)
Key (K)
Value (V)
Every word becomes Q, K, and V vectors.
Attention score is calculated by:
Query × Key
Then applied to Values.
Don’t worry about the math yet.
But understand this:
Self-attention = comparing every word with every other word.
That’s why it understands context

COMPLEXITY:O(n*n=n square)