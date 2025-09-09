# Setup
1. Start the Terminal for the Linux Distro
2. Access Superuser `sudo su`
3. Create a ssh key utilizing the ed25519 algorithm, this is done by the command `ssh-keygen -t ed25519 -C "Add Email or other comment"` or `ssh-keygen -t rsa -b 4096 -C "Add Email or other comment`
4. Use default location for ssh keygen (press enter)
5. Use a passphrase for the sshkeygen, github does not allow empty passphrases for the sshkeygen.
6. Check if the SSH agent is running with the following command `eval "$(ssh-agent -s)"`
7. Add SSH private key to the ssh-agent with the following command `ssh-add /root/.ssh/[your ssh key]` you may need to type in your ssh key password.
8. 