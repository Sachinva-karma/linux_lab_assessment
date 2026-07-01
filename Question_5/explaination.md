# Command Explanations - Question 5

- `lsblk`: I ran this utility to generate a tree-like list of all block storage devices and partitions currently attached to the machine, allowing me to view the raw hardware layout.
- `df -h`: I executed the disk free command with the human-readable flag to evaluate the available versus consumed storage space across all active file systems in easily understandable units like Gigabytes.
- `df -i`: I checked the inode statistics to ensure the file systems are not at risk of running out of file index nodes, which would prevent new file creation even if raw storage space is available.
- `vi Storage_Assessment_Report.txt`: I invoked the vi command-line text editor to actively draft, format, and save my final storage assessment findings directly within the terminal interface.