# Exercise 4: Sharing Images with a Registry (CKAD Edition)

In the previous labs, you built a custom application image on your local machine. But how do you get that image onto a Kubernetes cluster? You need a **Container Registry**.

A container registry is a storage system for your container images. Kubernetes works by pulling images from a registry to run them as Pods. In this lab, we'll use Docker Hub, the most popular public container registry.

### 🎯 Why This Matters for CKAD

The `spec.containers.image` field in a Pod manifest is one of the most important fields you will work with. It tells Kubernetes *what* to run. For Kubernetes to use your custom application, the image **must** be available in a registry that the cluster can access. This lab teaches you the final step in the developer workflow before deployment: making your image shareable.

**The Developer Workflow:**
1.  Code your app locally.
2.  Build the image with a `Dockerfile`.
3.  **Push the image to a registry.** <-- We are here.
4.  Create a Kubernetes manifest to deploy the image.
---

### Step 1: Get a Docker Hub Account

To push images to Docker Hub, you need a free account.

1.  **Sign Up:** Go to [hub.docker.com](https://hub.docker.com/) and create a new account. Remember your username (your Docker ID).

2.  **Log In from the Terminal:** On your jump host, use the `docker login` command. This will authenticate your terminal session with Docker Hub, allowing you to push images.
    ```bash
    $ docker login
    Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to [https://hub.docker.com](https://hub.docker.com) to create one.
    Username: your-dockerhub-username
    Password:
    Login Succeeded
    ```
    > **Note:** If you choose not to sign up, you will not be able to complete this exercise. You can proceed to the next one.

---

### Step 2: Tagging Your Image for the Registry

A container registry needs a globally unique name for your image. The standard format is:
`<your-username>/<image-name>:<tag>`

We will now "re-tag" the `my-python-app:1.0` image we built in the last lab so we can push it to your Docker Hub account.

1.  **Find your image ID.**
    First, let's find the image we want to tag.
    ```bash
    docker images
    ```
    You should see `my-python-app` with the tag `1.0`. Note its `IMAGE ID`.

2.  **Tag the image.**
    The `docker tag` command creates a new tag (an alias) for an existing image. It does *not* create a copy of the image; it's very fast.
    
    Replace `your-dockerhub-username` with your actual Docker ID.

    >> Usage: docker tag `<source-image> <target-image>`

    ```bash
    docker tag my-python-app:1.0 your-dockerhub-username/my-python-app:1.0
    ```

3.  **Verify the new tag.**
    Run `docker images` again.
    ```
    $ docker images
    REPOSITORY                            TAG       IMAGE ID       CREATED          SIZE
    your-dockerhub-username/my-python-app   1.0       a9b8c7d6e5f4   15 minutes ago   95MB
    my-python-app                           1.0       a9b8c7d6e5f4   15 minutes ago   95MB
    ```
    Notice that both images have the **exact same IMAGE ID**. They are just two different names pointing to the same data on disk.

---

### Step 3: Pushing Your Image to Docker Hub

Now that the image is properly tagged, we can push it to the registry.

1.  **Push the image.**
    The `docker push` command uploads your image to Docker Hub. Make sure you use the full name, including your username.
    ```bash
    docker push your-dockerhub-username/my-python-app:1.0
    ```
    You will see output showing the different layers of your image being uploaded.

2.  **Check your repository online.**
    Go to `https://hub.docker.com/r/your-dockerhub-username/my-python-app`. You should see your newly pushed image and its tag! Your image is now public and can be pulled by anyone, including a Kubernetes cluster.

---

### Step 4: Simulating a Kubernetes Deployment

How does Kubernetes use this? It simply pulls the image by its full name. Let's simulate this.

1.  **Remove all local copies of the image.**
    This will prove that we are pulling a fresh copy from the internet.
    ```bash
    docker rmi your-dockerhub-username/my-python-app:1.0
    docker rmi my-python-app:1.0
    
    # Verify they are gone
    docker images
    ```

2.  **Run the image from Docker Hub.**
    Now, use `docker run` but with the full name of the image you pushed. Docker will see that you don't have it locally and will automatically pull it from Docker Hub before running it.
    ```bash
    docker run -d -p 8080:8080 --name final-test your-dockerhub-username/my-python-app:1.0
    ```

3.  **Test it.**
    ```bash
    curl http://localhost:8080
    ```
    It works! You just simulated exactly what `kubelet` (the Kubernetes agent on a node) does when it needs to start your Pod.


4.  **Verify Image been downloaded**
    ```bash
    docker images
    ```   

5.  **Clean up.**
    ```bash
    docker stop final-test
    ```

    ```bash 
    docker rm final-test
    ```

---

### 🔑 Key Takeaways for CKAD

* **Registries are Essential:** To deploy a custom application on Kubernetes, its image **must** exist in a container registry.
* **The `image:` field is a URL:** The `image: your-dockerhub-username/my-python-app:1.0` line in a Pod manifest is effectively a URL that `kubelet` uses to pull your image.
* **Tagging is for Versioning:** In a real project, you would tag your images with Git commit hashes (e.g., `my-app:f2a4c1b`) to precisely control which version of your code is deployed.

# END OF EXERCISE 4 