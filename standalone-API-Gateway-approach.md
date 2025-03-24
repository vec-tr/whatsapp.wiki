---

## **🚀 Standalone API Gateway Setup**
This setup will:  
✅ Route traffic to **Customer, Admin, and Webhook/Notification services**  
✅ Provide **a single entry point** at `http://localhost:8080/`  
✅ Allow for **scalability and security enhancements** later  

---

## **🛠️ 1. Create `nginx.conf` for API Gateway**
Create a new file called **`nginx.conf`** in your project directory:

```nginx
events {}

http {
    server {
        listen 8080;

        # Route to Customer Service
        location /customer/ {
            proxy_pass http://customer-service:5001/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        # Route to Admin Service
        location /admin/ {
            proxy_pass http://admin-service:5002/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        # Route to Webhook & Notification Service
        location /webhook/ {
            proxy_pass http://webhook-notification-service:5003/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

---

## **🛠️ 2. Create `docker-compose.yml` to Run API Gateway & Services**
Now, create a **`docker-compose.yml`** file to set up all services:

```yaml
version: '3.8'

services:
  # API Gateway (Nginx)
  api-gateway:
    image: nginx:latest
    container_name: api-gateway
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro  # Load our custom config
    ports:
      - "8080:8080"  # Expose API Gateway on port 8080
    depends_on:
      - customer-service
      - admin-service
      - webhook-notification-service

  # Customer Service
  customer-service:
    image: my-customer-service
    container_name: customer-service
    ports:
      - "5001:5001"

  # Admin Service
  admin-service:
    image: my-admin-service
    container_name: admin-service
    ports:
      - "5002:5002"

  # Webhook & Notification Service
  webhook-notification-service:
    image: my-webhook-notification-service
    container_name: webhook-notification-service
    ports:
      - "5003:5003"
```

---

## **🛠️ 3. Start the API Gateway & Services**
Run the following command to launch everything:

```sh
docker-compose up -d
```

This will:  
✅ Start **Nginx as the API Gateway** on `http://localhost:8080`  
✅ Start **Customer, Admin, and Webhook/Notification services**  
✅ Route requests correctly

---

## **🚀 4. Test API Gateway Routing**
Once running, test the routes:

- **Customer Service:**  
  ```sh
  curl http://localhost:8080/customer/
  ```

- **Admin Service:**  
  ```sh
  curl http://localhost:8080/admin/
  ```

- **Webhook & Notification Service:**  
  ```sh
  curl http://localhost:8080/webhook/
  ```

If everything is working, you’ll get responses from each service.

---

## **🔹 Additional Enhancements**
### ✅ **Rate Limiting (Prevent Abuse)**
Add this inside `nginx.conf` to limit requests to **10 per second**:
```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

server {
    location /customer/ {
        limit_req zone=api_limit burst=20 nodelay;
        proxy_pass http://customer-service:5001/;
    }
}
```

### ✅ **Logging Requests**
Enable logs in **`nginx.conf`**:
```nginx
access_log /var/log/nginx/access.log;
```

### ✅ **Security: Block Unauthorized Access**
If you want to **restrict access to Admin Service**, add Basic Authentication:
```nginx
location /admin/ {
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    proxy_pass http://admin-service:5002/;
}
```
Generate a password file:
```sh
echo -n "admin:" >> /etc/nginx/.htpasswd
openssl passwd -apr1 >> /etc/nginx/.htpasswd
```

---

## **🎯 Conclusion**
✅ **API Gateway on `localhost:8080`**  
✅ **Single entry point for all services**  
✅ **Works standalone with Docker**  
✅ **Easily extendable for authentication & rate limiting**  

Would you like help with **adding authentication or error handling?** 🚀