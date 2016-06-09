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
		
		JButton btn = new JButton("Exit");
		btn.addActionListener(new MyActionListener());
		add(btn);
		
		setSize(512,512);
		setVisible(true);
	}
	
	public static void main(String[] a) {
		new ButtonAction();
	}
}

class MyActionListener implements ActionListener {
	
	public void actionPerformed(ActionEvent e) {
		System.exit(0);
	}
	
}



```