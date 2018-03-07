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
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab3/Documentation/Problem3a.PNG"/>
<p><b>Problem 3: Output</b> This shows the Bigrams, the top 5 bigrams, and the concatenated sentences of the bigrams. The input file that was used was created with beatifulsoup from the IC7 from </p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab2/Documentation/img/Problem2c.PNG"/>
<p><b>Problem 2c-User edits Contact: Input and Output</b> This shows the user editing the contact based on the Name, can also edit by number and email.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab2/Documentation/img/Problem3.PNG"/>
<p><b>Problem 3-Library System: Input and Output</b> This shows the Library which is based on a librarian and a student, which are inherited form a Person class. Then there are books available to check out, the librarian adds the book to the shelf. The books are of two types: Nonfiction and Novel, which are inherited from Book class. The librarian adds the books to the shelf and the student checks them out. The librarian tells the student which book(s) they checked out.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab2/Documentation/img/Problem4.PNG"/>
<p><b>Problem 4-Display most common number using numpy: Input and Output</b> This shows a random list being generated as input. A dictionary then sorts the numbers based on frequency, and then displays the most common number.</p>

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
