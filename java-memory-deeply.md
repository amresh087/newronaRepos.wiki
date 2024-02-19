## Compiler flag

-XX:+PrintCompilation

 ![image](https://github.com/amresh087/newronaRepos/assets/14867564/ab832af6-6c85-4def-a052-edbe0b561204)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/ac2a6fce-1f44-4822-a674-2b98c3b9ad0d)




1.	In output console first column is showing since the virtual machine is started in mile second.
2.	In output console second column is showing order the method is compiled in Mili second.
3.	In output console another column is showing blank but some value like below
a.	 n is denoted native method
b.	 s is denoted synchronous method
c.	! is denoted some exceptional handlings happen.
d.	% is denoted the code is natively complied no it is running special type of memory called code cache
4.	In output console showing number between 0 to 4. It is showing deep level of compilation.
a.	0 is denoted no compilation. The code is just interpreted.
b.	1 is denoted deep level of compilation happened.
c.	2 is denoted high deep level of compilation.
d.	3 is denoted more high level of compilation.
e.	4 is denoted more and more high level of compilation in this time special type of memory called code cache.

Note: If you write more complex code then c2 compiler with place in CodeCache 
Let me comment System.out.print code and pass input 5000 for generate prime number. 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/8a6882b0-b3ac-4643-a05e-f5a1ecee9a56)
 

Remote machine compiler flag

-XX:+UnlockDiagnosticVMOptions  -XX:+LogCompilation

![image](https://github.com/amresh087/newronaRepos/assets/14867564/f3e866da-b8fe-4de4-a023-dbebff821521)

 
Java compiler is decide if some code is more usage then that is compiled by c2

How can tune cache memory for 4 deep compiler flag

When code cache memory is full then we can get below waring
VM waring: CodeCache is full. Compiler has been disabled. 

Now we can find out JVM code cache size by using below command.
-XX:+PrintCodeCache

 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/70127369-e5b2-404f-9e82-c99e58121c9b)


Now if you want to increase code cache size then there are three parameters.
1.	InitialCodeCacheSize 
2.	ReservedCodeCacheSize
3.	CodeCacheExpansionSize

-XX:ReservedCodeCacheSize=28
-XX:ReservedCodeCacheSize=28k
-XX:ReservedCodeCacheSize=28m
-XX:ReservedCodeCacheSize=28g

Mean you can pass size in byte, kilobyte, megabyte, gigabyte.

 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/c12e5f15-88b3-464d-93ce-95aa19ee62c4)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/535b94f5-5f8d-45f4-bd39-7eab144ec676)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/6725274d-5227-492d-8205-f1667f4c681e)


![image](https://github.com/amresh087/newronaRepos/assets/14867564/1ec97cf2-a0e0-47a7-b638-fe06e0f914f9)


 
 

 
In this example, when first main will called then args variable place in stack then it will place value=7 in stack. Now it is calling calculate method.

Now control will go in calculate method then it will place data=7 after that it will place tempValue=10

After that it will place newValue=20 in stack. When complete the execution of the calculate method then it will remove all variable from stack.

Now value is changing value=20, the code flow is completed then finally stack will be empty

![image](https://github.com/amresh087/newronaRepos/assets/14867564/05aeb825-7924-4612-9bef-c8345b7bb8f3)
 

Mean Every thread having separate Stack.

 

 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/e5b6a309-fdb0-4950-b3a9-26c3d6b91791)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/7c5f3da6-9f83-438d-b816-db4cc320ce47)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/20cc0fe9-1857-47e0-aed0-a299d7a78ced)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/65bae9cf-854b-4f80-ae5f-1a2a7c4e66c7)

 

 

In metaspace storing meta data mean, which method is compile with byte code and which method is compiled with native code
All static variables is storing in Meta space. It is working same stack for static variables

In metaspace, all static variables will be live all time garbed collector never clean up

All class and thread having access to meta space


 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/62404872-5eb0-4d4c-b6ef-19ac5b524e8c)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/e2235b68-5ebd-43fa-9bad-df01894ba499)


![image](https://github.com/amresh087/newronaRepos/assets/14867564/9a728c10-9459-45f3-bb40-189df2569248)


![image](https://github.com/amresh087/newronaRepos/assets/14867564/474922f6-1bbd-4d6f-96bb-4ef17978acd4)

 

 
 

For performance we can increase string pool bucket size. But size number should be prime number
The default size is 60013

Now we are going to use next prime number is 120121
 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/5b65b087-db5a-4d5b-931e-4a4708ebe832)



Now we can check same code is taking less time
Now heap flag
 
 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/0f541468-6c84-406e-9d4e-98211a2ffee3)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/e86a22a3-3050-4365-9370-94bd426de3fa)


We can set heap size

 

 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/e4ae4b89-fd7c-4838-9154-e8f59fb2c4a8)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/82f90173-b361-41c3-bffe-f828dc2d4fc2)

![image](https://github.com/amresh087/newronaRepos/assets/14867564/ee061afe-1dc3-40c4-ac98-962b178c76d5)


 
We can also short sentences
 

 
 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/458bc204-d03f-4f00-8de8-4b099ddc05d2)


![image](https://github.com/amresh087/newronaRepos/assets/14867564/5cdf902e-de67-43b3-940d-59f3ada4da31)


![image](https://github.com/amresh087/newronaRepos/assets/14867564/1a422419-2947-460f-8bd0-f98ce1469af4)


![image](https://github.com/amresh087/newronaRepos/assets/14867564/5daac3a2-f46a-4ab5-aff1-934e6a1b5295)

 


Static variable never participates in garbage collection

 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/d3d7fff1-803d-40df-a02f-d0b1be07b7ee)


Above program run in java1.8


Now running in java11
 
![image](https://github.com/amresh087/newronaRepos/assets/14867564/3df6d4ea-5b2c-44bc-a7e0-c5fc48475b40)











