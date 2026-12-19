# Lab 03: SSH Key for GitHub (Multiple Accounts)

Push to GitHub over SSH when you have more than one GitHub account on the
same machine. This lab came from a real failure, including breaking the
whole SSH config with one missing newline — and fixing it.

## The problem

HTTPS push failed:

```text
remote: Permission denied to <another-account>/devops-labs.git
fatal: unable to access ... : The requested URL returned error: 403
```

Cause: the cached HTTPS credential belonged to a different GitHub account
than the repository owner. Git does not ask again while a credential is
cached, so every push kept failing as the wrong user.

Fix: one SSH key per account, selected by a Host alias in `~/.ssh/config`.

## Prerequisites

- Git installed, a local repo, and a GitHub account
- Replace `winpaing` below with your own GitHub username

## Step 1: Create a dedicated key

```bash
ssh-keygen -t ed25519 -C "winpaing" -f ~/.ssh/id_ed25519_winpaing
cat ~/.ssh/id_ed25519_winpaing.pub
```

- `-f` gives this account its own key file instead of overwriting `id_ed25519`
- Only the `.pub` (public) key ever leaves your machine

Add the public key in GitHub: **Settings → SSH and GPG keys → New SSH key**.

## Step 2: Add a Host alias

Append this to `~/.ssh/config`. Note the **blank line before `Host`** —
Step 4 shows what happens without it.

```bash
cat >> ~/.ssh/config <<'EOF'

Host github-winpaing
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_winpaing
  IdentitiesOnly yes
EOF
chmod 600 ~/.ssh/config ~/.ssh/id_ed25519_winpaing
```

- `Host github-winpaing` is a nickname you invent; `HostName` is the real server
- `IdentitiesOnly yes` stops SSH offering your other keys first
- One alias + key pair per GitHub account

## Step 3: Point the repo at the alias and test

```bash
cd ~/devops-lab
git remote set-url origin git@github-winpaing:winpaing/devops-labs.git
ssh -T git@github-winpaing
git push -u origin main
```

Expected from `ssh -T` (GitHub gives no shell, so this greeting means success):

```text
Hi winpaing! You've successfully authenticated, but GitHub does not
provide shell access.
```

If the greeting names the wrong account, the wrong key was offered —
check `IdentityFile` and `IdentitiesOnly` for that alias.

## Step 4: The real bug — one missing newline breaks all of SSH

The first attempt appended the alias directly after a config file that did
not end with a newline. The last existing line and the new `Host` merged:

```text
HostKeyAlgorithms +ssh-rsaHost github-winpaing
```

Every SSH command then failed, for every host:

```text
/Users/winpaing/.ssh/config line 56: Bad key types '+ssh-rsaHost'.
/Users/winpaing/.ssh/config: terminating, 1 bad configuration options
fatal: Could not read from remote repository.
```

### Fix

Look at the area first, then split the merged line:

```bash
sed -n '50,65p' ~/.ssh/config
python3 - <<'PY'
p = "/Users/winpaing/.ssh/config"   # your own ~/.ssh/config path
s = open(p).read().replace("+ssh-rsaHost github-winpaing",
                           "+ssh-rsa\n\nHost github-winpaing")
open(p, "w").write(s)
PY
ssh -T git@github-winpaing
```

Adjust the line numbers and the merged text to what `sed` actually shows
on your machine. Afterwards `git push -u origin main` worked.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Permission denied to <other-account>` over HTTPS | Cached credential for another account — switch the remote to SSH (Step 3) |
| `Bad configuration options` / `Bad key types` | Syntax error in `~/.ssh/config`; inspect with `sed -n`, fix the line |
| `Hi <wrong-account>!` from `ssh -T` | Wrong key offered — set `IdentityFile` + `IdentitiesOnly yes` |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600` the private key |
| Heredoc seems stuck (`>` prompt, Ctrl+C not helping) | A quote/`EOF` was mangled by copy-paste; close the terminal, reopen, and check the file before retrying |

## What I learned

- One SSH key + Host alias per GitHub account; the alias goes in the remote URL.
- Never share the private key; only `.pub` goes to GitHub.
- A single syntax error in `~/.ssh/config` breaks **all** SSH, not just one host.
- Always leave a blank line before appending a new `Host` block.
