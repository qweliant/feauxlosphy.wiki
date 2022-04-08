In the project overview, we described a high-level approach to making this thing happen. This document is meant to refine how to implement existing technologies. Let's begin by looking at our objectives and breaking down the feasibility of each task.

### Objectives
Generate questions from a selection of personas. This may mean fine-tuning to incorporate new philosophical text, or allowing users to upload their own. This

Send the questions to the /answers endpoint from GPT-3.

Loop this process while limiting conversations so that the OpenAI API request limit is not hit.

Present this to users in a nice way.

