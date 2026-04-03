# Log-Analysis-Performed-with-LINUX
Exercise - 1: Linux Log Analysis using journalctl

Objective

This exercise demonstrates how to analyze system logs in Linux using "journalctl" and basic filtering techniques. The goal is to extract meaningful insights such as recent activities, errors, and authentication events.

---

1. View Recent Logs

Explanation:
Displays the most recent system logs to quickly check current system activity.

Command:

journalctl -n 100

---

2. View Logs from Last Boot

Explanation:
Shows all logs generated since the last system boot. Useful for troubleshooting startup issues.

Command:

journalctl -b

---

3. View Logs Within a Time Range

Explanation:
Filters logs based on a specific time window (e.g., last one hour) to narrow down investigation.

Command:

journalctl --since "1 hour ago"

---

4. Filter Logs by Service

Explanation:
Displays logs related to a specific service such as SSH, which helps in monitoring login activity.

Command:

journalctl -u ssh

---

5. Search for Errors in Logs

Explanation:
Filters logs to show only error-level messages for identifying system issues.

Command:

journalctl -p err

---

6. Analyze Authentication Logs

Explanation:
Searches for login-related events such as successful or failed SSH attempts.

Command:

journalctl | grep ssh

---

7. Save Logs to a File

Explanation:
Exports logs from the last boot into a file for further analysis or reporting.

Command:

journalctl -b > ~/logs_from_last_boot.txt

---

8. View Saved Logs

Explanation:
Displays the first few lines of the saved log file to verify its contents.

Command:

cat ~/logs_from_last_boot.txt | head

---

Conclusion

This exercise covers basic log analysis techniques in Linux using "journalctl". These commands help in monitoring system behavior, identifying errors, and investigating security-related events. Mastering these basics is essential for roles like SOC Analyst and System Administrator.

## Key Learnings

- Learned how to extract logs using journalctl
- Understood filtering by time, service, and priority
- Practiced saving logs for analysis
- Identified importance of permissions in Linux
-
-
-   ........................................................................................................................................

Exercise - 2: Log Analysis using awk

Objective

This exercise focuses on using "awk" to extract, filter, and analyze log data efficiently. It helps in parsing logs and identifying useful information such as timestamps, keywords, and user activity.

---

1. Extract Specific Columns (Date & Time)

Explanation:
Extracts specific columns (e.g., date and time) from system logs for structured analysis.

Command:

awk '{print $1, $2, $3}' /var/log/syslog

---

2. Filter Logs by Keyword

Explanation:
Displays only log entries that contain a specific keyword such as "root".

Command:

awk '/root/ {print $0}' /var/log/syslog

---

3. Count Occurrences (Failed Login Attempts)

Explanation:
Counts the number of occurrences of a specific pattern such as failed login attempts.

Command:

awk '/Failed/ {count++} END {print count}' /var/log/auth.log

---

4. Count Entries per User

Explanation:
Calculates how many times each user appears in authentication logs.

Command:

awk '/session opened/ {user[$11]++} END {for (u in user) print u, user[u]}' /var/log/auth.log

---

5. Save Filtered Logs to a File

Explanation:
Filters logs based on a keyword and saves the output into a new file for further analysis.

Command:

awk '/error/' /var/log/syslog > warning.log

---

Conclusion

Using "awk" allows efficient parsing and analysis of log files. It is a powerful tool for extracting patterns, counting events, and preparing logs for deeper investigation.

---

Key Learnings

- Learned how to extract specific fields from logs
- Understood keyword-based filtering using awk
- Practiced counting occurrences in logs
- Gained experience in user-based log analysis
- Learned how to export filtered results

---

.................................................................................................................................................................

Exercise - 3: Log Monitoring using tail

Objective

This exercise demonstrates how to monitor logs in real-time and analyze recent system activity using the "tail" command.

---

1. View Last 10 Log Entries

Explanation:
Displays the most recent 10 lines from a log file.

Command:

tail /var/log/syslog

---

2. Monitor Logs in Real-Time

Explanation:
Continuously monitors logs as new entries are added.

Command:

tail -f /var/log/syslog

---

3. Highlight Specific Keywords

Explanation:
Filters and highlights log entries containing specific keywords such as "error".

Command:

tail -f /var/log/syslog | grep --color=auto "error"

---

4. Monitor Multiple Log Files

Explanation:
Tracks multiple log files simultaneously.

Command:

tail -f /var/log/syslog /var/log/auth.log

---

5. Limit Output While Monitoring

Explanation:
Displays a fixed number of lines while monitoring logs in real-time.

Command:

tail -n 50 -f /var/log/syslog

---

Conclusion

The "tail" command is essential for real-time log monitoring and detecting ongoing system events or issues.

---

Key Learnings

- Learned real-time log monitoring
- Understood how to filter logs using grep
- Practiced monitoring multiple log sources
- Improved visibility into live system activity

---

...............................................................................................................................................................

Exercise - 4: Log Management using logrotate

Objective

This exercise focuses on managing and rotating logs to prevent excessive disk usage and maintain system performance.

---

1. Install logrotate

Explanation:
Installs the logrotate utility for managing log files.

Command:

sudo apt-get install logrotate

---

2. Force Log Rotation

Explanation:
Forces immediate log rotation based on configuration.

Command:

sudo logrotate -f /etc/logrotate.conf

---

3. Rotate Logs with Custom Configuration

Explanation:
Applies log rotation using a specific configuration file.

Command:

sudo logrotate /etc/logrotate.conf

---

Conclusion

Log rotation is crucial for maintaining system stability and ensuring logs do not consume excessive storage.

---

Key Learnings

- Learned importance of log management
- Understood how to rotate logs manually
- Gained knowledge of system log maintenance

---

................................................................................................................................................................

Exercise - 5: System Monitoring using htop

Objective

This exercise introduces "htop" for monitoring system performance such as CPU, memory, and running processes.

---

1. Launch htop

Explanation:
Starts the interactive system monitoring tool.

Command:

htop

---

2. Monitor System Resources

Explanation:
Displays CPU usage, memory usage, and running processes in real-time.

Command:

htop

---

3. Track Suspicious Processes

Explanation:
Helps identify abnormal or high-resource-consuming processes.

Command:

htop

---

Conclusion

"htop" provides a user-friendly interface for monitoring system performance and detecting anomalies.

---

Key Learnings

- Learned real-time system monitoring
- Understood process tracking
- Gained visibility into CPU and memory usage
- Identified suspicious system behavior.





