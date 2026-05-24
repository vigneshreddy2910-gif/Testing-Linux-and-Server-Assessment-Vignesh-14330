# Linux & DevOps Assignment using WSL Ubuntu
(Note: Haven't pushed the files into git but only using readme for the purpose of doing the documentation)
---

# Question 1: Set Up Your DevOps Project Structure

## Objective

Create a complete Linux project directory structure, configure file permissions, and manage ownership using Linux commands.

---

# Task 1.1 — Create Directory Structure

## Requirement

Create the directory `/home/ec2-user/webapp/` with the following subdirectories:

- scripts/
- logs/
- config/

using a single `mkdir -p` command.

---

## Command Used

```bash
sudo mkdir -p /home/ec2-user/webapp/scripts \
/home/ec2-user/webapp/logs \
/home/ec2-user/webapp/config
```

---

## Explanation

- `mkdir` → creates directories
- `-p` → creates parent directories if they do not exist
- Multiple paths can be created in a single command

---

## Result Screenshot

### Project Structure Created
<img width="975" height="457" alt="image" src="https://github.com/user-attachments/assets/4f55daf7-fd0f-47bc-9ef6-9eeb164adc98" />


---

# Task 1.2 — Create Configuration File

## Requirement

Create `app.conf` inside the config directory using `cat >` and add:

```text
APP_NAME=WebApp
PORT=8080
```

---

## Command Used

```bash
sudo tee /home/ec2-user/webapp/config/app.conf
```

---

## File Content

```text
APP_NAME=WebApp
PORT=8080
```

---

## Explanation

- `tee` writes content into the file
- `Ctrl + D` saves the file
- The configuration file stores application settings
(couldn't use cat > , so instead used sudo bash)
---

## Result Screenshot

<img width="975" height="166" alt="image" src="https://github.com/user-attachments/assets/7ee231e0-b780-4287-85ad-4efb6e3d90ef" />


---

# Task 1.3 — Create Empty Log File

## Requirement

Create an empty file named `app.log` inside the logs directory.

---

## Commands Used

```bash
touch /home/ec2-user/webapp/logs/app.log

ls -l /home/ec2-user/webapp/logs/app.log
```

---

## Explanation

- `touch` creates an empty file
- `ls -l` verifies file size and permissions
- Size `0` confirms the file is empty

---

## Result Screenshot
<img width="975" height="180" alt="image" src="https://github.com/user-attachments/assets/d788ce3f-25ac-4459-846d-f2539c35fa00" />


---

# Task 1.4 — Set File Permissions

## Requirement

- Set permission `755` for scripts directory
- Set permission `644` for app.conf

---

## Commands Used

```bash
chmod 755 /home/ec2-user/webapp/scripts

chmod 644 /home/ec2-user/webapp/config/app.conf
```

---

## Permission Explanation

### chmod 755

```text
rwxr-xr-x
```

| User Type | Permissions |
|---|---|
| Owner | Read, Write, Execute |
| Group | Read, Execute |
| Others | Read, Execute |

Meaning:
- Owner has full access
- Others can view and enter the directory but cannot modify it

---

### chmod 644

```text
rw-r--r--
```

| User Type | Permissions |
|---|---|
| Owner | Read, Write |
| Group | Read Only |
| Others | Read Only |

Meaning:
- Only the owner can edit the file
- Everyone else can only read it

---

## Result Screenshot

<img width="975" height="180" alt="image" src="https://github.com/user-attachments/assets/3b7df750-dfb5-4785-a00d-0bf8835a0ca8" />

---
<img width="975" height="231" alt="image" src="https://github.com/user-attachments/assets/d00b8c97-85b6-4dfd-9bb3-a69c20464d95" />

---

# Task 1.5 — Change Ownership

## Requirement

Change ownership of the entire `webapp/` directory to:

```text
root:root
```

---

## Commands Used

```bash
sudo chown -R root:root /home/ec2-user/webapp/

ls -lR /home/ec2-user/webapp/
```

---

## Explanation

- `chown` changes ownership
- `-R` applies changes recursively
- `root:root` sets owner and group to root

---

## Final Expected Structure

```text
webapp/
├── scripts/
├── logs/
│   └── app.log
└── config/
    └── app.conf
```

---

## Result Screenshot

<img width="975" height="556" alt="image" src="https://github.com/user-attachments/assets/02ac1383-1e26-4d59-9cbb-b7881473d36d" />


---

# Question 2: Write an Interactive Log Script

## Objective

Create a bash script that:
- accepts user input,
- reads configuration values,
- and appends timestamped login entries into a log file.

---

# Task 2.1 — Create Bash Script

## Requirement

Create `log_user.sh` using `vim`.

---

## Commands Used

```bash
cd /home/ec2-user/webapp/scripts/

sudo vim log_user.sh
```

---

## Script Content

```bash
#!/bin/bash

read -p "Enter your name: " username

cat /home/ec2-user/webapp/config/app.conf

echo "Login: $username Date: $(date)" >> /home/ec2-user/webapp/logs/app.log

cat /home/ec2-user/webapp/logs/app.log
```

---

## Explanation

### Script Functionality

| Command | Purpose |
|---|---|
| `#!/bin/bash` | Defines bash shell |
| `read -p` | Takes user input |
| `cat` | Displays config file |
| `echo >>` | Appends log entry |
| `date` | Adds timestamp |

---

## Result Screenshot

<img width="975" height="288" alt="image" src="https://github.com/user-attachments/assets/24e07d08-5ebd-4339-b229-d00d0281e351" />


---

# Task 2.2 — Give Execute Permission

## Requirement

Make the script executable.

---

## Command Used

```bash
sudo chmod +x log_user.sh
```

---

## Explanation

`+x` adds execute permission to the file.

---

## Result Screenshot

<img width="975" height="345" alt="image" src="https://github.com/user-attachments/assets/ca1aaa6f-cba6-4ded-8e3d-3e6deaa931f3" />


---

# Task 2.3 — Execute Script Multiple Times

## Requirement

Run the script using different usernames.

Examples:
- Chathur
- Nikhil
- Venkat

---

## Commands Used

```bash
./log_user.sh
```

---

## Explanation

Each execution:
1. asks for username,
2. displays configuration file,
3. appends timestamped log entry,
4. displays complete log file.

---

## Result Screenshots

### First Execution

<img width="975" height="495" alt="image" src="https://github.com/user-attachments/assets/b61622f4-5327-407f-b395-eb136843b011" />

---

# Task 2.4 — Verify Log File

## Command Used

```bash
cat /home/ec2-user/webapp/logs/app.log
```

---

## Explanation

The log file now contains multiple login entries with timestamps.

---

## Result Screenshot

<img width="975" height="80" alt="image" src="https://github.com/user-attachments/assets/759e578b-b025-4d79-9411-3e3ae46008b7" />


---

# Question 3: User Management and File Permission Control

## Objective

Create Linux users and groups to control access permissions for `log_user.sh`.

---

# Task 3.1 — Create Group

## Requirement

Create a group named `writers`.

---

## Command Used

```bash
sudo groupadd writers
```

---

## Explanation

The `writers` group will be given write access to the script.

---

# Task 3.2 — Create Users

## Requirement

Create 4 users with home directories.

---

## Commands Used

```bash
sudo useradd -m manager
sudo useradd -m teamlead
sudo useradd -m rookie1
sudo useradd -m rookie2
```

---

## Explanation

- `useradd` creates users
- `-m` creates home directories automatically

---

# Task 3.3 — Add Users to Writers Group

## Commands Used

```bash
sudo usermod -aG writers manager

sudo usermod -aG writers teamlead
```
## Result Screenshot

<img width="624" height="99" alt="image" src="https://github.com/user-attachments/assets/d1c8e7eb-6090-4da1-ad88-520086e32aba" />

---

## Explanation

- `usermod -aG` appends users into groups
- manager and teamlead receive write permissions

---

# Task 3.4 — Change Group Ownership

## Command Used

```bash
sudo chown root:writers \
/home/ec2-user/webapp/scripts/log_user.sh
```

---

## Explanation

- Owner remains `root`
- Group becomes `writers`

---

# Task 3.5 — Set Permission 664

## Command Used

```bash
sudo chmod 664 \
/home/ec2-user/webapp/scripts/log_user.sh
```

---

## Permission Layout

```text
664 = rw-rw-r--
```

| User Type | Permissions |
|---|---|
| Owner | Read, Write |
| Group | Read, Write |
| Others | Read Only |

---

## Verification Command

```bash
ls -l /home/ec2-user/webapp/scripts/log_user.sh
```

---

## Explanation

- `writers` group users can edit the file
- other users can only read it

---

## Result Screenshot

<img width="975" height="68" alt="image" src="https://github.com/user-attachments/assets/424ab37f-94d2-42b2-b690-9e7057ee1b04" />


---

# Task 3.6 — Test User Access

## Write Access Test

```bash
su - devuser1

echo "# test entry" >> /home/ec2-user/webapp/scripts/log_user.sh
```

Expected:
- Command works successfully

---
## Result Screenshot
<img width="624" height="137" alt="image" src="https://github.com/user-attachments/assets/7b919b3f-f558-45e7-b036-cf6da228b571" />



## Read-Only Access Test

```bash
su - devuser3

cat /home/ec2-user/webapp/scripts/log_user.sh

echo "test" >> /home/ec2-user/webapp/scripts/log_user.sh
```

Expected:
- Read works
- Write shows `Permission denied`

---

## Result Screenshot

<img width="975" height="440" alt="image" src="https://github.com/user-attachments/assets/5f1295c9-7ace-47fd-891e-de6479fca5c1" />


---

# Conclusion

This assignment demonstrated practical Linux administration skills including:

- Linux directory management
- File creation
- File permissions using chmod
- Ownership management using chown
- Bash scripting
- User and group management
- Access control using Linux permissions
- Log file handling
- Script automation

The assignment was completed successfully using WSL Ubuntu on Windows.
