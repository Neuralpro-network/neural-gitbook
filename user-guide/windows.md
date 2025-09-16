## 🪟 Windows

### 1. Launch the system terminal 👨‍💻

#### Method A — Search

1. Open Start Menu and search

![Windows search start](/user-guide/images/image-windows-1.png)

2. Type `cmd`

![Type cmd](/user-guide/images/image-windows-2.png)

3. Click to launch the terminal

![Open terminal](/user-guide/images/image-windows-3.png)

#### Method B — Keyboard shortcut ⌨️

1. Press `Win + R`

![Win+R](/user-guide/images/image-windows-4.png)

2. Enter `cmd`

![Enter cmd](/user-guide/images/image-windows-5.png)

3. Press Enter to launch

![Launch via Enter](/user-guide/images/image-windows-6.png)

---

### 2. Determine the CPU architecture 🧭

Run in terminal:

```bash
wmic computersystem get systemtype
```

![wmic output](/user-guide/images/image-windows-7.png)

Interpretation:

- AMD-compatible: `x86-based PC`, `x64-based PC`
- ARM-compatible: `ARM-based PC`

---

### 3. Install Docker 🐳

1. Download from the official website: [Docker](https://www.docker.com/)

![Docker website](/user-guide/images/image-windows-8.png)

2. Run the installer to complete setup

3. Verify installation in terminal:

   ```
   docker --version
   ```

   Expected: prints a version string

   ![Docker version](/user-guide/images/image-windows-9.png)

4. Update wsl

   Update the latest version of wsl

   ```
   wsl --update
   ```

   ![image-windows-wsl](/user-guide/images/image-windows-wsl.png)

---

### 4. Start Docker Service 🔧

#### Step A —  Press Win + R keys simultaneously 🛠️

Press the Windows key and R key at the same time to open the Run dialog.

![image-windows-4](/user-guide/images/image-windows-4.png)

#### Step B — Enter services.msc 📝

Type:

```
services.msc
```

![Services MSC](/user-guide/images/image-windows-23.png)

#### Step C — Find Docker Service 🔍

Look for the service named: **Docker Desktop Service**

![Docker Service](/user-guide/images/image-windows-24.png)

#### Step D — Right-click and Start ▶️

Right-click on the service and select **Start**

![Start Service](/user-guide/images/image-windows-25.png)

#### Step E — Verify Service Status ✅

Ensure the Docker service shows as **Running**

![Service Running](/user-guide/images/image-windows-26.png)

#### Step F — Open Docker Desktop Application 🚀

Launch the Docker Desktop application - it should show **Ready**

![Docker Ready](/user-guide/images/image-windows-27.png)

---

### 5. Sign in to the dashboard and create a node 📊

1. Register and sign in: [neuralpro.net](https://www.neuralpro.net/)

2. Open the dashboard and create a node

![Dashboard create](/user-guide/images/image-windows-10.png)

---

### 6. Create and start the node following the official guide 🚀

#### Step A — Choose machine architecture 🧩

Select the correct architecture when creating the node.

![Choose arch](/user-guide/images/image-windows-11.png)

#### Step B — Choose CPU usage percentage 📈

Set the percentage of CPU computing power to allocate.

![Choose CPU percent](/user-guide/images/image-windows-12.png)

#### Step C — Pull the official image 📥

Method 1 — Copy your personalized command:

1) Click the copy button

![Copy pull cmd](/user-guide/images/image-windows-13.png)

2) Paste into terminal and run

![Paste pull cmd](/user-guide/images/image-windows-14.png)

Method 2 — Manually pull in terminal:

```bash
docker pull neuralpro/neuralpro-amd:v1
```

![Pull image result](/user-guide/images/image-windows-14.png)

#### Step D — Start the container ▶️

Method 1 — Copy your personalized start command:

1) Click the copy button

![Copy run cmd](/user-guide/images/image-windows-15.png)

2) Paste into terminal and run

![Paste run cmd](/user-guide/images/image-windows-16.png)

Method 2 — Start manually with parameters:

Parameters to prepare:

- `REGISTRATION_CODE`: retrieve from the official dashboard
- `DEVICE_ID`: retrieve from the official dashboard
- `CPU_THRESHOLD`: choose your preferred percentage

Run:

```bash
docker run -d --name neuralpro-integrated \
  -e BACKGROUND_MODE=true \
  -e REGISTRATION_CODE="" \
  -e DEVICE_ID="" \
  -e CPU_THRESHOLD="" \
  neuralpro/neuralpro-amd:v1
```

![Run container](/user-guide/images/image-windows-17.png)

#### Step E — Wait for the node to connect ⏳

![Waiting](/user-guide/images/image-windows-18.png)

#### Step F — Connection completed ✅

![Connected](/user-guide/images/image-windows-19.png)


