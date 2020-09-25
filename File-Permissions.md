### **Creating New Group**
>groupadd name

### **Adding Members to Groups**
>usermod -aG user
>>'a' stands for append and 'G' stands for group!

### **Group Permissions in a Directory**
Begin by adding the group to the specified directory 
>chmod group /directory

Now we can add permissions! 
First let's go over what everything means.
There are three permissions `r` `w` and `x`. These stand for `read`, `write/modify`, and `execute` respectively.
If you run the commands
>ls -l 

OR

>ls -ld

You may notice something that looks like: `drwxr-x---` or `-rwx------` or really any combination of `-` and permissions. 
This is a quick reference as to who has what permissions for that file or directory. 

These are broken up into three groups, listed in this order, `user` `groups` and `others`. **Note**: The `user` here is the file owner.
So for example, you'd read `drwxr-x---` as: Owner can read, write, and execute. The group can read and execute. Others (everyone else) have no access.
*The reason some start with `d` and others start with `-` specifies what you're working in. the `d` stands for directory. If it is not there, it is a file*

Next to this, you'll see something like `root` `root` or `user` `group`. These tell you who the owner is and what group is linked to this file or directory.
User, Group, and Other, like permissions, have their own abbreviations. These are: `u` for user, `g` for group, and `o` for other.
To give one of these a permission you'd use `+` to add or `-` to remove.

Example of use:
>chmod o-r /directory/

In this example, we use the `chmod` command to modify the permissions. Then we specify what we are doing: removing `read` from `others`. 

>chmod g+wr /directory/

Here, we are adding the permissions of `write` and `read` to the `group`.

### **Change File Ownership**
>chown user /directory/