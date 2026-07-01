# Command Explanations - Question 3

- `touch original_file.txt`: I initialized an empty text file to act as the primary source for my linking operations.
- `echo "Hello Linux" > original_file.txt`: I inserted a basic text string into the original file so I could verify data retention later in the experiment.
- `ln original_file.txt hard_link.txt`: I generated a hard link, creating a secondary directory entry that points directly to the original file's physical data block.
- `ln -s original_file.txt sym_link.txt`: By adding the `-s` parameter, I created a soft link that simply acts as a shortcut pointing to the source file's location.
- `ls -li original_file.txt hard_link.txt sym_link.txt`: I executed this to retrieve the specific inode numbers, proving the hard link shares an inode with the source while the symlink gets its own.
- `rm original_file.txt`: I purposely deleted the initial file to observe how the system handles the remaining links when the parent reference is wiped.
- `cat hard_link.txt`: I verified that the hard link remains unbroken and still outputs the original text, as the underlying data block is still intact on the disk.
- `cat sym_link.txt`: I attempted to open the soft link and documented the resulting error, proving that a symlink becomes a dead end once its target file is deleted.