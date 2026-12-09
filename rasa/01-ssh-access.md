# Rasa 01 — Ask for SSH access

**Goal:** Claude on your computer can reach Rasa over SSH, the way everything on the device gets changed. Rasa
stays where it is, on its owner's home network; you co-manage it and do development on it. You make a key that
belongs to this computer only and send its public half to Rasa's owner, who adds it to the device. From then on
`ssh rasa` works.

**When:** first, before [02](02-device-and-development.md). You need: prompts 01-03 of the main series done, and
the GitHub invitation to the private `ijdio/rasa` repo (check github.com/notifications or your email).

## Prompt

```text
I'm going to co-manage and develop for Rasa, a jailbroken Kindle that belongs to a friend and stays on their home
network. Agents change it over SSH, as root, with key-only login: there is no password. Set this computer up and
write the message that asks for access. Don't change anything on the device in this prompt.

1. Get the Rasa repo onto this computer. It's private, so:
   - Check GitHub CLI is signed in as me: `gh auth status`. If it isn't, run `gh auth login` (GitHub.com, HTTPS,
     log in with a web browser) and walk me through the browser step.
   - Check I can see it: `gh repo view ijdio/rasa`. "Could not resolve to a Repository" means I haven't accepted
     the invitation yet: tell me to open github.com/ijdio/rasa/invitations, accept, and say when I have. Then
     check again.
   - Clone it into my Dev folder (the one my system repo lives beside; ask me if you can't tell):
     `gh repo clone ijdio/rasa <Dev folder>/rasa`. If it's already there, `git -C <Dev folder>/rasa pull` instead.
   - Show me where it is, and tell me that docs/device.md in it is the device's own guide.
2. My Claude settings deny you reading or editing anything in ~/.ssh, on purpose (set up in prompt 01 of the main
   series). Don't work around that: no other tool, no copying files out. Instead, prepare commands I paste into
   Terminal myself (PowerShell on Windows), one step per code block, and say what each does in one line:
   a. Make a key just for Rasa: ed25519, at ~/.ssh/id_ed25519_rasa (on Windows, %USERPROFILE%\.ssh), comment
      "<my first name in lowercase>-<this computer's short name>-to-rasa". Ask me first whether I want a
      passphrase; if I do, the config below stores it in the OS keychain (macOS: UseKeychain and AddKeysToAgent)
      so I'm not asked every time. Never reuse an existing key or copy one from another machine.
   b. Add a "Host rasa" entry to ~/.ssh/config, appended so nothing already there changes. Take it from the client
      entry in the "SSH" section of docs/device.md in the repo (Rasa has a fixed address on its home network),
      with my own key as the IdentityFile. If a "Host rasa" entry already exists, tell me instead of adding one.
   c. Print the public key (only the .pub file) so I can paste it back to you.
   Wait for me to paste the output of c. Check it is one line starting with "ssh-ed25519" and ending with the
   comment; if it looks like anything else, stop and tell me not to share it.
3. Write the message I'll send to Rasa's owner, in one code block I can copy, containing exactly:
   - my public key, the whole single line of id_ed25519_rasa.pub (starts with "ssh-ed25519");
   - my GitHub username;
   - the name of this computer, so the key can be labelled and removed later if I replace it.
   Say clearly that the private key (the file without .pub) never leaves this computer and must never be sent,
   pasted or committed anywhere. The owner adds the key to the device and to the repo themselves.
4. When I come back and say "access is set up", test it: `ssh rasa true`, then `ssh rasa uname -a`.
   - Rasa is only reachable from its home network. If I'm not on that Wi-Fi, a timeout is expected: tell me so,
     and don't try to work around it.
   - On that network, a timeout means Rasa is asleep or its Wi-Fi is off: ask me to wake it and try once more,
     never in a loop.
   - "Permission denied (publickey)" means the key isn't on the device yet: tell me to check with the owner.
```

## You should end up with

- The `ijdio/rasa` repo cloned into your Dev folder.
- `~/.ssh/id_ed25519_rasa` and its `.pub`, used for Rasa only, and a `Host rasa` entry in your SSH config.
- One message, sent to Rasa's owner, with your public key, GitHub username and computer name.
- After the reply, on Rasa's home network: `ssh rasa true` returns with no error.

## Notes for refining

- What the owner does with the message: add the key as one line to `device/authorized_keys` in the rasa repo
  (pull request, merge), then copy that file to `/mnt/us/rasa/ssh/authorized_keys` on Rasa. Rasa's own boot job
  puts it in place the next time it starts, or restart that job. `docs/device.md`, "SSH", has the details.
- Away from Rasa's home network there is no route to it yet. If remote work is wanted later, that's a change on
  the owner's side (a VPN into the home network), not something this prompt sets up.
