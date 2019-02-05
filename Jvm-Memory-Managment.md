                                         Jvm Memory Managment

1. Jvm memory 

1. Heap, GC

1. Monitoring


                                   Componet of java memory management

**Heap-->**  This is a place where all of object reside.

**Perm Gen (Permanent Generation Space)-->** This is special space for class loader. The Meta Data of the class/method. Perm gen is not part of heap memory. This is generate on run time by jvm. Inside perm gen that is contains special area called Method Area.

**Method Area -->** In this Area store static variable and constant and also store compile classes. Mean you can say its store class structure.


**Native memory -->** Native memory is where all other language specific code reside for example socket connection. They do not come in heap memory.




**PC Register -->** This is store the sequence of information all the instruction. which needs to execute next. There is one PC register created per thread. Its tell to threads what is need to do next. 



  

**Stack-->** The stack is where all are local primitive variable and object reference variable and method parameter store and also store of sequence of the of the application.

 

![](https://github.com/amresh087/imageRepo/blob/master/hole%20jvm%20memory%20management.png)