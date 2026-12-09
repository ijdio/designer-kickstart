# Rasa 01 — Ask for SSH access

**Goal:** Claude on your computer can reach Rasa over SSH, the way everything on the device gets changed. You make
a key that belongs to this computer only, and send its public half to the person who set Rasa up. They add it to
the device, and from then on `ssh rasa` works.

**When:** first, before [02](02-device-and-development.md). You need: Rasa charged and on Wi-Fi, prompts 01-03 of
the main series done, and the GitHub invitation to the private `ijdio/rasa` repo accepted (check
github.com/notifications or your email).

## Prompt

```text
I've been given a jailbroken Kindle called Rasa. Agents change it over SSH, as root, with key-only login: there is
no password. Set this computer up to ask for access.

1. Make an SSH key just for Rasa: ed25519, at ~/.ssh/id_ed25519_rasa (on Windows, %USERPROFILE%\.ssh), with the
   comment "<my first name in lowercase>-<this computer's short name>-to-rasa". Never reuse an existing key, and
   never copy a key from another machine. Ask me whether I want a passphrase; if I do, store it in the OS keychain
   (macOS: UseKeychain and AddKeysToAgent in the ssh config) so I'm not asked every time.
   My Claude settings may deny reading files in ~/.ssh. The only file anyone ever needs is the .pub one; if you
   can't read it, give me the one command to print it and I'll paste the output.
2. Add a host entry to ~/.ssh/config, keeping what's already there:
     Host rasa
         HostName <Rasa's IP address, ask me; until we know it, leave a TODO comment>
         User root
         IdentityFile ~/.ssh/id_ed25519_rasa
         IdentitiesOnly yes
         ConnectTimeout 10
         ServerAliveInterval 30
   To find the IP: in KOReader (the reading app on Rasa), open the top menu → the network (Wi-Fi) icon → Network
   info. Tell me where to tap, in plain words.
3. Get the Rasa repo onto this computer. It's private, so:
   - Check GitHub CLI is signed in as me: `gh auth status`. If it isn't, run `gh auth login` (GitHub.com, HTTPS,
     log in with a web browser) and walk me through the browser step.
   - Check I can see it: `gh repo view ijdio/rasa`. "Could not resolve to a Repository" means I haven't accepted
     the invitation yet: tell me to open github.com/ijdio/rasa/invitations, accept, and say when I have. Then
     check again.
   - Clone it into my Dev folder (the one my system repo lives beside; ask me if you can't tell):
     `gh repo clone ijdio/rasa <Dev folder>/rasa`. If it's already there, `git -C <Dev folder>/rasa pull` instead.
   - Show me where it is and its README's first lines, and tell me that docs/device.md in it is the device's own
     guide.
4. Write the message I'll send. It must contain exactly:
   - my public key, the whole single line of id_ed25519_rasa.pub (starts with "ssh-ed25519");
   - my GitHub username;
   - whether Rasa will live on my Wi-Fi from now on, and its IP address if we found it.
   Put it in one code block I can copy. Say clearly that the private key (the file without .pub) never leaves
   this computer and must never be sent, pasted or committed anywhere.
5. Also open a pull request on ijdio/rasa that adds my public key as one new line to device/authorized_keys (keep
   the existing lines untouched), so the change is on record. Don't merge it; the person I send the message to
   will merge it and put the key on the device.
6. When I come back and say "access is set up", test it: `ssh rasa true`, then `ssh rasa uname -a`. A timeout means
   Rasa is asleep or its Wi-Fi is off: ask me to wake it and try once more, never in a loop. "Permission denied
   (publickey)" means the key isn't on the device yet. Don't change anything on the device in this prompt.
```

## You should end up with

- `~/.ssh/id_ed25519_rasa` and its `.pub`, used for Rasa only, and a `Host rasa` entry in your SSH config.
- The `ijdio/rasa` repo cloned into your Dev folder.
- One message, sent, with your public key, GitHub username and Rasa's address.
- An open pull request adding your key to `device/authorized_keys`.
- After the reply: `ssh rasa true` returns with no error.

## Notes for refining

- What the receiver does with the message: merge the pull request, then copy `device/authorized_keys` to
  `/mnt/us/rasa/ssh/authorized_keys` on Rasa from a computer that already has access. Rasa's own boot job puts it
  in place the next time it starts (or restart that job). The device's README in the rasa repo has the details.
- Without SSH, the same file can go over USB: Rasa shows up as a drive whose root is `/mnt/us`, so it's
  `rasa/ssh/authorized_keys` on that drive. Then restart the Kindle.
- If Rasa moves to a new Wi-Fi network, its IP changes. Only the `HostName` line needs updating.
