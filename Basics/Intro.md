# Basics
 
 ## Tokenization
 Tokenization is breaking text into pieces that a machine can understand.Its converted into tokens using Byte pair encoding.

 ## Embeddings

Embeddings are essentially associting words to token. These meanings are associated to tokens on vector.It is make sure the words that are similar or closer to or associated to the word are its neighbours. This is an matrix often referred to as embedding matrix.

## Positional Encodings
Positional encodings is another matrix that captures the sequence of words. Combining boththe embedding matrix and positional matrix the vecotor gives us the token and its semantic meaning and order.

### ROPE (Rotary Positional Encoding)
Most modern models use this encoding, this works by rotating each vectors based on its position.
#### Normalization.
By doing so many calculations on these matrices, the numerical stability of these vectors are lost. Hence the model then normalises the matrix.
