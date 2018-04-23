<h1>DL Lab 2</h1>
<hr>
<br>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Introduction</h3>
<p>This lab deals with working with understanding the concepts of Convulutional Neural Networks (CNN) with the example of Text Classification. This lab was conducted by utilizing the DL Lecture 4 source code to train a neural network to classify Yelp reviews into five classes, which are based on the number of "stars" that users give them. As a result, it is divided into five different classes based on stars. The model was evaluated based on hyperparameter change. This was executed in Tensorflow</p>
<br>
<h3>Objective</h3>
<ul>
<li>Learn Tensorflow and the intermediate features of it</li>
<li>Implement CNN with text classification</li>
<li>Analyze and evaluate the changes in hyperparameters and the results for loss and accuracy</li>
</ul>
<br>
<h3>Approaches/Methods</h3>
<ul>
<li>Load the data with for each class, which is found in the data folder</li>
<li>Set hyperparameters such as embedding dimnsion, filter size, and dropout keep probability</li>
<li>Set training parameters such as epochs, checkpoints, etc.</li>
<li>Use Adam optimizer to construct the model</li>
<li>Use placeholder, variables, and session from Tensorflow</li>
<li>Organize and split the traning data (data_helper.py)</li>
<li>Run CNN, which incorporates placeholders for input and output, an embedding layer, and the convolution and maxpool layer for each batch.</li>
<li>Obtain summaries for loss and accuracy</li>
<li>Calculate Mean cross-entropy loss and accuracy</li>
</ul> 
<br>
<h3>Workflow</h3>
<code>
# Data loading params
tf.flags.DEFINE_float("dev_sample_percentage", .1, "Percentage of the training data to use for validation")
tf.flags.DEFINE_string("five_data_file", "./data/rt-polaritydata/fiveRating.txt", "Data source for the five data.")
tf.flags.DEFINE_string("four_data_file", "./data/rt-polaritydata/fourRating.txt", "Data source for the four data.")
tf.flags.DEFINE_string("three_data_file", "./data/rt-polaritydata/threeRating.txt", "Data source for the three data.")
tf.flags.DEFINE_string("two_data_file", "./data/rt-polaritydata/twoRating.txt", "Data source for the two data.")
tf.flags.DEFINE_string("one_data_file", "./data/rt-polaritydata/oneRating.txt", "Data source for the one data.")
</code>
<br>
<code>
 # Define Training procedure
 # Utilize the Adam optimizer to help train the model
        global_step = tf.Variable(0, name="global_step", trainable=False)
        optimizer = tf.train.AdamOptimizer(1e-3)
        grads_and_vars = optimizer.compute_gradients(cnn.loss)
        train_op = optimizer.apply_gradients(grads_and_vars, global_step=global_step)
</code>
<br>
<code>
 # Embedding layer
        with tf.device('/cpu:0'), tf.name_scope("embedding"):
            self.W = tf.Variable(
                tf.random_uniform([vocab_size, embedding_size], -1.0, 1.0),
                name="W")
            self.embedded_chars = tf.nn.embedding_lookup(self.W, self.input_x)
            self.embedded_chars_expanded = tf.expand_dims(self.embedded_chars, -1)
</code>
<br>
<code>
 # Load data from files
    five_examples = list(open(five_data_file, "r").readlines())
    five_examples = [s.strip() for s in five_examples]
    four_examples = list(open(four_data_file, "r").readlines())
    four_examples = [s.strip() for s in four_examples]
    three_examples = list(open(three_data_file, "r").readlines())
    three_examples = [s.strip() for s in three_examples]
    two_examples = list(open(two_data_file, "r").readlines())
    two_examples = [s.strip() for s in two_examples]
    one_examples = list(open(one_data_file, "r").readlines())
    one_examples = [s.strip() for s in one_examples]
</code>




<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab5/Documentation/NormalAccuracyConsole.PNG"/>
<p><b>Hyper Parameter = 0.00</b> This image shows the results when the hyper parameter (L2 lamda) was 0.00, this is 0.76 accuracy and over 66193 loss</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab5/Documentation/NormalAccuracyConsoleParameter.PNG"/>
<p><b>Hyper Parameter = 0.50</b> This image shows the results when the hyper parameter (L2 lamda) was 0.50, this is 0.76 accuracy and over 66193 loss. As a result, there is no change when changing this hyper parameter </p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab5/Documentation/TensorflowGraph1.PNG"/>
<p><b>Tensorboard View</b> This image shows the Tensorboard result for the graph. As can be seen it used the Adams optimizer.</p>


<br>
<h3>Dataset</h3>
<p>This dataset was obtained from the location: <a href="http://yann.lecun.com/exdb/mnist/">http://yann.lecun.com/exdb/mnist/</a>. This was from National Institute of Standards and Technology. This dataset has a training set of 60,000 training samples, and a test set of 10,000 samples. The dataset is available for Data science and machine learning students and can be imported from the Tensorflow library. The dataset is composed of numerical digits from 0-9, which are handwritten by different individuals. There are labels that correspond to the actual digits for the written ones. As a result, this is an excellent dataset that can be used for machine learning.</p>
</br>
<br>
<h3>Parameters</h3>
<ul>
<li><b>Learning Rate: </b>This shows the depth of each step in the gradient descent optimizer. Larger rates mean it will be quicker but could be inaccurate. Smaller rates mean it will be slower, but will definitely find the minimum curve.</li>
<li><b>Hyper Parameter: </b>This is a scalar for the regulation loss.</li>
<li><b>Horizontal/Vertical Pixels: </b>This is the value of 28 because each image form the dataset is 28x28 pixels.</li>
<li><b>Label Parameters: </b>This is a constant value of 10 because the number of digits are 10, which are the possible labels.</li>
<li><b>Loss: </b>This is how well the function performs at predicting outputs. It changes with the optimizer and is adjusted with optimization.</li>
<li><b>Gradient Descent Optimizer (GDOptimizer): </b>This to find the lowest point or minima to create the best optimizer but lowering the loss to a minimum.</li>
</ul>
</br>
<h3>Evaluation & Discussion</h3>
<ul>
<p>This project deals with optimizing the function by using a learning rate of 0.01 and a hyperParameter of 0.1. The method in which this is executed is that each image (28x28) pixels will be used as placeholder (X). In the same way the labels, which are 10 options for each digit from 0-9, will be used as a placeholder Y. Weight, which is how important each image is, is a variable and is based on the size of each image and the variation of the 10 labels. The bias, which signals the tendency of the model, is given by the size of the labels. The regression function is given as </p>
<br>
<h5>Y = X*weight + bias.</h5> 
<br>
<p>
The total loss is composed of the hyperParameter, regulation loss, which is dependent on weight, and the general loss, which is calculated with the softmax cross entropy, which is a way to find the distance similar to Euclidean distance difference.  The equation is given below:
</p>
<br>
<h5>totalLoss= (hyperParameter * regulationLoss) + generalLoss</h5> 
<br>
<p>
The gradient descent optimizer is used to find the optimized model by factoring the minimum loss. The learning rate was 0.01, which is small. We keep it small because though it might take longer to find the minima, it will accurately calculate it. For calculating it, it uses fifty epochs to feed the optimizer given the total loss. This is then tested by feeding random sets in batch size and finding the accuracy.
</p>
<br>
<h3>Conclusion</h3>
<p>
The main results noted was that when the hyperparameter was 0.01, it gave a better predictions rate of 0.8883. When it was a higher hyperparameter of 0.5, it gave a lower prediction rate of 0.8214. The explanation of this is because the higher hyperparameter gives a higher total loss. Therefore, it gives a worse prediction rate. Therefore, that explains the results and that makes sense from a logical perspective.
</p>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab4/Source/">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab4/Documentation">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>Tensorflow Documentation: </b>I referred to Tensorflow Documentation to assist in doing the project. <a href="https://www.tensorflow.org/programmers_guide/">https://www.tensorflow.org/programmers_guide/</a><p>
<p><b>Standford University Notes and Tutorial for Logistic Regression: </b>I referred to this documentation in order to do many of the features for this lab. I used the same template and similar procedures.<a href="https://web.stanford.edu/class/cs20si/2017/lectures/notes_03.pdf
">https://web.stanford.edu/class/cs20si/2017/lectures/notes_03.pdf
</a><p>
<p><b>Multinomial Logistic Regression with Tensorflow: </b>I referred to this YouTube video in order to do many of the features for this lab. I used the same template and similar procedures. It had good ideas on incorporating the hyperparameter for loss. <a href="https://www.youtube.com/watch?v=2JiXktBn_2M&t=462s
">https://www.youtube.com/watch?v=2JiXktBn_2M&t=462s
</a><p>
<p><b>DL Lecture 2 Source Code (DeepLearning_Lesson2_SouceCode): </b>I referred to Lecture 8 Source code for linear regression in order to find out a structured procedure for Logistic Regression.
<p>
<p><b>Machine Learning Theory: </b>I referred to this site in order to learn more about theory for machine learning and Gradient Descent optimizer. This reference is used in my Evaluation and Discussion. <a href="http://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html
">http://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html
</a><p>
