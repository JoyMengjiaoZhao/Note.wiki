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

# 5. Shuffle data (matrix x)
`shuffle_indices = np.random.permutation(np.arange(len(x)))`
<br>`x_shuffled = x[shuffle_indices]`