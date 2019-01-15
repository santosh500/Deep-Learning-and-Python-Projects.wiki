<h1>Python Project 2</h1>
<hr>
<br>
<h3>Author</h3>
<p>by Paul Charles</p>
<br>
<h3>Objective</h3>
<p>Utilize numpy, object-oriented programming, and dictionaries within Python</p>
<br>
<h3>Features</h3>
<ul>
<li>Find books based on price within a price range.</li>
<li>Take a list and of contacts and change the number, name, and email using dictionaries.</li>
<li>Create a library system for a school in which the student has to check out a selection of books that are added to the library from the librarian.</li>
<li>Find the most common number in a number list that is randomly generated</li>
</ul>
<br>
<h3>Configuration</h3>
<ul>
<li>Python</li>
<li>Python Library re</li>
<li>PyCharm</li>
<li>Python Library numpy</li>
<li>Python Library random</li>
</ul>
<br>
<h3>Demo (Input/Output)</h3>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab2/Documentation/img/Problem1.PNG"/>
<p><b>Problem 1-Price Range</b> This image shows how the user inputting the value for minimum price and maximum price. Then the output will give the books that are within the price range.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab2/Documentation/img/Problem2a.PNG"/>
<p><b>Problem 2a-User obtains Contact by Name: Input and Output</b> This shows the user finding the contact based on the Name.</p>
<img src="https://github.com/santosh500/APL_PythonDL_2018/blob/master/Lab2/Documentation/img/Problem2b.PNG"/>
<p><b>Problem 2b-User obtains Contact by Number: Input and Output</b> This shows the user finding the contact based on the Number of the contact.</p>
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
