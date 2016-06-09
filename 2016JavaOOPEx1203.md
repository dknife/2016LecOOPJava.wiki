``` java

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class ButtonAction extends JFrame {
	
	ButtonAction() {
		setTitle("My first window");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		JButton btn = new JButton("This is a button");
		btn.setBackground(Color.YELLOW);
		btn.addActionListener(new MyActionListener());
		btn.addMouseListener(new MyMouseListener());
		add(btn);
		
		setSize(512,512);
		setVisible(true);
	}
	
	public static void main(String[] a) {
		new ButtonAction();
	}
}

class MyMouseListener implements MouseListener {
	public void mouseEntered(MouseEvent e) {
		JButton btn = (JButton) e.getSource();
		btn.setBackground(Color.RED);		
	}
	public void mouseExited(MouseEvent e) {
		JButton btn = (JButton) e.getSource();
		btn.setBackground(Color.YELLOW);		
	}
	public void mousePressed(MouseEvent e) {}
	public void mouseReleased(MouseEvent e) {}
	public void mouseClicked(MouseEvent e) {}
}

class MyActionListener implements ActionListener {
	
	public void actionPerformed(ActionEvent e) {
		JButton btn = (JButton) e.getSource();
		if (btn.getText().equals("Action")) {
			btn.setText("액션!");
		}
		else {
			btn.setText("Action");
		}
	}
	
}



```