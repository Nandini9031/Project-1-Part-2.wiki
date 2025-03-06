# Docker Creation

## How to Create and Deploy a Docker Container

### 🛠 **Step 1: Install Docker on Your EC2 Instance**
1️⃣ **Connect to your EC2 instance** using SSH.
ssh -i your-key.pem ec2-user@ec2-3-95-34-110.compute-1.amazonaws.com


2️⃣ **Install Docker** on your EC2 instance (for Ubuntu):
sudo apt-get update sudo apt-get install docker.io

3️⃣ **Start Docker service**:
sudo systemctl start docker sudo systemctl enable docker

4️⃣ **Verify Docker installation**:
sudo docker --version


---

### 🐳 **Step 2: Create a Dockerfile**

1️⃣ **Create a directory** for your project:


2️⃣ **Create a `Dockerfile`** inside your project directory:
touch Dockerfile


3️⃣ **Open the `Dockerfile`** and add the following code:


4️⃣ **Build the Docker image**:
sudo docker build -t my-web-app .
5️⃣ **Run the Docker container**:
sudo docker run -d -p 80:80 my-web-app

Now your static content should be served by the Docker container! You can visit your EC2 instance's public IP address in the browser to see it.

---

### 📦 **Step 3: Push Docker Image to Docker Hub (Optional)**

1️⃣ **Log in to Docker Hub**:
docker login
2️⃣ **Tag your Docker image** with your Docker Hub username and repo name:
docker tag my-web-app username/my-web-app

3️⃣ **Push your Docker image** to Docker Hub:
docker push username/my-web-app


---

### 💰 **Cost Considerations**

- **Running Docker containers** on your EC2 instance will use **EC2 resources** (CPU, RAM).
- **Docker Hub**: If you use Docker Hub for storing your images, the **free tier** allows up to 1 private repository. You may incur **additional costs** if you need more storage or additional private repositories.
- If you're storing Docker images **locally** on your EC2 instance, keep in mind that **storage fees** might apply based on your instance's **EBS volume size**.

---

### 📸 **Screenshots**

1️⃣ **Capture the process** of building and running the Docker container.  
2️⃣ **Take screenshots** showing the commands and the Docker container running.

---

### **Step 4: Save and Publish the Page**
Once you have added all the details and screenshots, don't forget to **save the page** in your GitHub Wiki.




