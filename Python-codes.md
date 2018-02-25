# 1. strip()方法
用于移除字符串头尾指定的字符（默认为空格）<br>
 `str = "0000000     Runoob  0000000"; 
print str.strip( '0' );  # 去除首尾字符 0
str2 = "   Runoob      ";   # 去除首尾空格
print str2.strip();`

Output: <br>
-----Runoob  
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
<br> array([[1, 2],
<br>       [3, 4],
<br>       [5, 6]])
<br> `np.concatenate((a, b.T), axis=1)`<br>
array([[1, 2, 5],
       [3, 4, 6]])