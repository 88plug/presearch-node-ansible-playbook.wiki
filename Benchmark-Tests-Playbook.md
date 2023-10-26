# Benchmark Tests Playbook Guide

This Ansible playbook is designed to run a series of benchmark tests on servers. It includes the following benchmarks:
- ServerBench
- Nench
- Bench.sh
- YABS (Yet Another Benchmark Script)

## Pre-requisites:

- An Ansible environment set up and configured.
- The target hosts should be running a Debian-based OS (as the playbook checks for this condition before installing packages).

## Execution Steps:

1. Clone this repository.
2. Update your inventory file or specify the target hosts.
3. Run the playbook using:
   ```bash
   ansible-playbook -i inventory_file_path Benchmark_Tests_Playbook.yml

