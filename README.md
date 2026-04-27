# 🚀 Quick Start: How to Use This Library

This repository is the API contract for SquadUp. It generates the Java classes our services use to communicate.

## 1) Initial Setup

If you just cloned this repo for the first time, run:

```bash
mvn clean install
```

What this does:
- Generates Java code from `.proto` files
- Installs the artifact into your local Maven cache

## 2) Syncing with Your Partner

Whenever your partner pushes a change to a `.proto` file:

1. Pull the latest changes:
   ```bash
   git pull origin main
   ```
2. Re-install the classes:
   ```bash
   mvn clean install
   ```

> Crucial: If you skip this step, your Java code will not pick up the new contract changes.

## 3) Use It in Auth/Profile Service

In your other repositories (where business logic is implemented), add this dependency to `pom.xml`:

```xml
<dependency>
    <groupId>com.squadup</groupId>
    <artifactId>squadup-common-proto</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

## 4) Fix "Red Lines" in VS Code

If VS Code does not recognize gRPC classes even after `mvn install`:

1. Press `Ctrl + Shift + P`
2. Select `Java: Clean Java Language Server Workspace`
3. Click `Restart and Delete`

## 🛠️ Pro Workflow

1. Change the contract: edit `.proto` files in this repo
2. Build it:
   ```bash
   mvn clean install
   ```
3. Push it:
   ```bash
   git push
   ```
4. Notify your partner to run:
   ```bash
   git pull origin main
   mvn clean install
   ```
