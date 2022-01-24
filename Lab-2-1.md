## Augment your vyos documentation to include how to change a password
`set system login user [username] authentication plaintext-password [new pass]` and then just commit and save it and you're done!
***

## How to turn on ssh and secure that ssh with rsa key based authentication.
SSH is and always will be a pain in my tush. `set service ssh` will turn ssh on, if it isn't already. Once done with that, you need to run `ssh-keygen` to create keys on the other machine. Once the keys are created, go back to the vyos machine and run `set system login user <username> authentication public-keys <identifier> key <key> ` where the identifier is just for you to remember and then key is the copy-pasted key from `/home/[user]/.ssh/id_rsa.pub`. After that, run the command `set system login user <username> authentication public-keys <identifier> type <type>` where the type is `ssh-rsa`. And boom, done with setting up the keys. After that, you just need to run `set service ssh disable-password-authentication` and you can SSH in without needing a password!

***

## Address how to log authpriv messages
authpriv is done by adding the `authpriv.* @[address]` to your rsyslog .conf file. For us, it was on our web01 server and was forwarding the logs to 172.16.50.5.
***


## Make sure to capture any difficulties or observations as reflections

I personally just struggle a lot with SSH and RSA key sharing, as it was dumped on me and no one ever took the time to explain it. Once I got that figured out tho, the rest of the lab was easy peasy. :)
