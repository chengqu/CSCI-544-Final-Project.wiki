#Project Ideas#
1.  Create a language model based on word2vec representation. Instead of using words as tokens for building a language model, we could replace it with their word2vec representation. The idea is instead of backing-off to a lower context model, we could use the nearest word (in terms of vector distance) to avoid back-offs. This would enable us to try higher context models (which are usually avoided due to data sparsity issues)

2.Given a trained model for a task,  how do you take advantage of a new source of data without retaining your whole model ?

Here's an example: you've trained a large model for weeks to predict stock market value of a company given tweets from that company. Note I give you Facebook posts from that same company. How do you include that new data without retaining your whole model ?

One solution is to build another classifier, and build an ensemble. But that's stupid, because you can't reuse you model if now you want to change task (eg, sentiment classification) Here's my solution: you train your first model to output an embedding, which is then fed to another model solve your task. (Eg, market prediction) Then you train the second model to also build an embedding, which will be merged in the first embedding before being fed into the task model. Doing so, you can have an infinite amount of models, and you don't need to retrain them when you add a new one.
