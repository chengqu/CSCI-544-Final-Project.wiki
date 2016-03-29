#Transfer Learning for NLP#
#Abstract#
Transfer learning is a research problem in machine learning that tackles applying gained data to a related task. For example, the knowledge gained to drive a car could also be applied to riding a motorcycle. In NLP field, there are also similar tasks that could use transfer learning. Suppose we have a model that predicts the stock market by learning a company's tweets. We can apply the model we have to learn the company's facebook posts instead of building another one specifically for facebook posts.

#Introduction#
We propose to solve transfer learning by starting handcrafting our own data-sets. These data-sets should be intuitively related, such as the reviews from tripadvisor and the reviews from yelp. Then we'll use one data-set to build the first model, and then use the model to output an embedding which will be later fed into a task model for testing. We'll build the second model with another data-set to also output an embedding. The second embedding will be merged with the first and fed into the task model. Now we test the task model to see if the second embedding provided positive or negative contribution.  
