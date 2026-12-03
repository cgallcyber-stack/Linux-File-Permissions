# Linux-File-Permissions
Linux security audit and file permission management using Bash, chmod, and least privilege.

# Linux File Permissions and Access Control

## Project Description

This project was completed as part of the Google Cybersecurity Professional Certificate. I simulated the responsibilities of a security professional responsible for managing file and directory permissions within an organization's research team.

My objective was to identify unauthorized permissions, restrict unnecessary access, and apply the principle of least privilege using Linux commands.

## Tools and Skills Used

- Linux
- Bash command line
- File and directory permissions
- Access control and authorization
- Security auditing
- Principle of least privilege

## 1. Checking File and Directory Permissions

I navigated to the projects directory and examined the permissions of all files and directories, including hidden files.

```bash
cd /home/researcher2/projects
ls -l
ls -la
```

The `ls -l` command displays detailed file information, including permissions, ownership, and file names. The `ls -la` command also displays hidden files.

## 2. Understanding Linux Permission Strings

An example of a Linux permission string is:

```
-rw-r-----
```

The 10-character string represents the file type and permissions.

- Character 1: File type
- Characters 2–4: User permissions
- Characters 5–7: Group permissions
- Characters 8–10: Other permissions

The permission symbols represent:

- r: Read
- w: Write
- x: Execute
- -: Permission not granted

In this example, the user has read and write permissions, the group has read-only permission, and other users have no permissions.

## 3. Changing File Permissions

The organization does not allow other users to have write access to its files.

I removed unauthorized write access from project_k.txt using:

```bash
chmod o-w project_k.txt
```

I also restricted group access to project_m.txt using:

```bash
chmod g-rw project_m.txt
```

These commands reduce the risk of unauthorized access and file modification.

## 4. Securing a Hidden File

The research team archived .project_x.txt. The file needed to remain readable by the user and group without allowing anyone to modify it.

```bash
chmod u-w,g-w,g+r .project_x.txt
```

The expected permissions after the change were:

```
-r--r-----
```

Hidden files in Linux begin with a period and can be displayed using the `ls -la` command.

## 5. Changing Directory Permissions

Only the researcher2 user was authorized to access the drafts directory and its contents.

I removed execute permission from the group using:

```bash
chmod g-x drafts
```

Execute permission on a directory allows users to traverse it and access its contents, subject to other permissions.

Removing this permission restricts unauthorized group access.

## 6. Verifying Permission Changes

I used the following command to review the updated permissions:

```bash
ls -la
```

This verification step helps ensure that the updated permissions align with the organization's authorization requirements.

## Summary

Through this project, I gained hands-on experience auditing and modifying Linux file and directory permissions. I identified unauthorized access, secured sensitive files, and restricted directory access using Linux commands.

This project strengthened my understanding of access control, authorization, and the principle of least privilege.

## Project Source

Google Cybersecurity Professional Certificate
Course 4: Tools of the Trade: Linux and SQL
Manage Authorization Lab
