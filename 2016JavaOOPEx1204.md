``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class MouseAdaptorExample extends JFrame {
	JLabel label;	
	MouseAdaptorExample() {
		setTitle("Mouse Adaptor");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);		
		label = new JLabel("Hello");
		label.setSize(50, 20);
		label.setLocation(30,30);
		JPanel panel = new JPanel();
		panel.setLayout(null);
		panel.addMouseListener(new MyMouseListener());
		setContentPane(panel);
		panel.add(label);
		setSize(512,512);
		setVisible(true);
	}
	public static void main(String[] ar) {
		new MouseAdaptorExample();
	}
	private class MyMouseListener extends MouseAdapter {
		public void mousePressed(MouseEvent e) {
			int x = e.getX();
			int y = e.getY();
			label.setLocation(x, y);
		}
		public void mouseReleased(MouseEvent e) {
			label.setLocation(30,30);
		}
	}
}

```