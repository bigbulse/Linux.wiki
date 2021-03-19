## CentOs
Adding a CentOs machine to the domain! (assuming you've already configured network via nmtui)
1. On the CentOs Machine terminal, enter the following command:

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

2. After that is all set up, type this command to join the domain!

`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

IF THAT DOESN'T WORK TRY THIS:

`realm join -U your-domain-admin yourdomain.local`

Then check it with

`realm list`

3. Now you should be all set! To check, first log out. Then log back in via ssh on another machine using these credentials:

`name@domain.local@CentOs-machine-name`

4. After a successful log in, you can run `whoami` and `pwd` to double check

5. Add Domain Admins to Linux by navigating to the file `/etc/sudoers`, then add this line `%DomainName\\Domain\ Admins  ALL=(ALL) ALL `