# AWS EC2 Static Website Hosting with IAM Access Control

## 🔗 Deployed Website Link

http://3.128.177.211/

---

## 📸 Screenshots

### 1. EC2 Instance Running

<img width="1674" height="414" alt="Screenshot 2026-04-19 143021" src="https://github.com/user-attachments/assets/c74d5fd3-f2d6-4c53-a805-3f2cdcc03234" />


### 2. Website Hosted using Elastic IP

<img width="1908" height="957" alt="Screenshot 2026-04-19 143928" src="https://github.com/user-attachments/assets/8e1ac69c-02fe-449c-a2f6-f065a3e79859" />

### 3. IAM User1 (No Access)

<img width="1919" height="968" alt="Screenshot 2026-04-19 145130" src="https://github.com/user-attachments/assets/35aafd6b-42d1-42c7-8b5d-41d155d4ca80" />

### 4. IAM User2 (With Access)

<img width="1919" height="959" alt="Screenshot 2026-04-19 145519" src="https://github.com/user-attachments/assets/ea8487e6-6e21-44e5-9dda-bc8731bcc3e0" />

---

## ⚙️ Steps Performed

1. Launched an EC2 instance using AWS
2. Connected to EC2 using SSH (.pem key)
3. Installed Apache web server
4. Hosted a static website (HTML file)
5. Allocated and associated Elastic IP
6. Created IAM users:

   * User1 → No permissions
   * User2 → EC2 ReadOnly access

---

## ⚠️ Challenges Faced

* Faced issues with SSH connection on Windows (chmod not working)
* Confusion between HTTP and HTTPS ports
* IAM login issues due to incorrect sign-in URL and username case sensitivity

---

## 🛠️ Technologies Used

* AWS EC2
* IAM (Identity and Access Management)
* Apache Web Server
* HTML
