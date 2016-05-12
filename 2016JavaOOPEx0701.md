``` java
import java.util.Scanner;

interface Character {
	int getX();
	int getY();
}

interface Controllable {
	void move(int dir);
}

interface Chaser {
	void follow(int x, int y);
}

class player implements Character, Controllable {
	int x; int y;
	
	public int getX() { return x; } //// Character interface
	public int getY() { return y; } //// Character interface
	public void move(int i)         //// Controllable interface 
	{ 
		switch(i) {
		case 1: x--; break;
		case 2: x++; break;
		case 3: y--; break;
		case 4: y++; break;
		}
	}
	
	public void setLocation(int x, int y) {
		this.x = x; this.y = y;
	}
}

class monster implements Character, Chaser {
	int x; int y;
	
	public int getX() { return x; } //// Character interface
	public int getY() { return y; } //// Character interface
	public void follow(int x, int y)//// Chaser interface  
	{
		int dx = x - this.x;
		int dy = y - this.y;
		this.x += (dx*2)*0.3;
		this.y += (dy*2)*0.3;		
	}	
	public void setLocation(int x, int y) {
		this.x = x; this.y = y;
	}
}

public class TestGame {
	
	public static void main(String[] arg) {
		Scanner scanner = new Scanner(System.in);
		player p = new player();
		monster m = new monster();
		p.setLocation(100, 100);
		m.setLocation(0, 50);
		while(true) {
			int px = p.getX();
			int py = p.getY();
			int mx = m.getX();
			int my = m.getY();
			System.out.println("player at (" + px + "," + py + ")");
			System.out.println("monster at (" + mx + "," + my + ")");
			
			System.out.print("player move:");
			int dir = scanner.nextInt();
			
			p.move(dir);
			m.follow(px, py);
			System.out.println("----------------------------------");
		}
		
		
	}
}

```