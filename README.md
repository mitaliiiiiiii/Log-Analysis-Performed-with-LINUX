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
