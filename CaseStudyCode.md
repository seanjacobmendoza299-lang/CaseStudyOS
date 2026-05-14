# CaseStudyOS
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.cpuschedulingfinal;

/**
 *
 * @author Sean Jacob Mendoza
 */
// ===== PACKAGES =====
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.awt.event.*;
import java.util.*;

// ===== DECLARATION OF VARIABLES =====
class Process {
    int pid, arrival, burst, remaining, priority;
    int completion, turnaround, waiting;

    Process(int pid, int arrival, int burst, int priority) {
        this.pid = pid;
        this.arrival = arrival;
        this.burst = burst;
        this.remaining = burst;
        this.priority = priority;
    }
}

class GanttEntry {
    String label;
    int time;

    GanttEntry(String label, int time) {
        this.label = label;
        this.time = time;
    }
}

    /**
     * Creates new form CPUSchedulingFinal
     */
public class CPUSchedulingFinal extends JFrame {

    private JTextField pidField, arrivalField, burstField, priorityField, quantumField;
    private JComboBox<String> algorithmBox;
    private DefaultTableModel inputModel, outputModel;
    private JTable inputTable, outputTable;
    private java.util.List<Process> processList = new ArrayList<>();
    private java.util.List<GanttEntry> gantt = new ArrayList<>();
    private JPanel ganttPanel;
    private JLabel avgLabel;

    public CPUSchedulingFinal() {
        setTitle("CPU Scheduling Simulator");
        setSize(1100, 700);
        setLocationRelativeTo(null);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new BorderLayout());

        // ===== INSTRUCTIONS PANEL =====
        JEditorPane instructions = new JEditorPane();

        instructions.setContentType("text/html");

        instructions.setText(
            "<html>" +
            "<body style='font-family: Arial; padding: 10px;'>" +

            "<h2>Instructions</h2>" +

            "<ol>" +
            "<li>Enter <b>Process ID</b>, <b>Arrival Time</b>, <b>Burst Time</b>, and <b>Priority</b>.</li><br>" +

            "<li>Click <b>'Add Process'</b> to insert the process into the table.</li><br>" +
                            
            "<li>Select a CPU Scheduling Algorithm from the dropdown menu.</li><br>" +

            "<li>Enter <b>Quantum</b> only for:<br>" +
            "&bull; Round Robin<br>" +
            "&bull; Priority + Round Robin</li><br>" +
                            
            "<li>Click <b>'Run Algorithm'</b> to compute scheduling results.</li><br>" +

            "<li>The program will automatically display:<br>" +
            "&bull; Process Results Table<br>" +
            "&bull; Average Waiting Time<br>" +
            "&bull; Average Turnaround Time<br>" +
            "&bull; Graphical Gantt Chart</li><br>" +
            
            "<li>Click <b>'Clear Inputs'</b> to clear all of the inputs and outputs.</li><br>" +                
            "</ol>" +
                    
            "</body></html>"
        );

        instructions.setEditable(false);
        instructions.setBackground(new Color(245, 245, 245));

        JScrollPane instructionScroll = new JScrollPane(instructions);

        instructionScroll.setBorder(
                BorderFactory.createTitledBorder("Instructions")
        );

        instructionScroll.setPreferredSize(new Dimension(320, 0));

        add(instructionScroll, BorderLayout.WEST);

        // ===== INPUT PANEL =====
        JPanel inputPanel = new JPanel(new GridLayout(3, 5, 10, 10));
        inputPanel.setBorder(BorderFactory.createTitledBorder("Process Input"));

        pidField = new JTextField();
        arrivalField = new JTextField();
        burstField = new JTextField();
        priorityField = new JTextField();
        quantumField = new JTextField();

        inputPanel.add(new JLabel("PID"));
        inputPanel.add(new JLabel("Arrival Time"));
        inputPanel.add(new JLabel("Burst Time"));
        inputPanel.add(new JLabel("Priority"));
        inputPanel.add(new JLabel("Quantum"));

        inputPanel.add(pidField);
        inputPanel.add(arrivalField);
        inputPanel.add(burstField);
        inputPanel.add(priorityField);
        inputPanel.add(quantumField);

        JButton addButton = new JButton("Add Process");
        JButton clearButton = new JButton("Clear Inputs");

        algorithmBox = new JComboBox<>(new String[]{
                "FCFS",
                "SJF",
                "SRT",
                "Round Robin",
                "Priority (Non-Preemptive)",
                "Priority (Preemptive)",
                "Priority + Round Robin"
        });

        JButton runButton = new JButton("Run Algorithm");

        inputPanel.add(addButton);
        inputPanel.add(clearButton);
        inputPanel.add(algorithmBox);
        inputPanel.add(runButton);

        add(inputPanel, BorderLayout.NORTH);

        // ===== TABLES =====
        // ===== INPUT TABLE =====       
        inputModel = new DefaultTableModel(new String[]{"PID", "AT", "BT", "PR"}, 0);
        inputTable = new JTable(inputModel);

        // ===== OUTPUT TABLE =====
        outputModel = new DefaultTableModel(
                new String[]{"PID", "AT", "BT", "PR", "CT", "TAT", "WT"}, 0);
        outputTable = new JTable(outputModel);

        JPanel centerPanel = new JPanel(new GridLayout(1, 2));

        centerPanel.add(new JScrollPane(inputTable));
        centerPanel.add(new JScrollPane(outputTable));

        add(centerPanel, BorderLayout.CENTER);

        // ===== GANTT PANEL =====
        ganttPanel = new JPanel() {
            protected void paintComponent(Graphics g) {
                super.paintComponent(g);

                if (gantt.size() < 2) return;

                int startX = 50;
                int y = 40;
                int height = 50;

                int totalTime = gantt.get(gantt.size() - 1).time;
                int panelWidth = getWidth() - 100;

                for (int i = 1; i < gantt.size(); i++) {
                    int duration = gantt.get(i).time - gantt.get(i - 1).time;
                    int width = (int)((double)duration / totalTime * panelWidth);
                    
                    String processLabel = gantt.get(i - 1).label;

                    g.setColor(getColor(processLabel));
                    g.fillRect(startX, y, width, height);

                    g.setColor(Color.BLACK);
                    g.drawRect(startX, y, width, height);

                    g.drawString(processLabel, startX + width / 3, y + 30);
                    g.drawString(String.valueOf(gantt.get(i - 1).time), startX, y + 70);

                    startX += width;
                }

                g.drawString(String.valueOf(gantt.get(gantt.size() - 1).time), startX, y + 70);
            }
        };

        ganttPanel.setPreferredSize(new Dimension(1000, 180));
        ganttPanel.setBorder(BorderFactory.createTitledBorder("Gantt Chart"));

        avgLabel = new JLabel("Average Waiting Time: 0 | Average Turnaround Time: 0");
        avgLabel.setHorizontalAlignment(SwingConstants.CENTER);

        JPanel bottomPanel = new JPanel(new BorderLayout());
        bottomPanel.add(ganttPanel, BorderLayout.CENTER);
        bottomPanel.add(avgLabel, BorderLayout.SOUTH);

        add(bottomPanel, BorderLayout.SOUTH);

        // ===== BUTTON ACTIONS =====
        addButton.addActionListener(e -> addProcess());
        clearButton.addActionListener(e -> clearAll());
        runButton.addActionListener(e -> runSelectedAlgorithm());

        setVisible(true);
    }
    
    // ===== ADD PROCESS =====
    private void addProcess() {
        try {
            int pid = Integer.parseInt(pidField.getText());
            int at = Integer.parseInt(arrivalField.getText());
            int bt = Integer.parseInt(burstField.getText());
            int pr = Integer.parseInt(priorityField.getText());

            // ===== CHECK FOR DUPLICATE PID =====
            for (Process existing : processList) {
                if (existing.pid == pid) {

                    JOptionPane.showMessageDialog(
                        this,
                        "Process ID (PID) already exists!\nPlease enter a unique PID.",
                        "Duplicate PID Error",
                        JOptionPane.ERROR_MESSAGE
                );

                return;
                }
            }

            // ===== CREATE PROCESS =====
            Process p = new Process(pid, at, bt, pr);
            processList.add(p);

            // ===== ADD TO TABLE =====
            inputModel.addRow(new Object[]{pid, at, bt, pr});

            // ===== CLEAR FIELDS =====
            pidField.setText("");
            arrivalField.setText("");
            burstField.setText("");
            priorityField.setText("");

        } catch (Exception ex) {
            JOptionPane.showMessageDialog(this, "Invalid Input!");
        }
    }
    
    // ===== CLEAR FIELDS =====
    private void clearAll() {
        processList.clear();
        gantt.clear();

        inputModel.setRowCount(0);
        outputModel.setRowCount(0);

        ganttPanel.repaint();

        avgLabel.setText("Average Waiting Time: 0 | Average Turnaround Time: 0");
    }

    // ===== CLONE PROCESS =====
    private java.util.List<Process> cloneList() {
        java.util.List<Process> copy = new ArrayList<>();

        for (Process p : processList) {
            copy.add(new Process(p.pid, p.arrival, p.burst, p.priority));
        }

        return copy;
    }

    // ===== RUN ALGORITHM =====
    private void runSelectedAlgorithm() {
        outputModel.setRowCount(0);
        gantt.clear();

        String algo = (String) algorithmBox.getSelectedItem();
        java.util.List<Process> result = null;
        // ===== VALIDATE QUANTUM =====
        if (algo.equals("Round Robin") ||
            algo.equals("Priority + Round Robin")) {

            if (quantumField.getText().trim().isEmpty()) {

             JOptionPane.showMessageDialog(
                    this,
                    "Quantum is required for " + algo + " scheduling.",
                    "Missing Quantum",
                    JOptionPane.ERROR_MESSAGE
            );
             return;
            }
        }
        
        switch (algo) {
            case "FCFS":
                result = fcfs(cloneList());
                break;

            case "SJF":
                result = sjf(cloneList());
                break;

            case "SRT":
                result = srt(cloneList());
                break;

            case "Round Robin":
                int q = Integer.parseInt(quantumField.getText());
                result = roundRobin(cloneList(), q);
                break;

            case "Priority (Non-Preemptive)":
                result = priorityNP(cloneList());
                break;

            case "Priority (Preemptive)":
                result = priorityPreemptive(cloneList());
                break;

            case "Priority + Round Robin":
                int pq = Integer.parseInt(quantumField.getText());
                result = priorityRR(cloneList(), pq);
                break;
        }

        double totalWT = 0;
        double totalTAT = 0;

        for (Process p : result) {
            outputModel.addRow(new Object[]{
                    p.pid,
                    p.arrival,
                    p.burst,
                    p.priority,
                    p.completion,
                    p.turnaround,
                    p.waiting
            });

            totalWT += p.waiting;
            totalTAT += p.turnaround;
        }

        avgLabel.setText(
                "Average Waiting Time: " + String.format("%.2f", totalWT / result.size()) +
                        " | Average Turnaround Time: " + String.format("%.2f", totalTAT / result.size())
        );

        ganttPanel.repaint();
    }

    // ===== FCFS =====
    private java.util.List<Process> fcfs(java.util.List<Process> processes) {
        processes.sort(Comparator.comparingInt(p -> p.arrival));

        int time = 0;

        for (Process p : processes) {
            if (time < p.arrival)
                time = p.arrival;

            gantt.add(new GanttEntry("P" + p.pid, time));

            time += p.burst;

            p.completion = time;
            p.turnaround = p.completion - p.arrival;
            p.waiting = p.turnaround - p.burst;
        }

        gantt.add(new GanttEntry(gantt.get(gantt.size() - 1).label, time));
        return processes;
    }

    // ===== SJF =====
    private java.util.List<Process> sjf(java.util.List<Process> processes) {
        java.util.List<Process> completed = new ArrayList<>();
        java.util.List<Process> ready = new ArrayList<>();

        processes.sort(Comparator.comparingInt(p -> p.arrival));

        int time = 0;

        while (!processes.isEmpty() || !ready.isEmpty()) {
            while (!processes.isEmpty() && processes.get(0).arrival <= time)
                ready.add(processes.remove(0));

            if (!ready.isEmpty()) {
                ready.sort(Comparator.comparingInt(p -> p.burst));
                Process p = ready.remove(0);

                gantt.add(new GanttEntry("P" + p.pid, time));

                time += p.burst;

                p.completion = time;
                p.turnaround = p.completion - p.arrival;
                p.waiting = p.turnaround - p.burst;

                completed.add(p);
            } else {
                time++;
            }
        }

        gantt.add(new GanttEntry(gantt.get(gantt.size() - 1).label, time));
        return completed;
    }

    // ===== SRT =====
    private java.util.List<Process> srt(java.util.List<Process> processes) {
        java.util.List<Process> completed = new ArrayList<>();
        java.util.List<Process> ready = new ArrayList<>();

        processes.sort(Comparator.comparingInt(p -> p.arrival));

        int time = 0;

        while (!processes.isEmpty() || !ready.isEmpty()) {
            while (!processes.isEmpty() && processes.get(0).arrival <= time)
                ready.add(processes.remove(0));

            if (!ready.isEmpty()) {
                ready.sort(Comparator.comparingInt(p -> p.remaining));
                Process p = ready.get(0);

                gantt.add(new GanttEntry("P" + p.pid, time));

                p.remaining--;
                time++;

                if (p.remaining == 0) {
                    p.completion = time;
                    p.turnaround = p.completion - p.arrival;
                    p.waiting = p.turnaround - p.burst;

                    completed.add(p);
                    ready.remove(p);
                }
            } else {
                time++;
            }
        }

        gantt.add(new GanttEntry(gantt.get(gantt.size() - 1).label, time));
        return completed;
    }

    // ===== ROUND ROBIN =====
    private java.util.List<Process> roundRobin(java.util.List<Process> processes, int quantum) {
        Queue<Process> queue = new LinkedList<>();
        java.util.List<Process> completed = new ArrayList<>();

        processes.sort(Comparator.comparingInt(p -> p.arrival));

        int time = 0, i = 0;

        while (!queue.isEmpty() || i < processes.size()) {
            while (i < processes.size() && processes.get(i).arrival <= time)
                queue.add(processes.get(i++));

            if (!queue.isEmpty()) {
                Process p = queue.poll();

                gantt.add(new GanttEntry("P" + p.pid, time));

                int exec = Math.min(quantum, p.remaining);
                p.remaining -= exec;
                time += exec;

                while (i < processes.size() && processes.get(i).arrival <= time)
                    queue.add(processes.get(i++));

                if (p.remaining > 0)
                    queue.add(p);
                else {
                    p.completion = time;
                    p.turnaround = p.completion - p.arrival;
                    p.waiting = p.turnaround - p.burst;

                    completed.add(p);
                }
            } else {
                time++;
            }
        }

        gantt.add(new GanttEntry(gantt.get(gantt.size() - 1).label, time));
        return completed;
    }

    // ===== PRIORITY + ROUND ROBIN =====
    private java.util.List<Process> priorityRR(java.util.List<Process> processes, int quantum) {
        java.util.List<Process> completed = new ArrayList<>();
        java.util.List<Process> ready = new ArrayList<>();

        processes.sort(Comparator.comparingInt(p -> p.arrival));

        int time = 0;

        while (!processes.isEmpty() || !ready.isEmpty()) {

            while (!processes.isEmpty() && processes.get(0).arrival <= time)
                ready.add(processes.remove(0));

            if (!ready.isEmpty()) {

                ready.sort(Comparator.comparingInt(p -> p.priority));
                int highestPriority = ready.get(0).priority;

                Queue<Process> queue = new LinkedList<>();
                Iterator<Process> iterator = ready.iterator();

                while (iterator.hasNext()) {
                    Process p = iterator.next();

                    if (p.priority == highestPriority) {
                        queue.add(p);
                        iterator.remove();
                    }
                }

                while (!queue.isEmpty()) {
                    Process p = queue.poll();

                    gantt.add(new GanttEntry("P" + p.pid, time));

                    int exec = Math.min(quantum, p.remaining);
                    p.remaining -= exec;
                    time += exec;

                    while (!processes.isEmpty() && processes.get(0).arrival <= time)
                        ready.add(processes.remove(0));

                    if (p.remaining > 0) {
                        queue.add(p);
                    } else {
                        p.completion = time;
                        p.turnaround = p.completion - p.arrival;
                        p.waiting = p.turnaround - p.burst;

                        completed.add(p);
                    }
                }
            } else {
                time++;
            }
        }

        gantt.add(new GanttEntry(gantt.get(gantt.size() - 1).label, time));
        return completed;
    }

    // ===== PREEMPTIVE PRIORITY =====
    private java.util.List<Process> priorityPreemptive(java.util.List<Process> processes) {
        java.util.List<Process> completed = new ArrayList<>();
        java.util.List<Process> ready = new ArrayList<>();

        processes.sort(Comparator.comparingInt(p -> p.arrival));

        int time = 0;

        while (!processes.isEmpty() || !ready.isEmpty()) {

            while (!processes.isEmpty() && processes.get(0).arrival <= time)
                ready.add(processes.remove(0));

            if (!ready.isEmpty()) {

                ready.sort(Comparator.comparingInt(p -> p.priority));
                Process p = ready.get(0);

                gantt.add(new GanttEntry("P" + p.pid, time));

                p.remaining--;
                time++;

                if (p.remaining == 0) {
                    p.completion = time;
                    p.turnaround = p.completion - p.arrival;
                    p.waiting = p.turnaround - p.burst;

                    completed.add(p);
                    ready.remove(p);
                }
            } else {
                time++;
            }
        }

        gantt.add(new GanttEntry(gantt.get(gantt.size() - 1).label, time));
        return completed;
    }

    // ===== NONPREEMPTIVE PRIORITY =====
    private java.util.List<Process> priorityNP(java.util.List<Process> processes) {
        java.util.List<Process> completed = new ArrayList<>();
        java.util.List<Process> ready = new ArrayList<>();

        processes.sort(Comparator.comparingInt(p -> p.arrival));

        int time = 0;

        while (!processes.isEmpty() || !ready.isEmpty()) {
            while (!processes.isEmpty() && processes.get(0).arrival <= time)
                ready.add(processes.remove(0));

            if (!ready.isEmpty()) {
                ready.sort(Comparator.comparingInt(p -> p.priority));

                Process p = ready.remove(0);

                gantt.add(new GanttEntry("P" + p.pid, time));

                time += p.burst;

                p.completion = time;
                p.turnaround = p.completion - p.arrival;
                p.waiting = p.turnaround - p.burst;

                completed.add(p);
            } else {
                time++;
            }
        }

        gantt.add(new GanttEntry(gantt.get(gantt.size() - 1).label, time));
        return completed;
    }

    private Color getColor(String label) {
        int hash = label.hashCode();

        return new Color(
                (hash >> 16) & 0xFF,
                (hash >> 8) & 0xFF,
                hash & 0xFF
        );
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(CPUSchedulingFinal::new);
    }
}
