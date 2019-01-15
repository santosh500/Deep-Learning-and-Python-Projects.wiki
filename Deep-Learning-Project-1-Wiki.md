<h1>Deep Learning Project 1</h1>
<hr>
<br>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Introduction</h3>
<p>This lab deals with working with Tensorflow. This was the first project dealing with it. In this project, the goal was to observe and create a Logistic regression model with a new dataset (MNIST). The optimizer and loss function were modeled based on the data and was implemented to create the logistic regression model. These values were then tested to predict the accuracy. After changing the hyperparameter, which is associated with the loss, similar results were then analyzed. I calculated the number of online references which were utilized in order to successfully complete this project. They can be noted in the references section.</p>
<br>
<h3>Objective</h3>
<ul>
<li>Learn Tensorflow and the intermediate features of it</li>
<li>Learn Tensorboard and the basic features of it</li>
<li>Learn more indepth factors of Logistic Regression</li>
</ul>
<br>
<h3>Approaches/Methods</h3>
<ul>
<li>Utilize intermediate level of Tensorflow</li>
<li>Use a descent gradient optimizer to construct the model</li>
<li>Use placeholder, variables, and session from Tensorflow</li>
<li>Use Tensorboard to visualize the output</li>
<li>First step was to obtain the dataset, which was MNIST (tensorflow input_data)</li>
<li>Second step was to setup the parameters and libraries</li>
<li>numpy, tensorflow, and tensorflow input data was utilized</li>
<li>Create optimizer with the session</li>
<li>Validate the accuracy with both hyperparameter of 0.01 and 0.50</li>
</ul> 
<br>
<h3>Workflow</h3>
<code>
#Parameters
learningRate = 0.01
hyperParameter = 0.01
horizontalPixels = 28
verticalPixels=28
labelVariations = 10
</code>
<p><b>Parameters</b> This code shows the parameters, which was the first part of the workflow.</p>
<code>
# Placeholders and Variables
X = tf.placeholder(tf.float32, [50, horizontalPixels*verticalPixels])
Y = tf.placeholder(tf.float32, [50, labelVariations])
weight = tf.Variable(tf.random_normal(shape=[horizontalPixels*verticalPixels, labelVariations], stddev=0.01))
bias = tf.Variable(tf.zeros([1, labelVariations]))
</code>
<p><b>Placeholders and Variables</b> This code shows the placeholders and variables, which was the second part of the workflow.</p>
<code>
#Logistic Regression and Loss Functions
logisticRegression = tf.matmul(X, weight) + bias
generalLoss = tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits_v2(logits=logisticRegression, labels=Y))
regulationLoss = tf.nn.l2_loss(weight)
totalLoss= (hyperParameter * regulationLoss) + generalLoss
</code>
<p><b>Logistic Regressiona and Loss functions</b> This code defines the logistric regression model withich ontains the weight and bias. It also contains the loss functions, which was the third part of the workflow.</p>
<code>
# Gradient Descent Optimizer
GDOptimizer =tf.train.GradientDescentOptimizer(learning_rate=learningRate).minimize(totalLoss)
</code>
<p><b>Gradient Descent Optimizer</b> Utilizes learning rate to minimize total loss.</p>
<code>
#Find model for optimizer
    session.run(tf.global_variables_initializer())
    writer = tf.summary.FileWriter('./graphs/logisticRegressionDLLab', session.graph)
    #Number of epochs (50)
    for i in range(50):
        #Number of batches (50)
        for _ in range(50):
            #Divides into Xset and Yset for each batch
            Xset, Yset = dataset.train.next_batch(50)
            # Divides into Xset and Yset for each batch
            session.run([GDOptimizer, generalLoss], feed_dict={X: Xset, Y: Yset})
    writer.close()
</code>
<p><b>Create model</b> This code creates the model. Tensorboard features are noted in teh code ("FileWriter")</p>
<code>
#Find Accuracy
    accuratePredictions = 0
    for i in range(200):
        Xset, Yset = dataset.test.next_batch(50)
        nullVal, loss_batch, logits_batch = session.run([GDOptimizer, totalLoss, logisticRegression], feed_dict={X: Xset, Y:Yset})
        predictions = tf.nn.softmax(logits_batch)
        totalCorrect = tf.equal(tf.argmax(predictions, 1), tf.argmax(Yset, 1))
        accuracy = tf.reduce_sum(tf.cast(totalCorrect, tf.float32))
        accuratePredictions += session.run(accuracy)
    print( "Correct Predictions Rate {0}".format(accuratePredictions / 10000))
</code>
<p><b>Find accuracy</b> This code finds the accuracy of the model.</p>



<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab4/Documentation/ResultsHP0.01.PNG"/>
<p><b>Hyper Parameter = 0.01</b> This image shows the results when the hyper parameter was 0.01, which is near 0.89</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab4/Documentation/ResultsHP0.50.PNG"/>
<p><b>Hyper Parameter = 0.50</b> This image shows the results when the hyper parameter was 0.50, which rounds down to 0.82 </p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab4/Documentation/TensorboardPhoto1.PNG"/>
<p><b>Tensorboard View</b> This image shows the Tensorboard result.</p>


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
<p><b>DL 2 Source Code (DeepLearning_Lesson2_SouceCode): </b>I referred to DL Source code for linear regression in order to find out a structured procedure for Logistic Regression.
<p>
<p><b>Machine Learning Theory: </b>I referred to this site in order to learn more about theory for machine learning and Gradient Descent optimizer. This reference is used in my Evaluation and Discussion. <a href="http://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html
">http://ml-cheatsheet.readthedocs.io/en/latest/gradient_descent.html
</a><p>
