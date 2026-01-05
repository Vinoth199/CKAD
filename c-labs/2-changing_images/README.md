# Exercise 2: Creating Custom Images 

In the last exercise, we used a pre-built `nginx` image. But what if you need to add your own tools, files, or application code to an image? In this lab, we'll learn how to create custom images.

### 🎯 Why This Matters for CKAD

As a developer, you will **always** be working with custom images. Your primary job is to package your application code (e.g., a Python, Node.js, or Java app) into an image that Kubernetes can run.

There are two ways to create an image: the manual way (`docker commit`) and the automated, declarative way (`docker build` with a `Dockerfile`). For CKAD and any professional environment, **you must use a Dockerfile.**

---

### Step 1: The "Manual" Way - `docker commit` (And Why We Don't Use It)

It is technically possible to start a container, manually change it, and then save that container's state as a new image. This is done with the `docker commit` command.

Let's imagine we did the following:
1. Ran `docker run -it ubuntu /bin/bash`.
2. Inside the container, we ran `apt-get update` and `apt-get install -y iputils-ping`.
3. We exited the container.
4. We could then run `docker commit <container-id> my-ubuntu-with-ping` to save it.

While this works, it's a **major anti-pattern**.

> **CKAD Best Practice: Avoid `docker commit`**
>
> Using `docker commit` is like editing a running server by hand instead of using a configuration script.
> * **It's not reproducible:** What if you need to make the same image again in 6 months? You'd have to remember every command you typed.
> * **It's not version controlled:** The steps to create the image are not saved in Git. No one on your team can review the changes.
> * **It's not auditable:** You create "mystery meat" images where no one is sure exactly what's inside.
>
> In the world of Kubernetes, everything should be **declarative** and **reproducible**. That's why we use Dockerfiles.

---

### Step 2: The "Declarative" Way - Building with a Dockerfile (Original)

A `Dockerfile` is a simple text file that contains the step-by-step instructions for building a container image. It is your recipe. Let's create a custom `nginx` image that includes the `ping` utility, a common tool for testing network connectivity.

1. **Create a project directory.**
   Every image build should start in its own clean directory.

   ```bash
   mkdir my-nginx-image
   cd my-nginx-image
   ```

2. **Create the `Dockerfile`.**
   Open a text editor (like `nano` or `vi`) and create a new file named `Dockerfile` (capital `D`, no extension) with the following content.

   ```dockerfile
   # Start from a known base image
   FROM nginx:1.25.5
   
   # Add a label to identify the image maintainer
   LABEL maintainer="Your Name <your.email@example.com>"
   
   # Use RUN to execute commands during the build process
   # First, update the package lists
   RUN apt-get update
   
   # Then, install ping. The '-y' flag auto-confirms the installation.
   RUN apt-get install -y iputils-ping
   ```

   * **`FROM`**: Specifies the base image to build upon. Every `Dockerfile` must start with `FROM`.

   * **`LABEL`**: Adds metadata to your image, like who created it.

   * **`RUN`**: Executes a command inside the image during the build process. Each `RUN` command creates a new layer in the image.

3. **Build the image.**
   The `docker build` command reads the `Dockerfile` in the current directory (`.`) and creates an image.

   * `-t`: Tag. This gives your image a name and version in the format `name:tag`.

   ```bash
   # The '.' at the end tells Docker to use the current directory as the build context
   docker build -t my-custom-nginx:1.0 .
   ```

   You will see Docker execute each step from your `Dockerfile`.

4. **Verify your new image.**
   Check the `docker images` list. You should see your new image at the top.

   ```
   $ docker images
   REPOSITORY          TAG         IMAGE ID        CREATED              SIZE
   my-custom-nginx     1.0         a7b8c9d0e1f2    15 seconds ago       220MB
   nginx               1.25.5      a29b0348a97c    2 weeks ago          188MB
   ```

   Notice the size is slightly larger because we added `ping`.

---

### Step 3: Run and Test Your Custom Image

Let's verify that our change worked.

1. **Run the custom image.**

   ```bash
   docker run -d --name my-test-server my-custom-nginx:1.0
   ```

2. **Exec into the container and test for `ping`.**

   ```bash
   docker exec -it my-test-server /bin/bash
   ```

   Once inside the container's shell, try to use `ping`.

   ```bash
   # Inside the container
   root@f1e2d3c4b5a6:/# which ping
   /usr/bin/ping
   
   root@f1e2d3c4b5a6:/# ping -V

   root@f1e2d3c4b5a6:/# ping -c4 www.google.com
   
   root@f1e2d3c4b5a6:/# exit
   ```

   Success! The `ping` command is now part of our image.

3. **Clean up.**

   ```bash
   docker stop my-test-server
   docker rm my-test-server
   ```

---

### Step 4: Building with an Optimized Dockerfile and Comparing Sizes

A key best practice in Docker is to minimize image size for faster downloads and better efficiency in Kubernetes. Combining `RUN` commands and cleaning up temporary files helps significantly.

1. **Modify the `Dockerfile` for optimization.**
   Open the `Dockerfile` in your `my-nginx-image` directory again and replace its content with the following:

   ```dockerfile
   # Start from a known base image
   FROM nginx:1.25.5
   
   # Add a label to identify the image maintainer
   LABEL maintainer="Your Name <your.email@example.com>"
   
   # Use RUN to execute commands during the build process
   # Combine update, install, and cleanup into a single RUN command
   # '--no-install-recommends' helps keep image size down by avoiding non-essential packages
   RUN apt-get update && \
       apt-get install -y --no-install-recommends iputils-ping && \
       rm -rf /var/lib/apt/lists/*
   ```

   * **Combined `RUN`**: Groups `apt-get update`, `apt-get install`, and cleanup steps into one command. This creates a single layer, rather than multiple, which helps reduce the final image size due to Docker's layer caching mechanism.

   * **`--no-install-recommends`**: Instructs `apt-get` to only install essential dependencies, skipping recommended packages that might not be strictly necessary, further reducing image size.

   * **`rm -rf /var/lib/apt/lists/*`**: Cleans up the `apt` cache immediately after installation. This ensures that the downloaded package lists are not included in the final image layer, which would unnecessarily increase its size.

2. **Build the optimized image.**
   Give it a new tag so you can compare it with the previous version.

   ```bash
   docker build -t my-custom-nginx:2.0-optimized .
   ```

3. **Compare image sizes.**
   Now, check your images. You should observe that the `2.0-optimized` version is smaller than the `1.0` version, even though it contains the same `ping` utility.

   ```
   $ docker images
   REPOSITORY          TAG               IMAGE ID        CREATED          SIZE
   my-custom-nginx     2.0-optimized     b9c0d1e2f3g4    5 seconds ago    ~200MB  <-- This should be smaller!
   my-custom-nginx     1.0               a7b8c9d0e1f2    10 minutes ago   220MB
   nginx               1.25.5            a29b0348a97c    2 weeks ago      188MB
   ```

   *(Note: Actual `IMAGE ID` and `CREATED` time will vary.)*

---

### 🔑 Key Takeaways for CKAD

* **`Dockerfile` is your source of truth:** Always, always, always use a `Dockerfile` to create your application images. It should be committed to your Git repository right alongside your application code.

* **Reproducibility is king:** Anyone on your team can now run `docker build` and get the exact same image.

* **Image Optimization Matters:** Smaller images pull faster, consume less storage, and are more efficient in a Kubernetes cluster. Always strive to optimize your Dockerfiles by combining `RUN` commands and cleaning up intermediate artifacts.

* **This is the start of CI/CD:** In a real project, a CI/CD pipeline (like GitHub Actions or Jenkins) would automatically run `docker build` every time you push new code to your repository. This automated build process is fundamental to deploying applications on Kubernetes.

# END OF EXERCISE 2
``` 
