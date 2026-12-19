# Lab 02: Users & Permissions

## Commands
\`\`\`bash
sudo useradd -m -s /bin/bash win
id win
sudo passwd -l win
ls -ld /home/win
chmod 600 ~/key.txt
chmod 755 ~/site
chmod 644 ~/site/index.html
\`\`\`

## Result
- win uid=1001, /home/win drwxr-x--- (750)
- secret file 600, folder 755, normal file 644
