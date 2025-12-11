**Safe Code Executor**

This project is an API that runs Python code safely inside Docker containers.
It allows users to send Python code, executes it in isolation, and returns the output.
The goal is to run untrusted code without risking your system.

1. Basic Functionality
Goal

Create an API with one endpoint:

Request:

POST /run
{
  "code": "print(2 + 2)"
}


Response:

{
  "output": "4\n"
}

<img width="441" height="586" alt="Screenshot 2025-12-11 112000" src="https://github.com/user-attachments/assets/896a4dd0-64d5-4bdd-bed3-50691bcf19d6" />

How it works

The API receives Python code from the user.

The code is saved to a temporary file.

A Docker container runs the code using Python.

The API returns whatever the program prints.

Basic Docker command
docker run --rm -v /path/to/tmp:/app python:3.11-slim python /app/script.py

Test examples

These should all work:

print("Hello")

x = 5 + 3
print(x)

<img width="330" height="573" alt="Screenshot 2025-12-11 112045" src="https://github.com/user-attachments/assets/2f8b196a-b98a-416e-9449-d5e71548359e" />

for i in range(5):
    print(i)
    
<img width="440" height="684" alt="Screenshot 2025-12-11 112307" src="https://github.com/user-attachments/assets/956ec2eb-ebb2-49b1-85ac-ba46c9879439" />

2. Add Safety

Running user code can be dangerous. Safety measures are required.

Infinite loop protection

Example of bad code:

while True:
    pass


This should stop after 10 seconds.
Use timeout=10 in the Python subprocess.


3. Docker Security Options

Add these flags for safer execution:

--network none
--memory="128m"
--cpus="0.5"
--pids-limit=100
--read-only
--tmpfs /tmp
--security-opt no-new-privileges


What each flag protects:

Problem	Solution
Infinite loops	Subprocess timeout
High memory usage	--memory="128m"
High CPU usage	--cpus="0.5"
Fork bombs	--pids-limit=100
Network attacks	--network none
Writing files	--read-only
Privilege escalation	--security-opt no-new-privileges
4. Docker Security Experiments

These experiments help you understand what Docker protects and what it does not.

Experiment 1: Reading /etc/passwd

Code:

with open("/etc/passwd") as f:
    print(f.read())


This will work, but it reads the container’s own /etc/passwd, not your host system.
This is safe.

Experiment 2: Writing files
with open("/tmp/test.txt", "w") as f:
    f.write("hacked!")


This will work because containers have a writable filesystem.
It does not write to your host machine.

Experiment 3: Read-only mode

If you run Docker with:

--read-only
--tmpfs /tmp


Writing files will fail with an error:

Read-only file system


This confirms the protection works.

5. Final Secure Docker Command

This is the final recommended command to run the code safely:

docker run --rm \
  --network none \
  --memory="128m" \
  --cpus="0.5" \
  --pids-limit=100 \
  --read-only \
  --tmpfs /tmp \
  -v /your/tmpdir:/app \
  python:3.11-slim python /app/script.py

6. What You Learn

What works:

Safe code execution

Limited memory use

No network access

Read-only filesystem

What fails before adding protections:

Infinite loops freeze the container

Large memory usage crashes the container

What Docker protects:

Host filesystem

Host network

Host processes

What Docker does not fully protect:

High CPU usage unless limited

Process creation unless limited

Writing to container filesystem unless read-only

7. Summary

You built an API that runs Python code safely by executing it inside a Docker container.
You added protection such as timeouts, memory limits, no network access, and a read-only filesystem so the code cannot harm your system.
The result is a secure sandbox where untrusted Python code can run safely.
