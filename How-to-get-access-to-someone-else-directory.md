In case you want to get writing, reading, or executing permission to a directory owned by another user, you can either change the ownership or modify the Access Control Lists (ACLs). The latter is preferred. 

For getting access to a certain directory and all subdirectories just run:

```bash
sudo setfacl -R -m u:<username>:rwx <absolute path>
```

In case you only want to write into certain file:

```bash
sudo setfacl -m u:<username>:rw <filepath>
```