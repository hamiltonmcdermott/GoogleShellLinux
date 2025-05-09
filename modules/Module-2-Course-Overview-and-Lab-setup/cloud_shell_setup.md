# Getting Started with Google Cloud Shell

## What is Google Cloud Shell?

[//]: # (Insert Image: Screenshot of Google Cloud Shell Landing Page)
![Google Cloud Shell Landing Page](PLACEHOLDER_IMAGE_1)

**Google Cloud Shell** is a free, browser-based terminal environment provided by Google. It lets you access and run a full-featured Linux command line directly from your web browser—no installation or setup is required beyond a Google account.

### Why Are We Using Google Cloud Shell?

- **Consistency:** Every student gets the same secure Linux environment, ensuring our exercises yield identical results.
- **No Installation Required:** You don’t need to install Linux or any special software on your computer. Everything runs in the cloud, right from your browser.
- **Accessibility:** You can access your files and terminal from anywhere, on any device, just by logging in with your Google/gmail account.
- **Pre-installed Tools:** Common Linux utilities, editors, and compilers are already set up—perfect for your cybersecurity and Linux practices.

---

## Step 1: Register for Google Cloud Shell

Before you use Cloud Shell, you’ll need an active Google Account (Gmail). If you already have Gmail, you can skip to Step 2.

1. **Sign Up for a Google Account**
    - Visit: [https://accounts.google.com/signup](https://accounts.google.com/signup)
    - Fill in your name, create a Gmail address, set a password, and follow the prompts to complete registration.
    - If you are already logged in to Gmail, you can use your existing account.

[//]: # (Insert Image: Google Account Signup Page)
![Google Account Signup Page](PLACEHOLDER_IMAGE_2)

---

## Step 2: Access Google Cloud Shell

1. **Go to the Google Cloud Shell URL:**
    - Visit [https://shell.cloud.google.com/](https://shell.cloud.google.com/)
2. **Sign In with Google:**
    - If prompted, log in with your Gmail account and password.
    
[//]: # (Insert Image: Google Cloud Shell Login Prompt)
![Google Cloud Shell Login Prompt](PLACEHOLDER_IMAGE_3)

3. **First-Time Use:**
    - The first time you access Cloud Shell, you may be introduced to a short welcome screen or terms of service. Review and accept the terms to proceed.

---

## Step 3: Launch and Use the Terminal

1. **Launching the Shell:**
    - After logging in, it may take several seconds for your Cloud Shell environment to initialize.
    - When ready, you will see a split-screen: the top shows your project info, the bottom is a terminal/command line window.

[//]: # (Insert Image: Google Cloud Shell Interface)
![Google Cloud Shell Interface](PLACEHOLDER_IMAGE_4)

2. **Verify Your Terminal:**
    - Ensure you see a prompt ending with a dollar sign (`$`). This signifies you're in a terminal session.
    - You can confirm you are in a Linux shell by typing:

      ```sh
      whoami
      ```
      - You should see your Google-linked username.

    - Optionally, check your home directory:

      ```sh
      pwd
      ```
      - It should show a path like `/home/{your-username}`.

---

