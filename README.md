
Part A: Understanding User

1. What is your current username?
   vboxuser

2. What is UID?
  User Identifier. It is a unique numeric ID assigned by the Linux operating system to every user account. Linux uses this number internally instead of the username to manage file ownership, process executions, and system permissions.

3. What is GID?
  Group Identifier. It is a unique numeric ID that represents a specific group in Linux. It is used to manage access control for a collection of users who share the same permissions for particular files or directories.

4. What information does /etc/passwd contain?
  It is a local text file that stores essential configuration details for all user accounts on the system. Each line represents a single user and contains 7 distinct fields separated by colons:
  
  1. Username (login name)
  2. Password placeholder (usually an 'x', meaning the actual password is encrypted in /etc/shadow)
  3. User ID (UID)
  4. Primary Group ID (GID)
  5. User Information/Description (Full name or room number)
  6. Home Directory path (e.g., /home/username)
  7. Default Login Shell (e.g., /bin/bash)

OUTPUT:
(./Screenshots/commands.png)


------------------------------------------------------------------------------
Part C: File Ownership Documentation


* Original Owner: 
  (ubuntu)
  
* New Owner: 
  student1
  
* Command Used: 
  sudo chown student1 report.txt
------------------------------------------------------------------------------
Part E: Permission Analysis

When analyzing absolute (numeric) permissions, remember the system breakdown:
* Read (r) = 4
* Write (w) = 2
* Execute (x) = 1
* Structure: [Owner][Group][Others]


1. PERMISSION: 755

* Owner Rights: 
  Read, Write, and Execute (rwx)
* Group Rights: 
  Read and Execute (r-x)
* Other User Rights: 
  Read and Execute (r-x)
* Real-world use case: 
  Public directories (like /var/www) or shared binary executable scripts where anyone can run or read them, but only the file owner can modify them.

2. PERMISSION: 644

* Owner Rights: 
  Read and Write (rw-)
* Group Rights: 
  Read Only (r--)
* Other User Rights: 
  Read Only (r--)
* Real-world use case: 
  Standard configuration files or web pages (e.g., index.html). It is safe for everyone on the system to view, but editing is strictly restricted to the owner.

3. PERMISSION: 777

* Owner Rights: 
  Read, Write, and Execute (rwx)
* Group Rights: 
  Read, Write, and Execute (rwx)
* Other User Rights: 
  Read, Write, and Execute (rwx)
* Real-world use case: 
  Highly unsafe and heavily restricted in production environments. It is occasionally used for local testing directories or public/shared temporary transfer folders.


4. PERMISSION: 600

* Owner Rights: 
  Read and Write (rw-)
* Group Rights: 
  No Access (---)
* Other User Rights: 
  No Access (---)
* Real-world use case: 
  Private sensitive documents such as SSH private keys (~/.ssh/id_rsa), personal application configurations, or private credential logs.


5. PERMISSION: 700

* Owner Rights: 
  Read, Write, and Execute (rwx)
* Group Rights: 
  No Access (---)
* Other User Rights: 
  No Access (---)
* Real-world use case: 
  Private user directories (like a user's isolated /home directory layout) or personal shell script automations that nobody else should run or see.


-------------------------------------------------------------------------------
Part F: Security Challenge


1. FILE: password_backup.txt

* Recommended Permission: 
  600 (or 400)
* Reason: 
  Contains highly sensitive access credentials. Only the file owner (or system root account) should be able to view or modify it.

2. FILE: public_notice.txt

* Recommended Permission: 
  644
* Reason: 
  Intended for broad public view. Everyone on the system needs read permissions (r), but editing must be strictly restricted to prevent unauthorized modifications.

3. FILE: system_log.txt

* Recommended Permission: 
  640
* Reason: 
  System logs are critical for security troubleshooting and audits. The owner (root) requires full access, an administrative group needs access to monitor it, but general unprivileged users should be completely blocked.

4. FILE: personal_notes.txt

* Recommended Permission: 
  600
* Reason: 
  Private personal files. No other users or groups on the system have a legitimate operational or technical need to read or alter this data.


------------------------------------------------------------------------------
Part G: Linux Security Research

1. Why are file permissions important?

File permissions dictate system security boundaries. They prevent unprivileged system processes or malicious actors from modifying core system files, altering applications, or accessing unauthorized personal records.

2. What happens if sensitive files are given 777 permissions?

Setting a file to 777 grants complete read, write, and execute authority to every single entity on the operating system. If a sensitive file is exposed this way, any local user or compromised service can view, corrupt, completely delete, or exploit the data.

3. What is the principle of Least Privilege?

The Principle of Least Privilege (PoLP) dictates that users, processes, and systems should only operate with the absolute minimum access levels necessary to complete their specific job functions. If a profile only needs to read a report, it should never be given write privileges.

4. Why do organizations restrict user access?

Organizations restrict access to enforce absolute accountability, defend internal assets from internal or external threats, maintain corporate compliance standards, and minimize the blast radius of potential accidental data damage or security leaks.