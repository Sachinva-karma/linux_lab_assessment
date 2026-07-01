# Command Explanations - Question 4

- `lsof | head -n 15`: I ran this command to list the active open files on the system, piping the output to limit it to the first 15 lines so the terminal wouldn't be flooded with background processes.
- `echo "Application running smoothly." > output.log`: I used the standard redirection arrow to take the text string output and push it into a newly created log file, demonstrating how to save terminal output.
- `ls /fake_directory_path 2> error_logs.txt`: I intentionally executed a command on a non-existent directory and used the `2>` operator to capture only the resulting error stream, funneling it safely into a separate text file.
- `ulimit -a`: I executed this to display a comprehensive list of system resource limits currently imposed on my shell session, allowing me to view constraints like the maximum permitted open file descriptors.