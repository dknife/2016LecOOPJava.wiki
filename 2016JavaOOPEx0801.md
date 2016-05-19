[[https://github.com/dknife/2016LecOOPJava/wiki]]

``` java
import java.util.*;

public class CurrentTime {
	
	public static void main(String[] s) {
		Calendar curTime = Calendar.getInstance();
		Calendar birthDay = Calendar.getInstance();

		birthDay.set(1970,8,13);
		
		long daysPassed =  daysBetween(birthDay, curTime);
		
		System.out.println(daysPassed*3);
	}
	
	static long daysBetween(Calendar s, Calendar e) {
		Calendar date = (Calendar) s.clone();
		int days = 0;
		while(date.before(e)) {
			date.add(Calendar.DAY_OF_MONTH, 1);
			days ++;
		}
		return days;
	}

}
```