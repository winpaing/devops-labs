# Lab 03: SSH Key for GitHub (Multiple Accounts)

## Problem
HTTPS push failed: Permission denied to another GitHub account (403).
Cause: cached HTTPS credential belonged to a different account.

## Solution: SSH key per account
\`\`\`bash
ssh-keygen -t ed25519 -C "winpaing" -f ~/.ssh/id_ed25519_winpaing
cat ~/.ssh/id_ed25519_winpaing.pub
# Add public key: GitHub > Settings > SSH and GPG keys > New SSH key
\`\`\`

## SSH config host alias
\`\`\`bash
cat >> ~/.ssh/config <<'EOF'

Host github-winpaing
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_winpaing
EOF
\`\`\`
Note: blank line before Host is important. Missing newline merged
"+ssh-rsaHost" and broke the whole config:
"Bad key types '+ssh-rsaHost'"

## Fix broken config
\`\`\`bash
sed -n '50,65p' ~/.ssh/config
python3 - <<'PY'
p="/Users/winpaing/.ssh/config"
s=open(p).read().replace("+ssh-rsaHost github-winpaing","+ssh-rsa\n\nHost github-winpaing")
open(p,"w").write(s)
PY
\`\`\`

## Use it
\`\`\`bash
git remote set-url origin git@github-winpaing:winpaing/devops-labs.git
ssh -T git@github-winpaing
git push -u origin main
\`\`\`

## Lesson
- One SSH key + Host alias per GitHub account
- Never share private key; only .pub goes to GitHub
- Config syntax error breaks all SSH
