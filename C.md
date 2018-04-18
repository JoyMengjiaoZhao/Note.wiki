# C++中"std::"是什么意思?
std是一个类（输入输出标准），它包括了cin成员和cout成员，using name space std ，以后才能使用它的成员。
# 如何在Mac下编写并运行C++程序？
## 使用vim新建一个c++程序文件，例如test.cpp : vim test.cpp
HelloWorld.cpp
#include<iostream>
using namespace std;
int main()
{
   cout<<"Hello world!"<<endl;
   return 0;
}

clang++编译
## 编译
$ clang++ -o HelloWorld HelloWorld.cpp 

## 执行
$ ./HelloWorld
Hello world!
1
2
3
4
5
6
g++编译
## 编译
$ g++ -c HelloWorld.cpp. <br>
$ g++ -o HelloWorld HelloWorld.o 

## 执行
$ ./HelloWorld 
Hello world!
# The main function
has return type type of int <br>
can be declared the following two formats: <br>
`int main();`<br>
`int main(int arg,char* arg[]);` // two-argument variant allows arbitrary number of C-style strings to be passed to program from environment in which program run. <br>