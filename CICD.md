##  **update.sh - Documentation and Guide**

### **1. Description**
The **update.sh** script is designed to automate version updates for an application managed by a remote API. It follows these steps:

1. Authenticates with the specified service by sending a username and password to the **login** endpoint.
2. Retrieves a JWT token from the response.
3. Uses that token to call the **update_version** endpoint, incrementing the specified version part (**MAJOR**, **MINOR**, or **PATCH**).
4. Outputs the new version if the update is successful.

This script makes it easy to manage and bump version numbers in your CI/CD pipelines or as part of a local development process.

---

### **2. Default Values**

- **DEFAULT_BASE_URL**: `http://localhost:8000`  
  The default URL of the API service. If you don’t provide a `--url` flag, the script will attempt to connect to this local address.

- **DEFAULT_USERNAME**: `admin`  
  The default username used for login. Adjust it if your service has different login credentials.

- **DEFAULT_PASSWORD**: `password`  
  The default password used for login. Change this to maintain security in a real environment.

- **DEFAULT_APP_ID**: `1`  
  The default application ID for which the version will be updated.

If you don’t supply overrides via flags, the script will use these default values.

---

### **3. Script Flags Explained**

1. **`--appid`**  
   - **Purpose**: Sets the application ID you want to update.  
   - **Default**: `1` (as per `DEFAULT_APP_ID`).

2. **`--version`**  
   - **Purpose**: **Required flag**. Defines which part of the version to update—`major`, `minor`, or `patch`.  
   - **Example**: `--version patch`  
   - **Note**: If `--version` is not provided, the script will exit with an error message.

3. **`--username`**  
   - **Purpose**: Specifies the username for login.  
   - **Default**: `admin` (as per `DEFAULT_USERNAME`).

4. **`--password`**  
   - **Purpose**: Specifies the password for login.  
   - **Default**: `password` (as per `DEFAULT_PASSWORD`).

5. **`--url`**  
   - **Purpose**: The base URL of your server or API endpoint.  
   - **Default**: `http://localhost:8000` (as per `DEFAULT_BASE_URL`).

---

### **4. Usage Example**

```bash
./update.sh --version patch --appid 10 --username myuser --password mypass --url http://myapi.example.com
```

## Integrating `update.sh` into Your CI/CD Pipeline

The `update.sh` script automates version updates by:
1. Authenticating with a remote API.
2. Retrieving a JWT token.
3. Incrementing the specified version part (`major`, `minor`, or `patch`).
4. Outputting the new version for confirmation.

Below are examples showing how to integrate `update.sh` into popular CI/CD platforms. Adjust the flags and environment variables as needed.

---

### 1. Prerequisites

- **curl** and **jq** must be installed in your CI environment.  
- Ensure `update.sh` is marked as executable (`chmod +x update.sh`).  
- Sensitive credentials (e.g., username, password, base URL) should be stored as **secrets** or protected variables.

---

### 2. GitHub Actions

Create or update a GitHub Actions workflow file (e.g., `.github/workflows/update-version.yml`):

```
name: Update Version

on:
  push:
    branches:
      - main

jobs:
  update-version:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Install dependencies
        run: sudo apt-get update && sudo apt-get install -y curl jq

      - name: Run update.sh
        run: |
          chmod +x update.sh
          ./update.sh --appid 1 \
                      --version patch \
                      --username ${{ secrets.USERNAME }} \
                      --password ${{ secrets.PASSWORD }} \
                      --url ${{ secrets.BASE_URL }}
```

### 3. Bitbucket Pipelines

Add the following to your `bitbucket-pipelines.yml`:

```
pipelines:
  default:
    - step:
        name: Update Version
        image: ubuntu
        script:
          - apt-get update && apt-get install -y curl jq
          - chmod +x update.sh
          - ./update.sh --appid 1 \
                        --version patch \
                        --username ${{ secrets.USERNAME }} \
                        --password ${{ secrets.PASSWORD }} \
                        --url ${{ secrets.BASE_URL }}
```

### 4. GitLab CI/CD

Include the following in your `.gitlab-ci.yml`:

```
stages:
  - update-version

update-version:
  stage: update-version
  image: ubuntu
  script:
    - apt-get update && apt-get install -y curl jq
    - chmod +x update.sh
    - ./update.sh --appid 1 \
                  --version patch \
                  --username ${{ secrets.USERNAME }} \
                  --password ${{ secrets.PASSWORD }} \
                  --url ${{ secrets.BASE_URL }}
```

### 5. Additional Tips

* Customize Flags: Adjust --appid and --version values depending on which application and version part you need to increment.
* Security: Keep credentials in CI/CD secrets (environment variables). Never commit them to version control.
* Error Handling: If the script fails, your pipeline step will fail, signaling an issue with the version update.
* Integration: Combine update.sh with other pipeline steps (e.g., building, testing, deploying) to maintain continuous version control.
That’s it! You have successfully integrated update.sh into your CI/CD process for automated version management.