# Exercise 7: Orchestrating Multi-Container Applications with Docker Compose (CKAD Edition)

So far, we've focused on single containers. However, most real-world applications consist of multiple interconnected services (e.g., a web application, a database, a cache, a message queue). Managing these individually with `docker run` can quickly become cumbersome. **Docker Compose** is a tool for defining and running multi-container Docker applications. You define your entire application stack in a single `YAML` file, and then spin it up with a single command.

### 🎯 Why This Matters for CKAD

While Docker Compose itself is a local development tool and not used directly in Kubernetes, mastering it is crucial for a CKAD candidate because it teaches you the fundamental concepts of orchestrating interdependent services. The skills and understanding gained here directly translate to how you define and deploy multi-container applications in Kubernetes using Pods, Services, and Volumes:
* **Declarative Definitions:** A `docker-compose.yml` file is a declarative manifest, just like Kubernetes YAMLs.
* **Service Definition:** Each service in Compose corresponds to an application container (or a group of identical containers via a Pod in K8s).
* **Networking:** Compose creates a custom network for services to communicate by name, mirroring Kubernetes' internal DNS for Services.
* **Persistent Storage:** Compose's named volumes are a direct conceptual parallel to Kubernetes `PersistentVolumes` and `PersistentVolumeClaims`.
* **Environment Variables:** Used for configuration in both Compose and Kubernetes Pods.
* **Dependencies:** `depends_on` in Compose helps manage startup order, a concept Kubernetes handles with readiness probes and init containers.

This lab will guide you through deploying a full WordPress site with a MySQL database, and then adding a phpMyAdmin administration tool, all managed by Docker Compose.

---

### Step 1: Setting Up the Project Directory

Every Docker Compose project should reside in its own dedicated directory.

1.  **Create the project directory.**
    We'll create a new folder for our WordPress application.
    ```bash
    mkdir -p ~/wordpress-app-compose
    cd ~/wordpress-app-compose
    ```

---

### Step 2: Defining the Initial WordPress Stack (`docker-compose.yml`)

The core of a Docker Compose application is the `docker-compose.yml` file. This file describes the services that make up your application, their images, ports, volumes, and dependencies.

1.  **Create the `docker-compose.yml` file.**
    Open a text editor (like `nano` or `vi`) and create a new file named `docker-compose.yml` in your `wordpress-app-compose` directory with the following content:

    ```yaml
    # docker-compose.yml
    services:
      db:
        image: mysql:5.7 # Use a specific version, not 'latest', for reproducibility
        container_name: wordpress-db # Assign a friendly name to the container
        volumes:
          - db_data:/var/lib/mysql # Named volume for persistent database data
        restart: always # Always restart the container if it stops
        environment: # Environment variables for MySQL configuration
          MYSQL_ROOT_PASSWORD: changeme_root # IMPORTANT: Use a strong password in production
          MYSQL_DATABASE: wordpress
          MYSQL_USER: wpuser # Use a non-root user for WordPress
          MYSQL_PASSWORD: changeme_user # IMPORTANT: Use a strong password in production

      wordpress:
        depends_on: # Ensure the 'db' service starts before 'wordpress'
          - db
        image: wordpress:6.5.2-php8.2-apache # Use a specific WordPress image version
        container_name: wordpress-app # Assign a friendly name to the container
        volumes:
          - wordpress_data:/var/www/html # Named volume for persistent WordPress files (themes, plugins, uploads)
        ports:
          - "8000:80" # Map host port 8000 to container port 80 (WordPress default)
        restart: always # Always restart the container if it stops
        environment: # Environment variables for WordPress to connect to the database
          WORDPRESS_DB_HOST: db:3306 # 'db' is the service name, Compose's internal DNS resolves it
          WORDPRESS_DB_USER: wpuser
          WORDPRESS_DB_PASSWORD: changeme_user
          WORDPRESS_DB_NAME: wordpress

    volumes: # Define named volumes used by services
      db_data: {} # Docker will manage this volume
      wordpress_data: {} # Docker will manage this volume
    ```
    * **`services:`**: Defines the different applications or components of your stack.
    * **`db` service (MySQL):**
        * `image: mysql:5.7`: Uses the official MySQL 5.7 image. **Using specific tags is a best practice for reproducibility.**
        * `volumes: - db_data:/var/lib/mysql`: Mounts the named volume `db_data` to `/var/lib/mysql` inside the container, ensuring your database data persists.
        * `environment:`: Sets environment variables required by the MySQL image for database setup and credentials.
    * **`wordpress` service:**
        * `depends_on: - db`: Tells Compose to start the `db` service before `wordpress`.
        * `image: wordpress:6.5.2-php8.2-apache`: Uses a specific version of the official WordPress image.
        * `volumes: - wordpress_data:/var/www/html`: Mounts the named volume `wordpress_data` for WordPress application files.
        * `ports: - "8000:80"`: Publishes port 80 from the `wordpress` container to port 8000 on your host machine.
        * `environment:`: Sets environment variables for WordPress to connect to the MySQL database. `WORDPRESS_DB_HOST: db:3306` uses the Compose service name (`db`) which Compose automatically resolves to the database container's IP address and its default MySQL port.
    * **`volumes:`**: Defines the named volumes used by your services. Docker creates and manages these.

---

### Step 3: Deploying the WordPress Stack

With your `docker-compose.yml` file defined, deploying your entire application stack is a single command.

1.  **Run the containers with Docker Compose.**
    Make sure you are in the `wordpress-app-compose` directory.
    ```bash
    docker compose up -d
    ```
    * `up`: Builds, creates, and starts containers for all services.
    * `-d`: Runs the containers in "detached" mode (in the background).

    Docker Compose will download the necessary images (`mysql:5.7`, `wordpress:6.5.2-php8.2-apache`) if you don't have them locally, create a default network for your services, and then start the containers.

2.  **Verify the running containers.**
    ```bash
    docker compose ps
    ```
    You should see two running containers, `wordpress-app-compose_db_1` (or `wordpress-db` if you used `container_name` in older Compose versions) and `wordpress-app-compose_wordpress_1` (or `wordpress-app`).

3.  **Access WordPress in your browser.**
    Open a web browser and navigate to `http://docker.stuXX.steven.asia:8000`.
    You should see the WordPress setup page. Follow the prompts to complete the installation:
    * Select your language.
    * Provide the Site Title, Username, Password, and Your Email.
    * Click "Install WordPress".

    Once installed, you'll be redirected to the WordPress login page. You've successfully deployed a multi-container application!

---

### Step 4: Extending the Stack with phpMyAdmin

Let's add a common tool for managing MySQL databases via a web interface: phpMyAdmin. This demonstrates how easily you can extend your Docker Compose application.

1.  **Modify the `docker-compose.yml` file.**
    Open your `docker-compose.yml` file again and add a new service named `phpmyadmin` under the `services:` section, below the `wordpress` service.

    ```yaml
    # ... (existing db and wordpress services) ...


      phpmyadmin:
        depends_on:
          - db # phpMyAdmin needs the database to be running
        image: phpmyadmin/phpmyadmin:latest # Use the latest phpMyAdmin image
        container_name: wordpress-phpmyadmin
        restart: always
        ports:
          - "8081:80" # Map host port 8081 to container port 80 (phpMyAdmin default)
        environment:
          PMA_HOST: db # Connect phpMyAdmin to the 'db' service
          MYSQL_ROOT_PASSWORD: changeme_root # Use the root password for MySQL
    

    # ... (existing db and wordpress volume) ...
    volumes:
      db_data: {}
      wordpress_data: {}
    ```

    * **`phpmyadmin` service:**
        * `depends_on: - db`: Ensures `db` starts before phpMyAdmin.
        * `image: phpmyadmin/phpmyadmin:latest`: Uses the official phpMyAdmin image. (For production, you'd use a specific version).
        * `ports: - "8081:80"`: Exposes phpMyAdmin on port 8081 of your host.
        * `environment: PMA_HOST: db`: Tells phpMyAdmin to connect to the Docker Compose service named `db`.
        * `environment: MYSQL_ROOT_PASSWORD: changeme_root`: Provides the root password for phpMyAdmin to authenticate with MySQL.

2.  **Run the updated Docker Compose setup.**
    Save the `docker-compose.yml` file and run `docker compose up -d` again. Docker Compose is smart enough to detect the changes and will only create/start the new `phpmyadmin` service without affecting your existing `db` and `wordpress` containers (unless they need updates).

    ```bash
    docker compose up -d
    ```

3.  **Access phpMyAdmin in your browser.**
    Once the `phpmyadmin` container is up, open your web browser and go to `http://docker.stuXX.steven.asia:8081`.
    * **Login with:**
        * **Username**: `root`
        * **Password**: `changeme_root` (the `MYSQL_ROOT_PASSWORD` you set for the `db` service).

    You should now see the phpMyAdmin dashboard, allowing you to manage your WordPress database. You can browse the `wordpress` database and see the tables created by WordPress.

4.  **Verify WordPress and phpMyAdmin are both working.**
    Confirm your WordPress site is still accessible at `http://docker.stuXX.steven.asia:8000`. Both applications are now running and interacting successfully within your Docker Compose setup.

---

### Step 5: Cleaning Up Your Docker Compose Environment

It's crucial to clean up all resources (containers, networks, and volumes) after you're done with a Compose project to free up system resources.

1.  **Stop and remove all containers and networks.**
    ```bash
    docker compose down
    ```
    This command will stop and remove all containers, as well as the default network created by Docker Compose for your project. *However, it does NOT remove named volumes by default.*

2.  **Remove named volumes.**
    To ensure all persistent data is also removed (use with caution in production!), use the `--volumes` flag.
    ```bash
    docker compose down --volumes
    ```
    Alternatively, you can remove individual volumes manually:
    ```bash
    docker volume rm wordpress-app-compose_db_data wordpress-app-compose_wordpress_data
    ```
    *(Note: The volume names will be prefixed with your project directory name, e.g., `wordpress-app-compose_db_data`).*

3.  **Verify cleanup.**
    ```bash
    docker ps -a
    docker network ls
    docker volume ls
    ```
    You should see no containers from this project, no `my-app-network`, and no `db_data` or `wordpress_data` volumes.

---

### 🔑 Key Takeaways for CKAD

* **Docker Compose for Local Orchestration:** It's an invaluable tool for defining and running multi-container applications locally for development and testing.
* **Declarative Configuration:** The `docker-compose.yml` file defines your application's desired state, similar to Kubernetes YAML manifests.
* **Service Communication:** Services on the same Compose network (which is created automatically) can communicate with each other using their service names as hostnames, mirroring Kubernetes Service DNS.
* **Data Persistence with Volumes:** Named volumes managed by Compose (and Docker) are essential for stateful services like databases, directly correlating to Kubernetes `PersistentVolumes`.
* **Port Mapping (`ports:`):** How services are exposed to the host machine, comparable to `NodePort` or `LoadBalancer` Services in Kubernetes.
* **Environment Variables (`environment:`):** A common way to configure applications both in Docker Compose and Kubernetes.
* **Dependencies (`depends_on:`):** Manages startup order, a concept handled by Kubernetes through readiness probes, startup probes, and init containers.

Mastering Docker Compose helps you visualize and build complex application architectures before translating them to Kubernetes, strengthening your overall understanding for the CKAD exam.

# END OF EXERCISE 7 