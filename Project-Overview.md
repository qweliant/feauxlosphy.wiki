
### Overview
Feauxlososphy is an attempt to create a philosophical dialogue between two or more NLP personas

### Why
I consider this more of a technical art piece, hoping to capture both the arbitrary nature of modeling niche datasets with the coalescence of meaning, intrigue and contemplation of a world, that may(or may not) occur, where machines create meaning.  I find perception to be fairly virtual and incorporates many features to solve emergent tasks. The observation of, or reflection on meaning is what I'm interested in.

### Background
It's [fairly trivial](https://chatbotslife.com/deploying-transformer-models-1350876016f) to create philosophical or should I say feauxlisophical text generated from say a GPT-2 model using [huggingface](https://huggingface.co/gpt2) and some python API framework. [GPT3](https://openai.com/blog/gpt-3-apps/) is proving to be a giant for just this task. 

Just 3 years ago this project would be impractical to use for anyone who does not have a faucet with GCP or AWS credits spewing out to fine-tune models from huggingface. Even without SOA design, NLP models do well with QA, generation, semantic labeling, etc etc etc. Very domain-specific tasks that are powerful tools. But what about generating a conversation? What about answering across context domains without fine-tuning a dataset? GPT3 says if you through compute at this issue it is very doable.

### Objectives
Generate questions from a selection of personas. This may mean fine-tuning to incorporate new philosophical text, or allowing users to upload their own. This 

Send the questions to the `/answers` endpoint from GPT-3.

Loop this process while limiting conversations so that the OpenAI API request limit is not hit.

Present this to users in a nice way.





 




