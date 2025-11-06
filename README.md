# java-swing
The main objective of this experiment is to apply object-oriented concepts, and build java
application using Java’s Swing Concept.
Program
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
public class StudentRegistration {
    public static void main(String[] args) {
        new RegisterFrame();
    }
}
class RegisterFrame extends JFrame implements ActionListener {
    JTextField nameField;
    JRadioButton male, female;
    JCheckBox apple, samsung, redmi, oneplus;
    JComboBox<String> colorBox;
    JButton saveBtn;
    RegisterFrame() {
        setTitle("Register");
        setSize(400, 300);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(6, 2, 5, 5));
        // Components
        add(new JLabel("Name:"));
        nameField = new JTextField();
        add(nameField);
        add(new JLabel("Gender:"));
        JPanel genderPanel = new JPanel();
        male = new JRadioButton("Male");
        female = new JRadioButton("Female");
        ButtonGroup bg = new ButtonGroup();
        bg.add(male);
        bg.add(female);
        genderPanel.add(male);
        genderPanel.add(female);
        add(genderPanel);
        add(new JLabel("Model:"));
        JPanel modelPanel = new JPanel();
        apple = new JCheckBox("Apple");
        samsung = new JCheckBox("Samsung");
        redmi = new JCheckBox("Redmi");
        oneplus = new JCheckBox("OnePlus");
        modelPanel.add(apple);
        modelPanel.add(samsung);
        modelPanel.add(redmi);
        modelPanel.add(oneplus);
        add(modelPanel);
        add(new JLabel("Color:"));
        String[] colors = {"Black", "White", "Blue", "Red"};
        colorBox = new JComboBox<>(colors);
        add(colorBox);
        saveBtn = new JButton("Save");
        add(new JLabel());
        add(saveBtn);
        saveBtn.addActionListener(this);
        setVisible(true);
    }

    public void actionPerformed(ActionEvent e) {
        String name = nameField.getText();
        String gender = male.isSelected() ? "Male" : (female.isSelected() ? "Female" : "Not Selected");
        StringBuilder models = new StringBuilder();
        if (apple.isSelected()) models.append("Apple ");
        if (samsung.isSelected()) models.append("Samsung ");
        if (redmi.isSelected()) models.append("Redmi ");
        if (oneplus.isSelected()) models.append("OnePlus ");
        String color = (String) colorBox.getSelectedItem();
        new DisplayFrame(name, gender, models.toString(), color);
    }
}
class DisplayFrame extends JFrame {
    DisplayFrame(String name, String gender, String models, String color) {
        setTitle("Display");
        setSize(350, 200);
        setLayout(new BorderLayout());
        JTextArea displayArea = new JTextArea();
        displayArea.setEditable(false);
        displayArea.setText("Name: " + name + "\n"
                + "Gender: " + gender + "\n"
                + "Model: " + models + "\n"
                + "Color: " + color);
        add(displayArea, BorderLayout.CENTER);
        JButton okBtn = new JButton("OK");
        okBtn.addActionListener(e -> dispose());
        add(okBtn, BorderLayout.SOUTH);
        setVisible(true);
    }
}






Question 2 : Design a Java swing GUI application to add, subtract, multiply and divide two numbers by getting the input through text boxes and display the result in the message box on button click event.
Program
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class CalculatorGUI extends JFrame implements ActionListener {
    // Declare components
    private JTextField num1Field, num2Field;
    private JButton addBtn, subBtn, mulBtn, divBtn;

    public CalculatorGUI() {
        // Frame title
        setTitle("Swing Application");
        setLayout(new GridLayout(5, 2, 10, 10));

        // Labels and text fields
        JLabel label1 = new JLabel("Number 1");
        JLabel label2 = new JLabel("Number 2");
        num1Field = new JTextField(10);
        num2Field = new JTextField(10);

        // Buttons
        addBtn = new JButton("ADD");
        subBtn = new JButton("SUBTRACT");
        mulBtn = new JButton("MULTIPLY");
        divBtn = new JButton("DIVIDE");

        // Add action listeners
        addBtn.addActionListener(this);
        subBtn.addActionListener(this);
        mulBtn.addActionListener(this);
        divBtn.addActionListener(this);

        // Add components to frame
        add(label1);
        add(num1Field);
        add(label2);
        add(num2Field);
        add(addBtn);
        add(subBtn);
        add(mulBtn);
        add(divBtn);

        // Frame settings
        setSize(400, 250);
        setLocationRelativeTo(null);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setVisible(true);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        try {
            double num1 = Double.parseDouble(num1Field.getText());
            double num2 = Double.parseDouble(num2Field.getText());
            double result = 0;
            String operation = "";

            if (e.getSource() == addBtn) {
                result = num1 + num2;
                operation = "Addition";
            } else if (e.getSource() == subBtn) {
                result = num1 - num2;
                operation = "Subtraction";
            } else if (e.getSource() == mulBtn) {
                result = num1 * num2;
                operation = "Multiplication";
            } else if (e.getSource() == divBtn) {
                if (num2 == 0) {
                    JOptionPane.showMessageDialog(this, "Cannot divide by zero!", "Error", JOptionPane.ERROR_MESSAGE);
                    return;
                }
                result = num1 / num2;
                operation = "Division";
            }

            // Display result in message box
            JOptionPane.showMessageDialog(this, operation + ": " + result, "Message", JOptionPane.INFORMATION_MESSAGE);

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter valid numbers!", "Input Error", JOptionPane.ERROR_MESSAGE);
        }
    }

    public static void main(String[] args) {
        new CalculatorGUI();
    }
}
