<h1>Lab 3</h1>
<hr>
<br>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Utilize Machine Learning Techniques: LDA, Linear, and NLTK</p>
<br>
<h3>Features</h3>
<ul>
<li>Use Logistic Regression as a classification algorithm.</li>
<li>Implement Support Vector Machine Classification.</li>
<li>Lemmatization and Bigrams</li>
<li>K Nearest Neighbors Research</li>
</ul>
<br>
<h3>Configuration</h3>
<ul>
<li>Set up nltk library and import</li>
<li>Set up Python library scikit-learn</li>
<li>Set up matplot lib (Python library)</li>
<li>Use KNearest neighbors code in the Use-Case from Lecture 6</li>
<li>Python Library sklearn</li>
</ul>
<br>
<h3>Demo (Input/Output)</h3>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem1a.PNG"/>
<p><b>Problem 1-LDA</b> This image shows how the LDA results for NASDAQ Composite (^IXIC Yahoo Finance).</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem2a.PNG"/>
<p><b>Problem 2-This shows the accuracy of the RBF Error and the Linear Error. As can be seen, there are one errors out of all the data. Therefore it is highly accurate. The actual data used was the Iris dataset that was provided in sklearn.</p>
<p><b>Problem 2 exaplanation: </b> In order to increase accuracy, the best way is to utilize a higher kernal difference.
 This can give better results. Although it may slow down efficiency, it can give a more valid and accuate result. Although both models gave the same results. I would say RBF is better because it gives more options to change and alter.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem3a.PNG"/>
<p><b>Problem 3: Output</b> This shows the Bigrams, the top 5 bigrams, and the concatenated sentences of the bigrams. The input file that was used was created with beatifulsoup from the IC7 from </p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem4a.PNG"/>
<p><b>Problem 4a-Output of KMeans when K=50</b> This shows result when K=50. As a result the accuracy is 94%.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem4b.PNG"/>
<p><b>Problem 4b-Output of KMeans when K=1: </b> This shows result when K=1. As a result the accuracy is 100%.</p>
<p><b>Problem 4 exaplanation: </b>The larger K creates more random features and that allows for their to be a lower accuracy. When K=1 it creates less variation and less clusteres to be created when the units find the nearest-neighbors.
 As a result, it gives a high accuracy. </p>

<br>
<h3>Implementation</h3>
<code>import numpy as np
a = np.random.rand(15)

b=[]
for i in a:
    b.append(int(round(20*i)))

#Gives input values
print('Input Values: ')
for i in b:
    print(i)

mydict = {}
for i in b:
    if i in mydict:
        val = mydict.get(i,"none")
        mydict[i]=val+1
    else:
        mydict[i]=1
</code>
<p><b>Numpy library</b> This is a code snippet showing how numpy is used to produce random integers.</p>
<code>
#Book class for library system
class Book():
    def __init__(self):
        self.name = 'Default Title'
        self.pages = 100
        self.author = 'Default Author'
#Book Novel and inherited classes
class Novel(Book):
    def __init__(self):
        super(Book, self).__init__()
        self.genre = 'Drama'
        self.hero = 'Hero'
        self.villan = 'Villain'
        self.plot = 'The hero wins'
</code>
<p><b>Objected oriented programming</b> This is a code snippet showing how object-oriented programming works.</p>
<code>
#Gives input values
print('Input Values: ')
for i in b:
    print(i)

mydict = {}
for i in b:
    if i in mydict:
        val = mydict.get(i,"none")
        mydict[i]=val+1
    else:
        mydict[i]=1
</code>
<p><b>Dictionary use</b> This code snippet shows how the dictionary is used.</p>
<br>
<h3>Deployment</h3>
<p>The code was executed in PyCharm to create the code. The code was then added to Github and committed. The code was then pushed to my Github account. The code was in the Source folder, and the images and documentation was in the Documentation folder.</p>
<br>
<h3>Limitations</h3>
<ul>
<li>Better libraries available</li>
<li>Harder to utilize classes compared to other OOP languages, like Java-especially for encapsulation</li>
</ul>
<br>
<h3>Links</h3>
<ul>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab2/Source/">Source Code</a></li>
<li><a href="https://github.com/santosh500/APL_PythonDL_2018/tree/master/Lab2/Documentation/img">Documentation</a></li>
</ul>
<br>
<h3>References</h3>
<p><b>StackOverflow: </b>I referred to StackOverflow for help and references to complete my lab. Particulary for dictionaries, numpy, and class (OOP) usage. </p>
<p><b>Source for Python: </b>I refereed to this document in order to do Problem 3. This was assigned in IC7. <a href="https://en.wikipedia.org/wiki/Python_(programming_language)">https://en.wikipedia.org/wiki/Python_(programming_language)</a><p>
