# Exercise 3: Building Python Application Images (CKAD Edition)

In the last lab, we customized an existing image. Now, we'll dive into the most common and important task for a developer: building a completely new image to run your own application. This is the core skill of "containerizing" an application.

### 🎯 Why This Matters for CKAD

Your primary role as a Kubernetes Application Developer is to package your application code into a container image. A well-crafted `Dockerfile` is the foundation of a stable, efficient, and secure Kubernetes deployment. In this lab, you'll learn the complete developer workflow: first running your app locally, and then packaging it for production using modern best practices like multi-stage builds.

---

### Step 1: Creating a Simple Python Flask Web Application

We need an application to containerize. We will create a very simple "Hello World" API using Flask, a popular Python web framework.

1.  **Create a project directory.**
    Start in a clean directory for your new application.
    ```bash
    mkdir my-python-app
    cd my-python-app
    ```

2.  **Create the application file: `app.py`**
    Create a new file named `app.py` with the following content. This code starts a Flask web server on port 8080.
    ```python
    from flask import Flask
    import os

    app = Flask(__name__)

    @app.route('/')
    def hello():
        # Get the container's hostname to show we are inside a container
        # When run locally, this will show the jump host's name.
        hostname = os.uname()[1]
        return f"Hello CKAD Student from host: {hostname}\n"

    if __name__ == '__main__':
        # Listen on all available network interfaces
        app.run(host='0.0.0.0', port=8080)
    ```

3.  **Create the dependency file: `requirements.txt`**
    This file tells Python's package manager, `pip`, what libraries our application needs. We are pinning both `Flask` and its key dependency `Werkzeug` to specific versions to ensure a stable, reproducible build.
    ```
    Flask==2.2.2
    Werkzeug==2.2.2
    ```

---

### Step 2: Running the Application Locally (The Developer Workflow)

Before containerizing an application, it's a critical best practice to ensure it runs correctly on your local system. We'll use a Python virtual environment (`venv`) to isolate our dependencies, just as you would in a real development project.

1.  **Create the virtual environment.**
    This command creates a `venv` directory containing a local copy of the Python interpreter and `pip`.
    ```bash
    python3 -m venv venv
    ```

2.  **Activate the virtual environment.**
    This modifies your shell's `PATH` to use the tools inside the `venv` directory. You'll notice your shell prompt changes to show you it's active.
    ```bash
    source venv/bin/activate
    ```
    Your prompt should now look something like `(venv) droot@ckadlab-stu01:~$`.

3.  **Install the dependencies.**
    Now that the venv is active, `pip` will install Flask *inside* the `venv` directory, not system-wide.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the application.**
    ```bash
    python3 app.py
    ```
    Your terminal will now be running the Flask server and will appear to be "stuck." This is expected! The server is actively listening for requests.

5.  **Test the running application.**
    You need to **open a second terminal window** and SSH into your same jump host. In this *new* terminal, run a `curl` command to test the server.
    ```bash
    # In your SECOND terminal window
    curl http://localhost:8080
    ```
    You should see the output: `Hello CKAD Student from host: ckadlab-stu01`. Success!

6.  **Stop the server.**
    Go back to your **first terminal** (the one running the server) and press `Ctrl+C` to stop it.

7.  **Deactivate the virtual environment.**
    ```bash
    deactivate
    ```
    Your shell prompt will return to normal.

---

### Step 3: Containerizing the App (The Professional Approach)

Now that we've proven the app works locally, we can package it into an efficient, production-ready image using a **multi-stage build**. This is the modern standard for creating small and secure images.

#### 3.1 Ignoring Unnecessary Files with `.dockerignore`

Before building, it's crucial to tell Docker which files and directories to ignore during the build process. This prevents unnecessary files (like your local virtual environment, temporary files, or Git history) from being copied into the Docker build context. Excluding these files can significantly reduce your image size and speed up build times.

1.  **Create a `.dockerignore` file** in your `my-python-app` directory (alongside `Dockerfile`, `app.py`, and `requirements.txt`).
    ```bash
    # In my-python-app directory
    nano .dockerignore
    ```
2.  **Add the following content** to the `.dockerignore` file:
    ```
    # Ignore Python virtual environments
    venv/
    .venv/
    
    # Ignore Python cache directories
    __pycache__/
    *.pyc
    *.pyo
    
    # Ignore editor/IDE files
    .vscode/
    .idea/
    
    # Ignore Git-related files
    .git/
    .gitignore
    
    # Ignore Docker-related files that are not part of the image content
    Dockerfile
    .dockerignore
    
    # Ignore any other temporary or local files
    *.log
    tmp/
    ```
    This file works similar to `.gitignore`, listing patterns for files and directories to exclude.

#### 3.2 Create the `Dockerfile`

Create the `Dockerfile` in the same `my-python-app` directory.

```dockerfile
# --- STAGE 1: The "Builder" Stage ---
# We use a full Python image to build our dependencies into a virtual environment.
FROM python:3.9-slim AS builder

# Set the working directory
WORKDIR /app
    
# Create and activate a virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy requirements and install dependencies INTO the virtual environment
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# --- STAGE 2: The "Final" Stage ---
# We start from a fresh, clean base image for our final product.
FROM python:3.9-slim

# Set the working directory
WORKDIR /app

# The most important step: copy ONLY the virtual environment with our installed
# dependencies from the 'builder' stage. This is our "compiled" application.
COPY --from=builder /opt/venv /opt/venv

# Copy the application code
COPY app.py .
    
# Add the virtual environment's bin to the path.
# Now, when we run 'python', it will use the one from our venv.
ENV PATH="/opt/venv/bin:$PATH"

# Expose the port and set the runtime command
EXPOSE 8080
CMD ["python", "app.py"]
```

#### 3.3 Build the final image.

```bash
docker build -t my-python-app:1.0 .
```

#### 3.4 Run your new containerized application.

```bash
docker run -d -p 8080:8080 --name my-final-py-app my-python-app:1.0
```

#### 3.5 Test it one last time.

```bash
curl http://localhost:8080
```
This time the output will be `Hello CKAD Student from host: <container_id>`, proving the application is now running inside its own isolated container.

#### 3.6 Clean up.

```bash
docker stop my-final-py-app
docker rm my-final-py-app
```

---

### 🔑 Key Takeaways for CKAD

* **Local First:** Always get your application running locally before you try to containerize it. A virtual environment (`venv`) is the standard tool for this.
* **`.dockerignore` is crucial:** Use it to prevent unnecessary files from being added to your build context, leading to smaller, faster, and more secure images.
* **`Dockerfile` is your source of truth:** Always, always, always use a `Dockerfile` to create your application images.
* **Master Multi-Stage Builds**: This is a critical skill for creating production-ready images that are small, fast, and secure.
* **This is the start of CI/CD:** In a real project, a CI/CD pipeline (like GitHub Actions or Jenkins) would automatically run `docker build` every time you push new code to your repository. This automated build process is fundamental to deploying applications on Kubernetes.

# END OF EXERCISE 3
``` 