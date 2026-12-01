---
title: Shell and Python Automation
description: Combine shell scripting and Python to automate system setup and file processing tasks
tags: [build, automation, shell, python, scripting]
---

## Learning Objectives

- Integrate multiple scripting languages for powerful automation
- Learn system package management via scripting
- Develop file processing and analysis skills using Python
- Implement proper script parameter handling
- Create maintainable and well-documented automation code

## Prerequisites

- Tasks 02 and 03
- Python 3 installed

## Requirements

You are required to write two interconnected scripts:

1. **Bash Script: `setup-environment.sh`**
   - Detect the operating system (Debian/Ubuntu, and RHEL-family systems such as RHEL, Rocky Linux, AlmaLinux, or Fedora)
   - Update package lists (`apt update`; `dnf` on RHEL-family systems, where `yum` is an alias for `dnf` on current releases)
   - Install required packages: `curl`, `wget`, `htop`, `vim`, `python3`, `python3-pip`
   - Create a project directory structure:
     ```
     automation/
     ├── data/
     ├── scripts/
     ├── logs/
     └── output/
     ```
   - Set appropriate permissions for each directory
   - Create a Python virtual environment (`venv`)
   - Log all operations with timestamps

2. **Python Script: `line_counter.py`**
   - Accept command-line arguments: input path, output format (text/CSV/JSON), verbosity level
   - Process text files and count: total lines, non-empty lines, comment lines, word count, character count
   - Handle multiple files if a directory is provided
   - Generate a detailed report in the specified format
   - Implement proper error handling
   - Include progress indicators for large files

3. **Integration**
   - The Bash script installs Python dependencies via pip
   - The Bash script copies `line_counter.py` to the `scripts/` directory
   - Add test files to `data/` for demonstration

## Automate and Verify

- **What can be automated?** Environment setup and file processing: that is the point of both scripts.
- **How do you verify the result?** Run `setup-environment.sh` twice and confirm the second run changes nothing and reports no errors (idempotency). Compare `line_counter.py` output with `wc` on the same files. Lint the shell script and test the Python script with sample files, including an empty file and a missing one.
- **What must stay under human control?** Package installation on machines that are not disposable. Generated setup scripts often assume one distribution or skip error handling: test failure paths, not only the happy path.

## Stretch Goals

- Add a configuration file for customizable settings
- Implement file type detection with specialized counting per language
- Add multithreading for processing multiple files concurrently
- Create a simple Flask web interface to view results

## Deliverables

- `setup-environment.sh` and `line_counter.py`
- Sample input files for testing
- Example output reports in text, CSV, and JSON formats
- Documentation covering usage, parameters, examples, and troubleshooting
- A short written answer to the Automate and Verify questions

## References

- [Bash Scripting Tutorial](https://linuxconfig.org/bash-scripting-tutorial-for-beginners)
- [Python Argparse Tutorial](https://docs.python.org/3/howto/argparse.html)
- [Python File I/O Documentation](https://docs.python.org/3/tutorial/inputoutput.html)
- [Working with Virtual Environments](https://docs.python.org/3/library/venv.html)
- [Linux Package Management Comparison](https://www.digitalocean.com/community/tutorials/package-management-basics-apt-yum-dnf-pkg)
- [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/index.html)

---

Once you complete this task you will know how to combine shell scripting and Python for real-world automation - a powerful combination that bridges system administration and application development.
