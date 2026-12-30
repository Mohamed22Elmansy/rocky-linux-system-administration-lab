# Rocky Linux System Administration Lab

A hands-on Linux System Administration project built using
Rocky Linux 9.8 running on VMware Workstation.

The project demonstrates practical skills in Linux system
assessment, user and group administration, file permissions,
Access Control Lists (ACLs), and network troubleshooting.

## Lab Environment

- Operating System: Rocky Linux 9.8
- Kernel: Linux 5.14
- Virtualization: VMware Workstation
- Architecture: x86_64
- CPU: 8 vCPUs
- Memory: 10 GB
- Storage: 30 GB virtual disk

## Project Objectives

- Inspect and document Linux system resources.
- Assess network connectivity and DNS resolution.
- Understand user and group management.
- Configure department-based directory permissions.
- Apply SetGID and Access Control Lists.
- Implement controlled shared directory access.
- Restrict access to system log files.
- Verify permissions through practical access tests.

## Project Structure

### 01 - System Assessment

- System information and resource assessment.
- CPU, memory, disk, and kernel inspection.
- Network connectivity verification.
- User and group membership documentation.
- Home directory permission assessment.

### 02 - Company Environment

A simulated company environment with two departments:

- IT Department
- Backup Department

Implemented configurations:

- Department-specific directory ownership.
- SetGID permissions for group inheritance.
- Shared directory with ACL-based access.
- Logs directory with restricted write permissions.
- Default ACL inheritance.
- Practical authorized and unauthorized access tests.

## Security and Permissions Design

| Directory | Group | Permissions | Access |
|---|---|---|---|
| IT | IT | 2770 | IT members |
| Backup | Backup | 2770 | Backup members |
| Shared | IT | 2770 + ACL | IT and Backup |
| Logs | IT | 2770 + ACL | IT full access, Backup read access |

## Verification Results

- Department access control: PASS
- Unauthorized department access: DENIED
- Cross-department shared file access: PASS
- SetGID group inheritance: PASS
- Default ACL inheritance: PASS
- Restricted log modification: PASS
- Gateway connectivity: PASS
- DNS resolution: PASS
- HTTPS connectivity: PASS

## Skills Demonstrated

- Rocky Linux Administration
- Linux User and Group Management
- File Permissions and Ownership
- Access Control Lists (ACL)
- SetGID
- Network Troubleshooting
- System Resource Assessment
- VMware Virtualization
- Linux Command Line

## Repository Notes

This repository contains sanitized lab documentation.
Personal account names and private network identifiers
have been replaced with demonstration values.

All configurations and access-control results are based
on practical lab exercises.

## Author

Mohamed Elmansy

Junior System Administrator | IT Infrastructure | Networking

GitHub: https://github.com/Mohamed22Elmansy

LinkedIn: https://www.linkedin.com/in/mohamed-elmansy-77235a1b9
