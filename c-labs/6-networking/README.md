# Exercise 6: Networking Containers (CKAD Edition)

In distributed systems, applications need to communicate with each other. Docker provides powerful networking capabilities to isolate, connect, and expose your containers. Understanding these fundamental Docker concepts is critical for building and debugging applications in a Kubernetes environment.

### 🎯 Why This Matters for CKAD

In Kubernetes, networking is a complex but essential topic. You'll deal with how Pods communicate with each other, how they receive external traffic, and how services are discovered. Docker's networking models directly translate to these Kubernetes concepts:
* **Custom Bridge Networks** are the local equivalent of Kubernetes Pod-to-Pod communication within a cluster, especially through internal DNS provided by Kubernetes Services.
* **Port Mapping (`-p`)** is how you expose container services to the outside world, similar to Kubernetes `NodePort` or `LoadBalancer` Services.
* **Internal DNS Resolution** within Docker networks mirrors how Kubernetes provides Service DNS names for your applications.

This lab will solidify your understanding of how containers talk to each other, forming the basis for understanding Service Mesh and advanced networking in Kubernetes.

---

### Step 1: Understanding Docker's Default Networks

Docker sets up several default networks when you install it.

1.  **List available networks.**
    ```bash
    docker network ls
    ```
    You'll typically see `bridge`, `host`, and `none`.
    ```
    $ docker network ls
    NETWORK ID          NAME                DRIVER              SCOPE
    99cbf6b3d074        bridge              bridge              local
    4a2071abf006        host                host                local
    3789e459bd9c        none                null                local
    ```
    * `bridge`: The default network for containers. New containers join this network unless otherwise specified.
    * `host`: Containers share the host's network stack (they don't get their own IP; they use the host's ports directly).
    * `none`: Containers are isolated and have no network interfaces.

2.  **Inspect the default `bridge` network.**
    ```bash
    docker network inspect bridge
    ```
    Look for the `"Containers": {}` section. This will list any containers currently connected to this network.

3.  **Demonstrate IP-based communication on the default bridge.**
    On the default `bridge` network, containers can communicate by IP address, but *not* by their container name (hostnames).
    Let's run a simple `nginx` server and then try to `curl` it from another `alpine` container.

    ```bash
    # Run an NGINX server
    docker run -d --name my-nginx nginx:1.25.5

    # Get the IP address of the NGINX container on the bridge network
    NGINX_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-nginx)
    echo "NGINX IP: $NGINX_IP"

    # Try to curl NGINX using its IP from another container
    docker run --rm alpine/curl:latest curl http://$NGINX_IP
    ```
    You should see the "Welcome to nginx!" HTML output, confirming communication by IP.

4.  **Demonstrate *failure* of name-based communication on default bridge.**
    Now, let's try to `curl` it using its container name (`my-nginx`). This will fail on the default `bridge` network.

    ```bash
    docker run --rm alpine/curl:latest curl http://my-nginx
    ```
    You will likely see an error like `curl: (6) Could not resolve host: my-nginx`, and the container will exit. This shows the lack of internal DNS resolution by container name on the default bridge.

5.  **Clean up the containers.**
    ```bash
    docker stop my-nginx
    docker rm my-nginx
    ```

---

### Step 2: Creating and Using Custom Bridge Networks (The CKAD Way)

For microservices and multi-container applications, you need robust name resolution. Custom bridge networks provide this.

1.  **Create a new custom bridge network.**
    ```bash
    docker network create my-app-network
    ```
    You'll see a unique ID for the new network. Verify its existence with `docker network ls`.

2.  **Run containers on the custom network.**
    We'll run our `nginx` server and a `curl` client on `my-app-network`.
    * `--network my-app-network`: Attaches the container to the specified network.

    ```bash
    # Run NGINX on our custom network
    docker run -d --name app-nginx --network my-app-network nginx:1.25.5

    # Wait a moment for NGINX to start
    sleep 3

    # Try to curl NGINX using its container name from another container on the SAME network
    docker run --rm --network my-app-network alpine/curl:latest curl http://app-nginx
    ```
    This time, you should successfully see the "Welcome to nginx!" HTML output. Docker's embedded DNS service within `my-app-network` resolves `app-nginx` to its correct IP address.

    > **CKAD Connection: Internal DNS for Pods**
    > This is exactly how Kubernetes works! Pods within the same Kubernetes `Service` or Namespace can communicate with each other using the Service name (or Pod name) as a hostname, thanks to Kubernetes' internal DNS service.

3.  **Inspect the custom network.**
    ```bash
    docker network inspect my-app-network
    ```
    You'll now see `app-nginx` and the `alpine/curl` (if it was still briefly running) listed under the `"Containers"` section of `my-app-network`, along with their assigned IP addresses within that network's subnet.

4.  **Clean up the containers.**
    ```bash
    docker stop app-nginx
    docker rm app-nginx
    ```

---

### Step 3: Inter-Container Communication with Services (Postgres Example)

Let's use a more realistic example: two `postgres` databases communicating with each other. This shows how application-level connections work across containers on a custom network.

1.  **Run the first Postgres database.**
    We'll name it `widgetdb`. The `POSTGRES_PASSWORD` environment variable is crucial for the database to initialize and accept connections.
    ```bash
    docker run -d --name widgetdb --network my-app-network \
      -e POSTGRES_PASSWORD=mysecretpassword \
      postgres:15-alpine
    ```

2.  **Run the second Postgres database.**
    We'll name it `gadgetdb`.
    ```bash
    docker run -d --name gadgetdb --network my-app-network \
      -e POSTGRES_PASSWORD=mysecretpassword \
      postgres:15-alpine
    ```
    Wait a few seconds for the databases to fully start up and initialize. You can check `docker logs widgetdb` and `docker logs gadgetdb` for "database system is ready to accept connections".

3.  **Connect from `widgetdb` to `gadgetdb` using its container name.**
    We'll `exec` into `widgetdb` and then use the `psql` client to connect to `gadgetdb`.
    ```bash
    docker exec -it widgetdb psql -U postgres -h gadgetdb
    ```
    You should be prompted for a password (`mysecretpassword`). Enter it.
    If successful, you'll see the `psql` prompt: `postgres=#`.
    Type `\q` and press Enter to quit `psql`. Type `exit` and press Enter to exit the container's shell.

    > **CKAD Connection: Service Discovery**
    > This demonstrates service discovery within a network. In Kubernetes, a Service object acts as a stable DNS entry and load balancer for a group of Pods. Your applications would connect to a Kubernetes Service name (e.g., `gadgetdb-service`) which resolves to the IP of the appropriate Pod, just like `gadgetdb` resolved to the IP of the `gadgetdb` container here.

---

### Step 4: Exposing Services to the Host (`-p` Flag)

Sometimes you need to access a containerized application directly from your host machine (e.g., for local development, testing, or exposing a web server). This is done using port mapping.

1.  **Expose `widgetdb`'s port to the host.**
    First, stop the existing `widgetdb` if it's still running, as we need to re-run it with the port mapping.
    ```bash
    docker stop widgetdb
    docker rm widgetdb
    ```
    Now, run `widgetdb` again, binding its internal port `5432` to the host's port `5432`.
    * `-p 5432:5432`: Maps `HOST_PORT:CONTAINER_PORT`.

    ```bash
    docker run -d --name widgetdb --network my-app-network -p 5432:5432 \
      -e POSTGRES_PASSWORD=mysecretpassword \
      postgres:15-alpine
    ```
    Wait a moment for it to start.

2.  **Connect to `widgetdb` from your host machine.**
    You can now connect directly to the container via `localhost:5432`.
    ```bash
    psql -U postgres -h localhost -p 5432
    ```
    Enter `mysecretpassword` when prompted. You should successfully connect. Type `\q` to quit.

    > **Important Note on Port Collisions:** You can only bind one application (container or host process) to a specific host port at a time. If port `5432` was already in use on your jump host, this command would fail.

    > **CKAD Connection: Exposing Services to External Traffic**
    > This `-p` flag is conceptually similar to Kubernetes `NodePort` or `LoadBalancer` Service types.
    > * A `NodePort` exposes a Service on a specific port across all nodes in the cluster.
    > * A `LoadBalancer` exposes a Service externally using a cloud provider's load balancer.
    > Both enable external access to your containerized applications, much like `docker run -p` does for a single container on a Docker host.

---

### Step 5: Cleanup

Always clean up your Docker resources after an exercise.

1.  **Stop and remove all containers.**
    ```bash
    docker stop widgetdb gadgetdb
    docker rm widgetdb gadgetdb
    ```

2.  **Remove the custom network.**
    You can only remove a network if no containers are currently connected to it.
    ```bash
    docker network rm my-app-network
    ```

3.  **Verify cleanup.**
    ```bash
    docker ps -a
    docker network ls
    ```
    All the containers and your custom network should be gone.

---

### 🔑 Key Takeaways for CKAD

* **Default Bridge Network:** Containers get IP addresses but *no automatic name resolution* by container name. Suitable for single containers needing internet access.
* **Custom Bridge Networks:**
    * Created with `docker network create`.
    * Provide **internal DNS resolution** by container name, making inter-container communication easy and robust.
    * **Directly maps to Kubernetes Service DNS** for inter-Pod communication.
* **Port Mapping (`-p host_port:container_port`):**
    * Exposes a container's port to the Docker host's network.
    * Allows external access to your containerized application.
    * **Conceptually similar to Kubernetes `NodePort` or `LoadBalancer` Services.**
* Understanding these Docker networking primitives is foundational to configuring and troubleshooting networking in Kubernetes.

# END OF EXERCISE 6 