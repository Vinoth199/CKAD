# Exercise 5: Managing Data with Volumes (CKAD Edition)

By default, containers are designed to be stateless and ephemeral. This means any data written inside a container's filesystem will be lost when the container stops, restarts, or is removed. For real-world applications (like databases, logging services, or apps that store user uploads), this is a significant problem.

### 🎯 Why This Matters for CKAD

In Kubernetes, the concept of data persistence is crucial. You'll work extensively with `PersistentVolumes` (PVs) and `PersistentVolumeClaims` (PVCs) to ensure your application data survives container restarts and node failures. Understanding Docker's volume mechanisms is the foundational step to grasping Kubernetes storage:
* Docker **bind mounts** conceptually map to Kubernetes `hostPath` volumes.
* Docker **named volumes** conceptually map to Kubernetes `PersistentVolumes` and `PersistentVolumeClaims`.

Mastering Docker volumes locally will directly translate to effectively managing stateful applications in your Kubernetes clusters.

---

### Step 1: The Problem - Ephemeral Container Data

Let's demonstrate the ephemeral nature of container filesystems.

1.  **Run a temporary container and create a file.**
    We'll run an Ubuntu container, create a simple file, and then exit.
    ```bash
    # Run a container, create a file, and then exit
    docker run --name temp-data-test ubuntu:22.04 /bin/bash -c "mkdir /data && echo 'My temporary data' > /data/temp_file.txt && ls -l /data && exit"
    ```
    You should see `temp_file.txt` listed, confirming its creation *inside* the container.

2.  **Verify the container has exited.**
    ```bash
    docker ps -a
    ```
    You'll see `temp-data-test` listed with a `Exited` status.

3.  **Try to access the file in a new container.**
    If we run *another* container from the *same* image, will the file still be there? No.
    ```bash
    docker run --name temp-data-verify ubuntu:22.04 /bin/bash -c "ls -l /data"
    ```
    You will likely get an error like `ls: cannot access '/data': No such file or directory` or an empty output, confirming the previous data is gone.

4.  **Clean up temporary containers.**
    ```bash
    docker rm temp-data-test temp-data-verify
    ```

---

### Step 2: Solution 1 - Bind Mounts (Host-Controlled Data Persistence)

Bind mounts allow you to mount a file or directory from the host machine directly into a container. This means the data lives on the host and persists even if the container is removed.

1.  **Create a directory on your jump host.**
    This directory will store the data that your container will access.
    ```bash
    mkdir -p ~/my-app-data
    echo "Initial content from host" > ~/my-app-data/status.txt
    ```

2.  **Run a container with a bind mount.**
    We'll mount `~/my-app-data` from the host to `/app/data` inside the container.
    * `-v ~/my-app-data:/app/data`: The bind mount specification. `HOST_PATH:CONTAINER_PATH`.

    ```bash
    docker run -d -p 8080:80 --name nginx-with-bind-mount \
      -v ~/my-app-data:/usr/share/nginx/html/data \
      nginx:1.25.5
    ```
    *(Note: We are mounting to `/usr/share/nginx/html/data` within the NGINX container so you can see it via the web server.)*

3.  **Verify host data is accessible inside the container.**
    Access the file via `curl` through the NGINX web server.
    ```bash
    curl http://localhost:8080/data/status.txt
    ```
    You should see "Initial content from host".

4.  **Modify data from *inside* the container.**
    Let's `exec` into the container and change the file.
    ```bash
    docker exec -it nginx-with-bind-mount /bin/bash
    ```
    Once inside the container:
    ```bash
    # Inside the container
    root@<container_id>:/# echo "Modified content from inside container" > /usr/share/nginx/html/data/status.txt
    root@<container_id>:/# cat /usr/share/nginx/html/data/status.txt
    root@<container_id>:/# exit
    ```

5.  **Verify changes on the host.**
    Back on your jump host, check the file content.
    ```bash
    cat ~/my-app-data/status.txt
    ```
    You should see "Modified content from inside container". This proves changes are synchronized.

6.  **Clean up the container (data persists on host).**
    ```bash
    docker stop nginx-with-bind-mount
    docker rm nginx-with-bind-mount
    ```
    Now, check `~/my-app-data/status.txt` again. The data is still there because it was never stored *inside* the container's volatile layer.

> **CKAD Connection: `hostPath` Volumes**
>
> Bind mounts are the local equivalent of Kubernetes `hostPath` volumes. While `hostPath` can be useful for specific scenarios (e.g., mounting a node's `/var/log` for log collection, or a device), they are generally **discouraged for primary application data in production clusters**. Why?
> * **Lack of Portability:** The Pod becomes tied to a specific node where the data resides. If that node fails or the Pod is rescheduled, it loses access to its data.
> * **Management Overhead:** You have to manually ensure the host path exists and has correct permissions on every node where your Pod might run.

---

### Step 3: Solution 2 - Named Volumes (Docker-Managed Persistence)

Named volumes are Docker's preferred way to persist data. Docker manages where the data is stored on the host, abstracting away the underlying filesystem details. This makes them more portable and easier to manage than bind mounts for application data.

1.  **Create a named volume.**
    ```bash
    docker volume create my-app-volume
    ```

2.  **Inspect the named volume.**
    You can see where Docker stores the volume's data on the host.
    ```bash
    docker volume inspect my-app-volume
    ```
    Look for the `"Mountpoint"` field in the output. This is the actual path on your host, managed by Docker.

3.  **Run a container using the named volume.**
    The syntax for named volumes is slightly different for the `-v` flag: `VOLUME_NAME:CONTAINER_PATH`.
    ```bash
    docker run -d -p 8080:80 --name nginx-with-volume \
      -v my-app-volume:/usr/share/nginx/html \
      nginx:1.25.5
    ```
    *(Note: We're mounting the volume to `/usr/share/nginx/html` in this example, effectively replacing NGINX's default content with the volume's content. Initially, the volume is empty.)*

4.  **Create data inside the container via the volume.**
    Let's create a new `index.html` file within the volume.
    ```bash
    docker exec -it nginx-with-volume /bin/bash
    ```
    Inside the container:
    ```bash
    # Inside the container
    root@<container_id>:/# echo '<h1>Hello from a Docker Volume!</h1>' > /usr/share/nginx/html/index.html
    root@<container_id>:/# cat /usr/share/nginx/html/index.html
    root@<container_id>:/# exit
    ```

5.  **Verify the new content via the web server.**
    ```bash
    curl http://localhost:8080
    ```
    You should now see "Hello from a Docker Volume!".

6.  **Stop and remove the container (data *persists* in the named volume).**
    ```bash
    docker stop nginx-with-volume
    docker rm nginx-with-volume
    ```
    Even though the container is gone, the data in `my-app-volume` remains intact.

7.  **Run a *new* container using the *same* named volume.**
    ```bash
    docker run -d -p 8080:80 --name nginx-volume-test2 \
      -v my-app-volume:/usr/share/nginx/html \
      nginx:1.25.5
    ```

8.  **Verify data persistence in the new container.**
    ```bash
    curl http://localhost:8080
    ```
    You should *still* see "Hello from a Docker Volume!". This demonstrates that the named volume provides true data persistence across container lifecycles.


9.  **Stop and remove the container.**
    ```bash
    docker stop nginx-volume-test2
    docker rm nginx-volume-test2
    ```


> **CKAD Connection: `PersistentVolume` and `PersistentVolumeClaim`**
>
> Named volumes are the conceptual precursor to Kubernetes `PersistentVolumes` (PVs) and `PersistentVolumeClaims` (PVCs). In Kubernetes:
> * A `PersistentVolume` is a piece of storage in the cluster (like your `my-app-volume`). It is a cluster resource provisioned by an administrator or dynamically by a StorageClass.
> * A `PersistentVolumeClaim` is a request for storage by a user (like your container asking for `my-app-volume`). It binds to an available `PV`.
> * Your Pod then uses the `PVC` to mount the storage into its containers, abstracting away the underlying storage details, providing portability across nodes. This is the **preferred method for application data persistence in Kubernetes.**

---

### Step 4: Using Volumes with Our Python App (Enhanced)

Let's modify our Flask application to write log data to a named volume, showing a more realistic use case.

1.  **Go back to your `my-python-app` directory.**
    ```bash
    cd ~/my-python-app
    ```

2.  **Modify `app.py` to log requests.**
    Update `app.py` to write each request to a log file stored in a `logs` directory within the container. This `logs` directory will be mounted via a volume.
    ```python
    from flask import Flask
    import os
    import datetime

    app = Flask(__name__)

    LOG_DIR = '/app/logs'
    LOG_FILE = os.path.join(LOG_DIR, 'access.log')

    # Ensure the log directory exists (important for volume mounts)
    os.makedirs(LOG_DIR, exist_ok=True)

    @app.route('/')
    def hello():
        hostname = os.uname()[1]
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        log_message = f"{timestamp} - Request received from host: {hostname}\n"

        with open(LOG_FILE, 'a') as f:
            f.write(log_message)
        
        return f"Hello CKAD Student from host: {hostname}. Logged request.\n"

    @app.route('/logs')
    def show_logs():
        try:
            with open(LOG_FILE, 'r') as f:
                logs = f.read()
            return f"<pre>{logs}</pre>"
        except FileNotFoundError:
            return "No logs yet."

    if __name__ == '__main__':
        app.run(host='0.0.0.0', port=8080)
    ```

3.  **Build a new image for the modified app.**
    ```bash
    docker build -t my-python-app:2.0-logging .
    ```

4.  **Create a named volume for the logs.**
    ```bash
    docker volume create my-app-logs-volume
    ```

5.  **Run the app with the log volume.**
    We'll map `my-app-logs-volume` to `/app/logs` inside the container.
    ```bash
    docker run -d -p 8080:8080 --name python-logging-app \
      -v my-app-logs-volume:/app/logs \
      my-python-app:2.0-logging
    ```

6.  **Generate some log data.**
    Make a few requests to the app.
    ```bash
    curl http://localhost:8080
    curl http://localhost:8080
    curl http://localhost:8080
    ```

7.  **View the logs through the app.**
    ```bash
    curl http://localhost:8080/logs
    ```
    You should see the logged requests.

8.  **Demonstrate log persistence across container restart.**
    Stop and remove the container.
    ```bash
    docker stop python-logging-app
    docker rm python-logging-app
    ```
    Now, restart a *new* container with the *same* volume.
    ```bash
    docker run -d -p 8080:8080 --name python-logging-app-restarted \
      -v my-app-logs-volume:/app/logs \
      my-python-app:2.0-logging
    ```
    Access the logs again.
    ```bash
    curl http://localhost:8080/logs
    ```
    The previous log entries should still be there, and new requests will be appended. This confirms data persistence.

---

### Step 5: Cleanup

It's essential to clean up both containers and volumes after an exercise.

1.  **Stop and remove containers.**
    ```bash
    docker stop python-logging-app-restarted
    docker rm python-logging-app-restarted
    ```

2.  **Remove named volumes.**
    You can only remove a volume if no containers are currently using it.
    ```bash
    docker volume rm my-app-volume my-app-logs-volume
    ```

3.  **Clean up host data (from bind mount example).**
    ```bash
    rm -rf ~/my-app-data
    ```

---

### 🔑 Key Takeaways for CKAD

* **Containers are Ephemeral:** By default, data written inside a container is lost when it's removed.
* **Volumes Provide Persistence:** Use volumes to store data that needs to outlive the container.
* **Bind Mounts (`-v host_path:container_path`):**
    * Directly links a host directory/file.
    * Good for development, injecting configuration, or specific node access (`hostPath` in K8s).
    * **Less portable for application data in K8s** (ties Pod to specific node).
* **Named Volumes (`-v volume_name:container_path`):**
    * Docker-managed storage. More abstract and portable.
    * **The conceptual equivalent of `PersistentVolumes` and `PersistentVolumeClaims` in Kubernetes.**
    * Ideal for application data persistence as they abstract underlying storage details.
* Understanding these Docker concepts is fundamental to mastering `PersistentVolumes` and `PersistentVolumeClaims` in Kubernetes, which are essential for stateful application deployments.

# END OF EXERCISE 5 