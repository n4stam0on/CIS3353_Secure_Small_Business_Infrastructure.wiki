Welcome to the CIS3353_Secure_Legal_Firm wiki!

# Network Security Lab - Vulnerable Environment

## Team Members
- Nastassja Monreal
- Nicholas Stringham
- Shaleigh Neely

## Overview 
This wiki documents the deployment of a vulnerable network environment, attack demonstrations, and future security improvements.

## Table of Contents
- [[Sprint Notes]]
- [[System Architecture]]
- [[Threat Demonstration]]
- [[Defense Implementation]]
- [[Cryptography Plan]]
- [[ Before vs. After Comparison]]
- [[ Security Analysis]]

## Project Summary

This project is meant to demonstrate the process of building a vulnerable network environment and progressively securing it using industry-standard security practices. This begins with an intentionally insecure configuration, exposing services such as **HTTP**, and evolves into a hardened environment through the implementation of **HTTPS** encryption, **SSH** key-based authentication, and firewall segmentation.

__Each phase of the project includes validation through scanning and packet analysis to confirm the effectiveness of the applied security controls. This structured approach highlights the importance of identifying vulnerabilities, implementing defenses, and verifying improvements.__

## Key Security Improvements 

- Replaced **HTTP** with **HTTPS** to encrypt data in transit
- Enforced **SSH** key-based authentication to prevent brute-force attacks
- Implemented firewall rules to enforce network segmentation
- Validated security controls using packet capture and vulnerability scanning