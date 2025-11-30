# Exercise 1: Running Containers (CKAD Edition)

This exercise covers the fundamentals of running containers. As a future Kubernetes developer, mastering this local workflow is essential for testing and debugging your applications before you ever write a line of YAML.

### 🎯 Why This Matters for CKAD

In Kubernetes, you don't directly run containers; you define a desired state in a YAML file (a "Pod"), and Kubernetes runs the container for you. However, you will constantly use these Docker commands on your local machine to:
* Test a new version of your application's image.
* Debug a container that is failing in your cluster by running it locally with different settings.
* Understand the core concepts of images, ports, and logs, which map directly to Kubernetes objects.

---

### Step 1: Working with Container Images

Before we can run a container, we need an image. An image is a lightweight, standalone, executable package that includes everything needed to run a piece of software.

1.  **Check for existing images.**
    Let's see what images we have on our jump host.
    ```bash
    docker images
    ```
    On a fresh machine, this list will be empty.

2.  **Pulling a realistic image: NGINX**
    Instead of a bare OS like Ubuntu, let's pull a more practical image for a web developer: `nginx`. NGINX is a very popular web server. We will pull a specific version, which is a critical best practice in Kubernetes. **Never use the `latest` tag in production or in Kubernetes manifests**, as it can lead to unpredictable deployments.

    ```bash
    # Pull a specific version of the nginx image from Docker Hub
    docker pull nginx:1.25.5
    ```

3.  **Verifying the image.**
    Run `docker images` again. You should now see the `nginx` image listed.
    ```
    $ docker images
    REPOSITORY   TAG         IMAGE ID        CREATED         SIZE
    nginx        1.25.5      a29b0348a97c    2 weeks ago     188MB
    ```

---

### Step 2: Running and Inspecting Your First Web Server

The most common use case for a developer is to run a server and access it. Let's run our `nginx` container.

1.  **Run the container in detached mode and map a port.**
    This command will start the NGINX server in the background and connect port `8080` on our jump host to port `80` inside the container.

    * `-d`: Detached mode (runs in the background).
    * `-p 8080:80`: Publish port. Maps `HOST_PORT:CONTAINER_PORT`.
    * `--name my-webserver`: Gives our container a memorable name.

    ```bash
    docker run -d -p 8080:80 --name my-webserver nginx:1.25.5
    ```

2.  **Check the running container.**
    The `docker ps` command shows *only* running containers.
    ```bash
    $ docker ps
    CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                    NAMES
    a1b2c3d4e5f6   nginx:1.25.5   "/docker-entrypoint.…"   5 seconds ago   Up 4 seconds   0.0.0.0:8080->80/tcp   my-webserver
    ```
    **CKAD Connection:** A running container with a command is the direct equivalent of a Kubernetes `Pod`. The `STATUS` column is what Kubernetes uses to determine if your Pod is `Running`, `Completed`, or `CrashLoopBackOff`.

3.  **Inspect all containers (running and exited).**
    The `docker ps -a` command shows all containers, including those that have stopped or exited. This is useful for seeing containers from previous tests or if a container immediately crashed.

    ```bash
    docker ps -a
    ```

4.  **Verify the web server is working.**
    Since we mapped port 8080, we can now access the NGINX default page using `curl` from our jump host's terminal.

    ```bash
    curl http://localhost:8080
    ```
    You should see the "Welcome to nginx!" HTML output. This simple test proves your container is running and accessible.

5.  **Check the container's logs.**
    Just like in Kubernetes, you can view the logs produced by your container's main process.

    ```bash
    docker logs my-webserver
    ```
    You'll see the NGINX access logs, including your `curl` request.
    **CKAD Connection:** This is the direct equivalent of `kubectl logs <pod-name>`.

6.  **Get a shell inside the running container.**
    This is one of the most powerful debugging tools. You can "enter" the container to inspect its file system or running processes.

    ```bash
    docker exec -it my-webserver /bin/bash
    ```
    You are now `root` inside the container. You can look around:
    ```bash
    # Inside the container
    root@a1b2c3d4e5f6:/# ls /usr/share/nginx/html
    50x.html  index.html
    root@a1b2c3d4e5f6:/# ps aux
    USER       PID %CPU %MEM      VSZ    RSS TTY         STAT START     TIME COMMAND
    root         1  0.0  0.3    33924   7184 ?        Ss   14:30   0:00 nginx: master process nginx -g daemon off;
    nginx       31  0.0  0.2    34424   5012 ?        S    14:30   0:00 nginx: worker process
    ...
    root@a1b2c3d4e5f6:/# exit
    ```
    Type `exit` to leave the container's shell. The container itself remains running.
    **CKAD Connection:** This is the direct equivalent of `kubectl exec -it <pod-name> -- /bin/bash`.

---

### Step 3: Cleanup

Once you are done testing, you need to stop and remove your local containers.

1.  **Stop the container.**
    This sends a graceful shutdown signal to the process inside the container, allowing it to shut down cleanly.

    ```bash
    docker stop my-webserver
    ```

2.  **Remove the container.**
    A stopped container still exists on disk. `docker rm` permanently deletes it. You can't remove a container until it's stopped.

    ```bash
    docker rm my-webserver
    ```
    *Shortcut: `docker rm -f my-webserver` will forcefully stop and remove it in one command.*

3.  **Auto-cleanup with `--rm`**
    For quick tests, you can tell Docker to automatically delete the container as soon as it exits.

    ```bash
    # This container will run, print "Hello", then be immediately deleted.
    docker run --rm ubuntu:22.04 /bin/echo "This container cleans itself up"
    
    # Check `docker ps -a` - the container is already gone!
    docker ps -a
    ```

---

### 🔑 Key Takeaways for CKAD

* **Images are fundamental:** The `image:` field in your Pod manifest is the most important part. Always use specific version tags (e.g., `nginx:1.25.5`), not `latest`.
* **`docker run` = `Pod`:** Running a container locally is your first step before creating a Pod definition.
* **Port Mapping is crucial:** `docker run -p` is the local version of a Kubernetes `Service` and `containerPort`.
* **Debugging skills transfer directly:** `docker logs` is `kubectl logs`. `docker exec` is `kubectl exec`. Master them locally, and you'll be an effective Kubernetes troubleshooter.

# END OF EXERCISE 1 