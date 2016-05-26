``` java
import java.util.*;

public class myDictionary {

	public static void main(String[] s) {
		Scanner myScanner = new Scanner(System.in);
		
		HashMap<String, String> dictionary = new HashMap<String,String>();
		
		while(true) {
			System.out.println("input key:");
			String key = myScanner.next();
			if(key.equals("end")) break;
			
			System.out.println("meaning: ");
			String value = myScanner.next();
			
			dictionary.put(key, value);
		}
		
		while(true) {
			System.out.println("search key:");
			String key = myScanner.next();
			if(key.equals("end")) break;
			
			System.out.println("meaning: " + dictionary.get(key));
			
		}
	}
}
```