<h1>DL Lab 1</h1>
<hr>
<br>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Introduction</h3>
<p>This lab deals with working with Tensorflow. This was the first project dealing wiith it. In this project, the goal was was to observe and create a Logistic regression model with a new dataset (MNIST). The optimizer, loss function was modeled based on the data and was implemented to create the logistic regression model. These values were then tested to predict the accuracy. After changing the hyperparameter, which is associated with the loss, similar results were then analyzed. I calculated the A number of online references were utilized in order to successfully complete this project. They can be noted in the references section.</p>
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
<li>Use a descent gradient optmizier to construct the model</li>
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



<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem1a.PNG"/>
<p><b>Problem 1-LDA</b> This image shows how the LDA results for NASDAQ Composite (^IXIC Yahoo Finance).</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem2a.PNG"/>
<p><b>Problem 2-This shows the accuracy of the RBF Error and the Linear Error. As can be seen, there are one errors out of all the data. Therefore it is highly accurate. The actual data used was the Iris dataset that was provided in sklearn.</p>
<p><b>Problem 2 Review Explanation: </b> In order to increase accuracy, the best way is to utilize a higher kernal difference.
 This can give better results. Although it may slow down efficiency, it can give a more valid and accuate result. Although both models gave the same results. I would say RBF is better because it gives more options to change and alter.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem3a.PNG"/>
<p><b>Problem 3: Output</b> This shows the Bigrams, the top 5 bigrams, and the concatenated sentences of the bigrams. The input file that was used was created with beatifulsoup from the IC7 from </p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem4a.PNG"/>
<p><b>Problem 4a-Output of KMeans when K=50</b> This shows result when K=50. As a result the accuracy is 94%. I used the code from Lecture 6 Source Code to complete this problem (see References).</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem4b.PNG"/>
<p><b>Problem 4b-Output of KMeans when K=1: </b> This shows result when K=1. As a result the accuracy is 100%. I used the code from Lecture 6 Source Code to complete this problem (see References).</p>
<p><b>Problem 4 Review Explanation: </b>After analyzing this problem with the Lecture 6 KNN code, the larger K creates more random features and that allows for their to be a lower accuracy. When K=1 it creates less variation and less clusteres to be created when the units find the nearest-neighbors.
 As a result, it gives a high accuracy. </p>

<br>
<h3>Implementation</h3>
<p><b>Problem 2: RBF Documentation</b> This is a code snippet showing how Sklearn and SVC are used to dor RBF.</p>
<code>
#RBF and SVC
rbf = SVC()
rbf.fit(Features_train, Labels_train)
SVC(C=1.0, cache_size=200, class_weight=None, coef0=0.0,
    decision_function_shape='ovr', degree=3, gamma='auto', kernel='rbf',
    max_iter=-1, probability=False, random_state=None, shrinking=True,
    tol=0.001, verbose=False)
</code>
<p><b>Problem 3: Lemmatization</b> This is a code snippet showing how lemmatization worked with sklearn.</p>
<code>
# lemmitazation
lemEngine=WordNetLemmatizer()
lemArray=[]
for word in tokens:
    if (lemEngine.lemmatize(word, 'n')) != word:
        lemArray.append(lemEngine.lemmatize(word,'n'))
    elif lemEngine.lemmatize(word, 'v') != word:
        lemArray.append(lemEngine.lemmatize(word, 'v'))
    else:
        lemArray.append(word)
for i in lemArray:
    output.write(i)
    output.write('\n')
</code>
<br>
<h3>Deployment</h3>
<p>The code was in PyCharm as well as Sklearn and Scikit to create the code. I then added my code to Github and committed. I pushed my code to Github account. My code is in the Source folder. My documentation and images are located in the Documentation folder.</p>
<br>
<h3>Limitations</h3>
<ul>
<li>Libraries had a lot of limitations because of separate features for like lemmatizationa and tokenization.</li>
<li>Hard to utilize plotting. It would be easier to implement plotting in more efficient ways.</li>
</ul>
<br>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab3/Source/">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab3/Documentation/img">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>StackOverflow: </b>I referred to StackOverflow for help and references to complete my lab. This includes for reading files and other logic. </p>
<p><b>Source for Python Problem 3: </b>I referred to this document in order to do Problem 3. This was assigned in IC7. <a href="https://en.wikipedia.org/wiki/Python_(programming_language)">https://en.wikipedia.org/wiki/Python_(programming_language)</a><p>
<p><b>Sklearn and SVC: </b>I referred to this documentation in order to do Sklearn and SVC as well as many of the features for this lab. <a href="http://scikit-learn.org/stable/documentation.html
">http://scikit-learn.org/stable/documentation.html
</a><p>
<p><b>Lecture 6 Source Code: </b>I referred to Lecture 6 Source code in order to find out the KNearestNeighbours analysis in Problem 4.
Python_SourceCode_lesson6\Python_SourceCode_lesson6\WithoutCrossvalidation\KNearestNeighbours
<p>
<p><b>Sklearn and SVC for Problem 2: </b>I referred to this documentation in order to do Sklearn and SVC for Problem 2 as well as many of the features for this lab. <a href="http://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html
">http://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html
</a><p>