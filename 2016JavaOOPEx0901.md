``` java
import java.util.Vector;

public class VectorExample {

	public static void main(String[] arg) {
		
		System.out.println("Hello Vector!");
		
		Vector<Double> v = new Vector<Double>();
		v.add(1.1);
		v.add(2.2);
		v.add(3.3);
		v.add(4.4);
		v.add(5.5);
		v.add(6.6);
		
		System.out.println("Size of vector =" + v.size());
		for(int i=0;i < v.size(); i++) {
			System.out.println(i + ":" + v.get(i));
		}
		
	}
}
```