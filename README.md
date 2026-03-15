# 🍯 Cowrie SSH Honeypot

A honeypot project deployed on Ubuntu Server using Cowrie to capture and analyze attacker behavior.

## 🛠️ Tools Used
- Cowrie v2.9.14
- Ubuntu Server
- Python 3.12
- iptables

## 🔧 Setup
- Deployed Cowrie SSH honeypot on Ubuntu Server VM (UTM/Apple Silicon)
- Configured port redirection: port 22 → Cowrie on port 2222
- Simulates a real SSH server with a fake shell environment

## 📋 What it captures
- All SSH login attempts (usernames & passwords tried)
- Every command typed by the attacker inside the fake shell
- File download attempts
- Session duration and attacker IP

## 📁 Log locations
- Human readable: `var/log/cowrie/cowrie.log`
- JSON format: `var/log/cowrie/cowrie.json`
