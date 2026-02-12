Self-attention compares every word with every other word.
If there are N words, the computation cost is:
N²
That means:
100 words → 10,000 comparisons
1,000 words → 1,000,000 comparisons
50,000 words → 2.5 billion comparisons
It becomes extremely expensive in memory and compute.
This is why models have a context window limit.

CONTEXT WINDOW BASICALLY IS:-
>Max number of tokens a model can process
>Limited because self-attention is expensive
>Larger context = more memory+compute

WHY CONTEXT IS LIMITED?
>Self-attention scales quadratically
>Very long sequences become computationally heavy