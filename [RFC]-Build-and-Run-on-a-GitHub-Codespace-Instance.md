By following these steps, you can efficiently develop and test the ChessGrinder application within a GitHub Codespace environment.

Follow these steps to set up, modify, and run the ChessGrinder application using GitHub Codespaces.

### 1. **Fork the Repository**

### 2. **Open a GitHub Codespace**

1. Navigate to your forked repository on GitHub.
2. Click the **Code** button.
3. Select **Codespaces** > **Create a new codespace**.

### 3. **Build and Run the Application with Docker Compose**

Run the following command to build and start both the backend and frontend services:

```bash
docker compose up -d --build
```

The build process takes around 3-5 minutes. 

### 4. **(Expose the Frontend Port)**

For me, this wasn't necessary.

1. In the Codespace interface, click on the **Ports** tab (usually on the bottom panel).
2. Locate port `3000` (or the port your frontend is configured to use).
3. Click the **Make Public** button next to the port to expose it.

### 5. **Access the Frontend**

- After making the port public, a URL will be generated.
- Click the URL or copy it into your web browser to access the React frontend.

### 6. **Modify Frontend Code**

1. In the Codespace editor, navigate to the frontend source code, typically located in the `src/` directory.
2. Make your desired changes to the React code.
3. Save the changes.

### 7. **Rebuild and Restart the Application**

To apply your code modifications, rebuild and restart the Docker containers:

```bash
docker compose down
docker compose up -d --build
```

### 8. **Verify Your Changes**

- Refresh the frontend URL in your web browser to see the updates you made to the frontend code.

### **Additional Tips**

- **Stopping the Application:** When you're done, you can stop the application with:
  ```bash
  docker compose down
  ```
- **Viewing Logs:** To view logs for debugging, use:
  ```bash
  docker compose logs -f
  ```
- **Port Configuration:** Ensure that the frontend is configured to run on the expected port (`3000` by default). If it's different, adjust the port number in the **Expose the Frontend Port** step accordingly.

---