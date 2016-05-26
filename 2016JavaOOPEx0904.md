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
		
		// 모든 사전 데이터 출력
		
		//1. Set<String> keySet <- dictionary
		Set<String> keySet = dictionary.keySet();
		
		//2. Iterator <- keySet
		Iterator<String> keyIt = keySet.iterator();
		
		//3. Iterator:next으로 get()
		while(keyIt.hasNext()) {
			String curKey = keyIt.next();
			System.out.println(curKey + ":" + dictionary.get(curKey));
		}
		
		///////////////////////////////////
		
		while(true) {
			System.out.println("search key:");
			String key = myScanner.next();
			if(key.equals("end")) break;
			
			System.out.println("meaning: " + dictionary.get(key));
			
		}
	}
}

```