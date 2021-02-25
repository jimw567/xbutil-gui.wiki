**Credit: http://www.linuxproblem.org/art_9.html**

This content of this wiki page comes from the web page above with minor modifications. 

# Your aim
You want to use Linux and OpenSSH to automate your tasks. Therefore you need an automatic login from host **A** / user **u** to Host B / user **u**. You don't want to enter any passwords, because you want to call ssh from a within a shell script.

# How to do it
First log in on **A** as user **u** and generate a pair of authentication keys. Do not enter a passphrase:

```
u@A:~> ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/u/.ssh/id_rsa): 
Created directory '/home/u/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/u/.ssh/id_rsa.
Your public key has been saved in /home/u/.ssh/id_rsa.pub.
The key fingerprint is:
3e:4f:05:79:3a:9f:96:7c:3b:ad:e9:58:37:bc:37:e4 a@A
```

Now use ssh to create a directory ~/.ssh as user **u** on **B**. (The directory may already exist, which is fine):

```
u@A:~> ssh B mkdir -p .ssh
u@B's password: 
```

Finally append u's new public key to B:.ssh/authorized_keys and enter a's password one last time:
```
u@A:~> cat .ssh/id_rsa.pub | ssh B 'cat >> .ssh/authorized_keys'
u@B's password: 
```

From now on you can log into B from A as a without password:
```
u@A:~> ssh B
```

**A note** from one of our readers: Depending on your version of SSH you might also have to do the following changes:

* Put the public key in .ssh/authorized_keys2
* Change the permissions of .ssh to 700
* Change the permissions of .ssh/authorized_keys2 to 640