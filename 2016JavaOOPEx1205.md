``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class MouseAdaptorExample extends JFrame {
	JLabel label;	
	JLabel lCode, lChar, lString;
	
	MouseAdaptorExample() {
		setTitle("Mouse Adaptor");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);		
		label = new JLabel("Hello");
		label.setSize(50, 20);
		label.setLocation(30,30);
		
		lCode = new JLabel("Code");
		lChar = new JLabel("Char");
		lString = new JLabel("String");
		lCode.setSize(50,20);
		lCode.setLocation(100, 30);
		lChar.setSize(50,20);
		lChar.setLocation(150, 30);
		lString.setSize(50,20);
		lString.setLocation(200, 30);
		
		JPanel panel = new JPanel();
		panel.setLayout(null);
		panel.addMouseListener(new MyMouseListener());
		panel.addKeyListener(new MyKeyListener());
		setContentPane(panel);
		panel.add(label);
		panel.add(lCode);
		panel.add(lChar);
		panel.add(lString);
		
		
		setSize(512,512);
		setVisible(true);
		panel.requestFocus();
	}
	public static void main(String[] ar) {
		new MouseAdaptorExample();
	}
	
	private class MyKeyListener extends KeyAdapter {
		public void keyPressed(KeyEvent e) {
			int code = e.getKeyCode();
			char c = e.getKeyChar();
			String text = e.getKeyText(code);
			lCode.setText(Integer.toString(code));
			lChar.setText(Character.toString(c));
			lString.setText(text);

		}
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