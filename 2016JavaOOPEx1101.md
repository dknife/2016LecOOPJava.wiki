``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class myFrame extends JFrame {
	
	myFrame() {
		setTitle("My first window");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		Container c = getContentPane();
		c.setBackground(Color.BLACK);
		c.setLayout(new FlowLayout());
		c.add(new JButton("OK"));
		c.add(new JButton("NO!!!"));
		c.add(new JButton("Cancel"));

		
		setSize(1024,768);
		setVisible(true);
	}
	
	public static void main(String[] arg) {
		myFrame mf = new myFrame();
	}

}

```