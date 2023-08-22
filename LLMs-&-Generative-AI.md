## LLMs

- BERT
- GPT
- LLaMa
- FLAN-T5
- PaLM
- BLOOM

## Generative AI

- multiple modalities including images, videos, audio, and speech
- take natural languages or human written instructions and perform tasks like human
- the text passing to an LLM is known as a **prompt**
  - e.g. "Where is Ganymede located in the solar system?" -- [LLM] --> "Ganymede is a mood of Jupiter and is located in the solar system within Jupiter's orbit."
- the space / memory that is available to the prompt is called **the context window** (typeically a few 1000 words)

## Use cases

- ask a model to write an essay based on the prompt
- write a summary on conversations providing the dialogue as part of your prompt
- translation between two different languages
- translate natural language to machine code 

## Transformers

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) unlocked the progress in generative AI that we see today

![image](https://github.com/wingkwong/wiki/assets/35857179/2bd2f5b6-7ecc-4814-851d-646de9214f12)

  - scale efficiently
  - parallel process
  - attention to input meaning

### Architecture 

- Encoder: inputs (prompts) with contextual understanding and produces one vector per input token
- Decoder: accepts input tokens and generates new tokens

### Example: sequence-to-sequence task

translate `X` to `Y`
- tokenize the input words using the same tokenizer that used to train the network
- tokens are then added into the input on the encoder side of the network, passed through the embedding layer, then fed into the multi-headed attention layers
- the outputs of the multi-headed attention layers are fed through a feed-forward network to the output of the encoder
- a start of sequence token is added to the input of the decoder
- it triggers the decoder to predict the next token, which it does based on the contextual understanding that it's being provided from the encoder
- the output of the decoder's self-attention layers gets passed through the decoder feed-forward network and through a final softmax output layer. at this point, we have our first token.
- continue this loop passing the output token back to the input to trigger the generation of the next token until the model predicts an end-of-sequence token.
