**Java Stream -->**  If you want process object from the collection then we should go for stream.


### For example if my requriment even number add in another list




		package com.amresh.functional;
		
		import java.util.ArrayList;
		import java.util.List;
		import java.util.stream.Collectors;
		
		public class StreamApi {
		
			public static void main(String[] args) {
		
				List<Integer> l = new ArrayList<>();
		
				l.add(0);
				l.add(10);
				l.add(20);
				l.add(5);
				l.add(15);
				l.add(25);
		
				System.out.println(l);
		
				// if my requriment even number add in another list
		
				// without stream api untill 1.7
				List<Integer> l1 = new ArrayList<>();
				for (Integer i : l) {
					if (i % 2 == 0) {
						l1.add(i);
					}
		
				}
				System.out.println(l1);
		
				// with stream api till 1.8
				List<Integer> l2 = l.stream().filter(i -> i % 2 == 0).collect(Collectors.toList());
				System.out.println(l2);
		
			}
		
		}



### If my requriment add double of every elements in another list

		package com.alight.functional;
		
		import java.util.ArrayList;
		import java.util.List;
		import java.util.stream.Collectors;
		
		public class StreamApi {
		
			public static void main(String[] args) {
		
				List<Integer> l = new ArrayList<>();
		
				l.add(0);
				l.add(10);
				l.add(20);
				l.add(5);
				l.add(15);
				l.add(25);
		
				System.out.println(l);
		
				// if my requriment even number add in another list
		
				// without stream api untill 1.7
				List<Integer> l1 = new ArrayList<>();
				for (Integer i : l) {
						l1.add(i*2);
				}
				System.out.println(l1);
		
				// with stream api till 1.8
				List<Integer> l2 = l.stream().map(i->2*i).collect(Collectors.toList());
				System.out.println(l2);
		
			}
		
		}





