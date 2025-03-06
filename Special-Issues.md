# Special Issues

## Special Issue 1: What Happens When an EC2 Instance Stops?
🛑 **Problem:** When your EC2 server **stops**, all your data is **lost**!  
✅ **Solution:** Save your work by creating a **Backup Image (AMI).**  

### 🔹 Steps to Create an AMI (Backup)
1️⃣ Go to **AWS Console** → Click **EC2**  
2️⃣ Click on **Instances** (left side menu)  
3️⃣ Select your EC2 instance (Instance ID: `ec2-3-95-34-110.compute-1.amazonaws.com`)  
4️⃣ Click **Actions** → **Create Image**  
5️⃣ Name it **"MyBackup"** and click **Create**  

### 🖥️ **If Using the Terminal (AWS CLI)**
Run this command (**replace `i-xxxxxxxxxx` with your instance ID**):

## Special Issue 2: What Happens When an EC2 Instance Reboots?
🛑 **Problem:** When you restart your EC2 instance, the **IP address changes**.  
✅ **Solution:** Use an **Elastic IP (EIP)** so the IP address stays the same, even after a reboot.

### 🔹 Steps to Assign an Elastic IP (EIP)
1️⃣ Go to **AWS Console** → Click **EC2**  
2️⃣ On the left side, under **Network & Security**, click **Elastic IPs**  
3️⃣ Click **Allocate Elastic IP address**  
4️⃣ Click **Allocate**  
5️⃣ Now click on **Associate Elastic IP address**  
6️⃣ In the **Associate Elastic IP address** dialog, select your instance from the **Instance** dropdown and click **Associate**  

### 🖥️ **If Using the Terminal (AWS CLI)**
Run these commands (**replace `i-xxxxxxxxxx` with your instance ID** and `eipalloc-xxxxxxxx` with your allocated Elastic IP ID):


### 💰 **Cost:**
- **Elastic IP is FREE** as long as it's **associated with a running instance**.  
- If you don't associate the Elastic IP, Amazon may **charge you a small fee** for the unused IP.


