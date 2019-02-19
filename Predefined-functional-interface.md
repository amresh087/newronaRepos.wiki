**Predicate -->** Its take one argument for input type variable then perform some test condition after that its return boolean type because it is contain test()

      interface Predicate<T>
       {
         Boolean test(T t);
       }  

**Function -->** Its take two argument first for input type and second for return type. Its contain apply method

      interface Function<T,R>
       {
         R apply(T t);
       }  


**Consumer -->** it is contain accept method and it is not return any things


      interface Consumer<T,R>
       {
         void accept(T t);
       }  



For example

				package com.amresh.functional;
				
				import java.util.function.Consumer;
				
				public class ConsumerDemo {
				
					public static void main(String[] args) {
						
						
						
						Consumer<String> c=s->{System.out.println(s);};
						
						c.accept("amresh");
						c.accept("verma");
						
						
				
					}
				
				}



