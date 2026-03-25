# curl Test Cases

This document provides a set of `curl` commands to verify the routing and traffic extension logic for both `digital` and `b2b` tenants.

## Prerequisites

Ensure you have the External IP of the Internal Load Balancer. In this showcase, the IP is **`10.15.14.4`**.

## Digital Tenant (`digital.example.com`)

### 1. Match specific HTTP header (`x-user-tier: premium`)

```bash
curl -i -H "Host: digital.example.com" -H "x-user-tier: premium" "http://10.15.14.4/" -vvv
```
**Expected Outcome**: Look for the header **`x-matched-rule: rule-1-premium`** in the response.

### 2. Match specific query parameter (`env=canary`)

```bash
curl -i -H "Host: digital.example.com" "http://10.15.14.4/?env=canary" -vvv
```
**Expected Outcome**: Look for the header **`x-matched-rule: rule-2-canary`** in the response.

### 3. Match specific path prefixes (`/api`, `/v1`, `/v2`)

```bash
curl -i -H "Host: digital.example.com" "http://10.15.14.4/api" -vvv
```
**Expected Outcome**: Look for the header **`x-matched-rule: rule-3-prefixes`** in the response.


---

## B2B Tenant (`b2b.example.com`)

### 1. Match specific HTTP header (`x-user-tier: premium`)

```bash
curl -i -H "Host: b2b.example.com" -H "x-user-tier: premium" "http://10.15.14.4/" -vvv
```
**Expected Outcome**: Look for the header **`x-matched-rule: rule-1-premium-b2b`** in the response.

### 2. Match specific query parameter (`env=canary`)

```bash
curl -i -H "Host: b2b.example.com" "http://10.15.14.4/?env=canary" -vvv
```
**Expected Outcome**: Look for the header **`x-matched-rule: rule-2-canary-b2b`** in the response.

### 3. Match specific path prefixes (`/api`, `/v1`, `/v2`)

```bash
curl -i -H "Host: b2b.example.com" "http://10.15.14.4/api" -vvv
```
**Expected Outcome**: Look for the header **`x-matched-rule: rule-3-prefixes-b2b`** in the response.
