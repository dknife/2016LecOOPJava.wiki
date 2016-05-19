[[https://github.com/dknife/2016LecOOPJava/wiki]]

``` java
import java.util.*;

public class MoonPhase {

	static Scanner scanner = new Scanner(System.in);
	
	public static void main(String[] s) {
		Calendar curTime = Calendar.getInstance();
		Calendar firstDate = Calendar.getInstance();
		firstDate.set(1900,0,31);
		
		int year, month, day;
		year = curTime.get(Calendar.YEAR);
		month = curTime.get(Calendar.MONTH);
		day = curTime.get(Calendar.DAY_OF_MONTH);
		System.out.println("오늘은 " + year + "년" + (month+1) + "월" + day + "일");
		
		long daysPassed =  daysBetween(firstDate, curTime);		
		double moonPhase = moonPhase(daysPassed);		
		System.out.println("Moon Phase = " + moonPhase);
		
		System.out.println("달의 상태를 알고 싶은 날짜를 입력하세요");
		System.out.println("몇 년?"); year = scanner.nextInt();
		System.out.println("몇 월?"); month = scanner.nextInt()-1;
		System.out.println("며칠?"); day = scanner.nextInt();
		curTime.set(year, month, day);
		daysPassed =  daysBetween(firstDate, curTime);		
		moonPhase = moonPhase(daysPassed);		
		System.out.println("Moon Phase = " + moonPhase);
	}
	
	static double moonPhase(long daysPassed) {
		double cycle = 29.530508853;
		double phase = daysPassed/cycle;
		phase = phase - Math.floor(phase);
		return phase;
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