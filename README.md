POISON JAR
README for version 14.0
POISON JAR makes AI models argue before you build. You describe an app or website, two
or three models pitch ideas, criticise each other and score the proposals, and the strongest
ideas go into the build. Weak ones go in the poison jar.
Quick start
1. Open POISON_JAR_v14_0.html in a web browser. You need an internet connection to
reach the model providers.
2. Paste your API keys.
3. Under What should they build?, describe your app or website.
4. Optionally, list required features and acceptance criteria.
5. Choose the number of rounds and press Start debate.
API keys and models
You need at least two different provider and model pairs. One OpenRouter key is enough,
because it powers two debaters.
Key Used for Cost
OpenRouter Debaters 1 and 2 Free :free models are available
Google AI Studio Debater 3 (Gemini) Free tier is available
OpenAI Judge or backup (optional) Paid
The optional OpenAI model takes one role for the whole run:
• Independent judge: scores are kept separate and only break ties.
• Backup: fills in as a debater and fallback builder.
• Disabled: not used.
Use Refresh live model lists to fetch current models, or type a model ID into an override
box.
1 / 3
How a debate works
You can run 1 to 5 rounds; 3 is recommended.
1. Pitch: each debater proposes ideas for your brief.
2. Challenge: debaters criticise each other’s ideas and improve their own.
3. Score: peers rate every idea against the same rubric.
4. Drop: the weakest ideas go in the jar. Dropping is put off if any idea doesn’t have
enough votes yet.
5. Build: the surviving ideas are combined into a product, using lessons and strong parts
from the rejected ones.
Scoring
Each criterion is scored from 0 to 10, and the weighted total is calculated in code.
Criterion Weight Question
Requirement fit 35% Does it address your actual request?
Feasibility 25% Can it realistically be built within your constraints?
User value 20% Does it solve a meaningful problem?
Originality 10% Does it bring a useful distinctive element?
Simplicity 10% Does it avoid unnecessary complexity?
Tournament mode
Run POISON JAR tournament asks each selected model to build its own complete app from
a shared brief, which includes the latest debate summary if there is one. Each build is smoke
tested, and you compare the passing ones yourself. The test does not rank quality.
Results
• Switch between the versions from each round and try them in the preview.
• See charts of model performance and criteria scores, plus a scoreboard.
• Copy for Claude copies a prompt for a final review.
2 / 3
• Download this round saves that version’s code.
• Export JSON report saves the run, with API keys redacted.
Testing limits
HTML builds get an automated smoke test at phone width in a locked-down frame. It checks
that the page isn’t empty, doesn’t scroll sideways and has no runtime errors, and it only tries
controls marked as safe to test. Passing does not prove that every feature works.
Privacy and storage
• API keys stay in the open tab’s memory. They are not written to browser storage or
exports.
• Your debate run is saved in the browser’s session storage. Clear saved session removes
it.
• Don’t enter confidential data when using free tiers.
Project files
File Purpose
index.html Landing page
POISON_JAR_v14_0.html The app
