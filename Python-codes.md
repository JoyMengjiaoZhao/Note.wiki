# 1. strip()方法
用于移除字符串头尾指定的字符（默认为空格）<br>
 `str = "0000000     Runoob  0000000"; 
print str.strip( '0' );  # 去除首尾字符 0
str2 = " Runoob   (space)   ";   # 去除首尾空格
print str2.strip();`

Output: <br>
  (space)   Runoob  
Runoob

# 2. readlines()
.readlines()自动将文件内容分析成一个行的列表，该列表可以由 Python 的 for... in ... 结构进行处理
<br># 打开文件
`fo = list(open("runoob.txt", "r").readlines()) #依次读取每行
for line in fo:                            
    line = line.strip()                             #去掉每行头尾空白` 
# 3. numpy.concatenate((),axis=0/1)
`a = np.array([[1, 2], [3, 4]])
 b = np.array([[5, 6]])
 np.concatenate((a, b), axis=0)`
<br> **Output**. array([[1, 2],
<br>                   [3, 4],
<br>                   [5, 6]])
<br> `np.concatenate((a, b.T), axis=1)`
<br>**Output**. array([[1, 2, 5],
<br>                   [3, 4, 6]])

# 4. Pre-processing steps in the natural language processing systems<br>
<br>**Example**<br>
`max_document_length = max([len(x.split(" ")) for x in x_text])` #the maximum width <br>
`vocab_processor = learn.preprocessing.VocabularyProcessor(max_document_length)`#turn text into matrix contain vocabulary_, every word maps to a number <br>
`x = np.array(list(vocab_processor.fit_transform(x_text)))`#form the matrix length*width(56) <br>
<br>**Explanation**<br>
Lets say that you have just two documents I like pizza and I like Pasta. Your whole vocabulary consists of these words (I, like, pizza, pasta) For every word in the vocabulary, there is an index associated like so (1, 2, 3, 4). Now given a document like I like pasta it can be converted into a vector [1, 2, 4]. This is what the learn.preprocessing.VocabularyProcessor does. The parameter max_document_length makes sure that all the documents are represented by a vector of length max_document_length either by padding numbers if their length is shorter than max_document_length and clipping them if their length is greater than max_document_length.

## Example

`import numpy as np.  
from tensorflow.contrib import learn.  

x_text = ['This is a cat','This must be boy', 'This is a a dog'].   
max_document_length = max([len(x.split(" ")) for x in x_text]).  

**Create the vocabularyprocessor object, setting the max lengh of the documents.**.  
vocab_processor = learn.preprocessing.VocabularyProcessor(max_document_length).   

**Transform the documents using the vocabulary.**.  
x = np.array(list(vocab_processor.fit_transform(x_text)))        

**Extract word:id mapping from the object.**.  
vocab_dict = vocab_processor.vocabulary_._mapping.  
Output: {'must': 5, 'be': 6, 'boy': 7, 'dog': 8, 'a': 3, 'is': 2, 'This': 1, 'cat': 4, '<UNK>': 0}.   

**Sort the vocabulary dictionary on the basis of values(id).**.  
**Both statements perform same task.**.   
#sorted_vocab = sorted(vocab_dict.items(), key=operator.itemgetter(1)).   
sorted_vocab = sorted(vocab_dict.items(), key = lambda x : x[1]).   

**Treat the id's as index into list and create a list of words in the ascending order of id's word with id i goes at index i of the list.**    
vocabulary = list(list(zip(*sorted_vocab))[0]).   

print(vocabulary).   
print(x)`.    
# 5. Shuffle data (matrix x)
`shuffle_indices = np.random.permutation(np.arange(len(x)))`
<br>`x_shuffled = x[shuffle_indices]`
# python在函数的修改变量值
和其他语言不一样，传递参数的时候，python不允许程序员选择采用传值还是传引用。Python参数传递采用的肯定是“传对象引用”的方式。
实际上，这种方式相当于传值和传引用的一种综合。如果函数收到的是一个可变对象（比如字典或者列表）的引用，
就能修改对象的原始值－－相当于通过“传引用”来传递对象。如果函数收到的是一个不可变对象（比如数字、字符或者元组）的引用，
就不能直接修改原始对象－－相当于通过“传值'来传递对象。
python一般内部赋值变量的话，都是传个引用变量，和C语言的传地址的概念差不多。可以用id()来查询内存地址<br>
下面的str_是可修改的对象，因此在add函数中可以修改：<br>
`#!/usr/bin/env python  
#coding=utf-8  
  
  
  
def add(s):  
    s += 'b'  
    print "In add function :", s  
  
  
if __name__ == "__main__":  
    str_ = list("aaa")  
    add(str_)  
    print "In main function:", str_ `

<br>输出为：

[plain] view plain copy
In add function : ['a', 'a', 'a', 'b']  
In main function: ['a', 'a', 'a', 'b']  






下面的str_是不可修改的对象，因此在add函数中不能修改：

[python] view plain copy
#!/usr/bin/env python  
#coding=utf-8  
  
  
  
def add(s):  
    s += 'b'  
    print "In add function :", s  
  
  
if __name__ == "__main__":  
    str_ = "aaa"  
    add(str_)  
    print "In main function:", str_  

[plain] view plain copy
In add function : aaab  
In main function: aaa  

关于python的复制

    
如果a=b的话， a和b的地址是相同的；如果只是想拷贝，那么就得用 a=b[:]。

！！！注意这一点，这可是可以引起重大错误的。。。
# Rank List!
`sorted(nums)`<br>
`sum()`
`sorted(nums)[::2]`全部奇数相加
# Define an empty list
## You can't assign values to List items which don't exist. 
You can use one of the two methods to solve this problem. One, you can use this command List.append(value). or Second, you can create a list apriori which contains as many zeros as your list will contain by using the command unsortedList= numpy.zeros(i), it will create a list with i number of zeros then you can replace those zeros using your code.
## get a r*c size matrix nums in list format
`nums=range(r*c)<br>
numpy.reshape(nums, (r, c)).tolist()`<br>
`import numpy as np`<br>
`np.array([[1,2,3],[4,5,6]]).tolist()`<br>
`[[1, 2, 3], [4, 5, 6]]`<br>