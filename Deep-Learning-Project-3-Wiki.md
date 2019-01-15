<h1>Deep Learning Project 3</h1>
<hr>
<br>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Introduction</h3>
<p>This lab deals with working and understanding the differences of Convolutional Neural Networks (CNN), LSTM, and RNN networks with the example of Text Classification. This lab was conducted by utilizing the DL Lecture 4 and DL Lecture 5 source code to train a neural network to classify Restaurant reviews of only five star ratings, which are based on the number of "stars" that user gave them. I therefore reused the code from DL Lecture 4 and DL Lecture 5, and added my input in order to learn and implement the three different neural networks (see References). As a result, I used a text classification for the five star reviews. This was executed in Tensorflow</p>
<br>
<h3>Objective</h3>
<ul>
<li>Learn Tensorflow and the advanced features of it</li>
<li>Implement CNN with text classification and learn the theory and trends</li>
<li>Implement RNN with text classification and learn the theory and trends</li>
<li>Implement LSTM with text classification and learn the theory and trends</li>
<li>Analyze and evaluate the differences in performance between each neural network.</li>
</ul>
<br>
<h3>Approaches/Methods</h3>
<ul>
<li>Load the data for the five-star rating information, which is found in the data folder for CNN. As for RNN and LSTM it is just a general yext file (dataset.txt).</li>
<li>Set up the datahelper for CNN. As for LSTM/RNN the code is the same but with one line code difference based on the procedure. </li>
<li>Set training parameters such as epochs, checkpoints, etc.</li>
<li>Use Adam optimizer to construct the model for CNN</li>
<li>USE RMS Prop Optimizer for LSTM/RNN</li>
<li>Use placeholder, variables, and session from Tensorflow</li>
<li>Run each program: CNN, LSTM, and RNN.</li>
<li>Obtain summaries for loss and accuracy for comparison.</li>
</ul> 
<br>
<h3>Workflow</h3>
<p><b>Loading Data</b></p>
<p><b>Run Code</b></p>
<p><b>Compare results based on Accuracy and Loss</b></p>
<code>
#CNN used
#From DL Lecture 4 source code
# Data loading params
tf.flags.DEFINE_float("dev_sample_percentage", .1, "Percentage of the training data to use for validation")
tf.flags.DEFINE_string("five_data_file", "./data/rt-polaritydata/fiveRating.txt", "Data source for the five data.")
</code>
<br>
<p><b>Adam Optimizer</b></p>
<code>
#CNN used
#From DL Lecture 4 source code
 # Define Training procedure
 # Utilize the Adam optimizer to help train the model
        global_step = tf.Variable(0, name="global_step", trainable=False)
        optimizer = tf.train.AdamOptimizer(1e-3)
        grads_and_vars = optimizer.compute_gradients(cnn.loss)
        train_op = optimizer.apply_gradients(grads_and_vars, global_step=global_step)
</code>
<br>
<p><b>Embedding Layer CNN</b></p>
<code>
#From DL Lecture 4 source code
 # Embedding layer
        with tf.device('/cpu:0'), tf.name_scope("embedding"):
            self.W = tf.Variable(
                tf.random_uniform([vocab_size, embedding_size], -1.0, 1.0),
                name="W")
            self.embedded_chars = tf.nn.embedding_lookup(self.W, self.input_x)
            self.embedded_chars_expanded = tf.expand_dims(self.embedded_chars, -1)
</code>
<p><b>Bias and Weights</b></p>
<code>
# RNN output node weights and biases
weights = {
    'out': tf.Variable(tf.random_normal([n_hidden, vocab_size]))
}
biases = {
    'out': tf.Variable(tf.random_normal([vocab_size]))
}
</code>
<p><b>RNN and LSTM Code Difference</b></p>
<code>
#Code referenced from Deep Learning Lecture 5 Source Code
#LSTM
rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])
#RNN
rnn_cell = rnn.BasicLSTMCell(n_hidden)
</code>
<p><b>RNN and LSTM Code Optimizer</b></p>
<code>
#Code referenced from Deep Learning Lecture 5 Source Code
# Loss and optimizer
cost = tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(logits=pred, labels=y))
optimizer = tf.train.RMSPropOptimizer(learning_rate=learning_rate).minimize(cost)
</code>
<br>

<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/CNNAccuracy.PNG"/>
<p><b>CNN Accuracy</b> This plot shows the accuracy when using text classification for CNN.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/CNNLoss.PNG"/>
<p><b>CNN Loss</b> This plot shows the loss when using text classification for CNN.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/CNNResults.PNG"/>
<p><b>CNN Results</b> This plot shows the results when using text classification for CNN. The results were roughly 0.84</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/LSTMAccuracy.PNG"/>
<p><b>LSTM Accuracy</b> This plot shows the accuracy when using text classification for LSTM.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/LSTMLoss.PNG"/>
<p><b>LSTM Loss</b> This plot shows the loss when using text classification for LSTM.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/LSTMResults.PNG"/>
<p><b>LSTM Results</b> This plot shows the results when using text classification for LSTM. The results were roughly 0.05 accuracy, which is unreasonably low.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/RNNAccuracy.PNG"/>
<p><b>RNN Accuracy</b> This plot shows the accuracy when using text classification for RNN.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/RNNLoss.PNG"/>
<p><b>RNN Loss</b> This plot shows the loss when using text classification for RNN.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab6/Documentation/RNNResults.PNG"/>
<p><b>RNN Results</b> This plot shows the results when using text classification for RNN. The results were roughly 0.047 accuracy, which is unreasonably low.</p>

<br>
<h3>Dataset</h3>
<p>This dataset called <b>Restaurant reviews</b> was obtained from the location: <a href="https://www.kaggle.com/c/restaurant-reviews/data">https://www.kaggle.com/c/restaurant-reviews/data</a>. This was from Kaggle and organized by Yandex School of Data Analysis at Imperial College London. The format is the number followed by the review. I created a project that is seen in my source code called: <a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab5/Source/Projectparser">Projectparser</a>  in order to take the original dataset and sort it out into different datasets. For this project, I just utilized one set of the text since it was text classification, so I took the five star reviews.
<ul>
<li>fiveRating.txt</li>
</ul>

</p>
</br>
<br>
<h3>Parameters for CNN</h3>
<ul>
<li><b>Learning Rate: </b>This shows the depth of each step in the gradient descent optimizer. Larger rates mean it will be quicker but could be inaccurate. Smaller rates mean it will be slower, but will definitely find the minimum curve.</li>
<li><b>L2 regularization lambda: </b>Used to reduce overfitting and variance</li>
<li><b>Dropout keep probability: </b>This is a parameter to analyze the dropout rate of nodes.</li>
<li><b>Label Parameters: </b>This is a constant value of 10 because the number of digits are 10, which are the possible labels.</li>
<li><b>Loss: </b>This is how well the function performs at predicting outputs. It changes with the optimizer and is adjusted with optimization.</li>
<li><b>Adam Optimizer/RMP Prop Optimizer: </b>This to find the lowest point or minima to create the best optimizer but lowering the loss to a minimum. Adam Optimizer uses stochastic gradient procedure in which the learning rate does not change. Adam optimizer was used for CNN. RMS Prop Optimizer is used for RNN/LSTM.</li>
<li><b>Training Iteration: </b>This was used for LSTM/RNN that is the number of training iterations. It effects how much the process is trained and split into sections</li>
<li><b>Display Step: </b>This was used for LSTM/RNN that is the increment for each part of the process. Increasing this will lead to better accuracy depending on other hyperparameter settings.</li>
<li><b>Hidden Units: </b>This was used for LSTM/RNN that is the number of hidden laters. The hidden unit is what LSTM/RNN uses to temporarily memorize and store the changes.</li>
</ul>
</br>
<h3>Evaluation & Discussion</h3>
<ul>
<p>This project deals with understanding the performance of the various neural networks of CNN, LSTM, and RNN. Based on the results, it looked like CNN gave the most ideal results with 0.846. On the other hand, LSTM gave 0.05 for accuracy and a loss of 7.64. The RNN network gave an accuracy of 0.047 and a loss of 7.23. The results for CNN made sense because it provided 0.84, which is reasonable. However, the accuracy for RNN and LSTM were unreasonably low. As a result, it was assumed that there could be a flaw in the procedure. One idea that I would assume is that a larger dataset would give better results. Neural networks train better with more data. As a result, that would be more useful. I would agree, however, that it made sense that it made sense that CNN would perform better than RNN/LSTM. The reason for this is due to the fact that CNN tends to be a better suit for text classification because of the convolution layer of sorting out the importance of words as well as maxpooling later of identifying trends in words. However, the extremely large difference in performance is greatly questionable, as mentioned before. It also made sense that LSTM would perform better than RNN, which it did. The reason for this is due to the fact that LSTM is better at retaining and memorizing information than normal RNN from the hidden state to the cell state. As a result, this hints to the slightly better success of LSTM over RNN. </p>
</p>
<br>
<h3>Conclusion</h3>
<p>
The main results, although some were unreasonable, did make sense. It made sense from a theoretical perspective that CNN would perform better than RNN and LSTM. It also made sense that LSTM would be slightly better in performance then RNN, in which it did. As a result, this does hint to some success of the lab. However, the RNN and LSTM numerical performance was extremely low and that hints to some issues with my procedure. Regardless, I would have to agree that this was a good learning experience because I was able to note the difference between the three different neural networks and do a comparison analysis. It was good to understand this from a practical perspective. However, I felt I could learn and understand the theory more in the future. Overall, however, it was a successful project.
</p>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab6/Source/">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab6/Documentation">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>Tensorflow Documentation: </b>I referred to Tensorflow Documentation to assist in doing the project. <a href="https://www.tensorflow.org/programmers_guide/">https://www.tensorflow.org/programmers_guide/</a><p>
<p><b>DL Lecture 4 Source Code (DeepLearning_Lesson4_SouceCode): </b>I referred to Lecture 4 Source code for CNN in order to find out a structured procedure for Text Classification. <b>I reused this code.</b>.
<p>
<p><b>DL Lecture 5 Source Code (DeepLearning_Lesson5_SouceCode): </b>I referred to Lecture 5 Source code for RNN/LSTM in order to find out a structured procedure for Text Classification. <b>I reused this code.</b>.
<p>
<p><b>Machine Learning Theory: </b>I referred to this site in order to learn more about theory for machine learning and Gradient Descent optimizer. This reference is used in my Evaluation and Discussion. <a href="http://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html
">http://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html
</a><p>
<p><b>DL Lecture 5 Slides Presentation (DeepLearning_Lesson5 pptx): </b>I referred to Lecture 5 presentation for theory on  RNN/LSTM in order to find out good information and theory for LSTM and cell state and hidden state process. <b>I reused this code.</b>.
<p>
<p><b>Lamda L2 parameter Theory: </b>I referred to this site in order to learn more about labmda and how it influenced my study of CNN networks in the code. This reference is used in my Evaluation and Discussion. <a href="https://stackoverflow.com/questions/12182063/how-to-calculate-the-regularization-parameter-in-linear-regression">https://stackoverflow.com/questions/12182063/how-to-calculate-the-regularization-parameter-in-linear-regression
</a><p>
<p><b>Adam Optimizer Theory: </b>I referred to this site in order to learn more about Adam Optomizer and Stochastic gradient theory. This reference is used in my Evaluation and Discussion, as well as the image/equation. <a href="https://machinelearningmastery.com/adam-optimization-algorithm-for-deep-learning/
">https://machinelearningmastery.com/adam-optimization-algorithm-for-deep-learning/
</a><p>
<p><b>RMS Optimizer Theory: </b>I referred to this site in order to learn more about RMS Optomizer which was used for LSTM/RNN. <a href="https://keras.io/optimizers/">https://keras.io/optimizers/
</a><p>
<p><b>Restaurant reviews dataset</b>  This was from Kaggle and organized by Yandex School of Data Analysis at Imperial College London. The format is the number followed by the review. <a href="https://www.kaggle.com/c/restaurant-reviews/data">https://www.kaggle.com/c/restaurant-reviews/data</a></p>