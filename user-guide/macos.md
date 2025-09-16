## 🍎 macOS

### 1. Launch the system terminal 👨‍💻

#### Search launch 🔎

1. Press `Command + Space`

![Spotlight](/user-guide/images/image-macos-1.png)

2. Type `Terminal`

![Type Terminal](/user-guide/images/image-macos-2.png)

3. Press Enter to open Terminal

![Open Terminal](/user-guide/images/image-macos-3.png)

---

### 2. Determine the CPU architecture 🧭

Run in Terminal:

```bash
uname -m
```

![uname output](/user-guide/images/image-macos-4.png)

Interpretation:

- AMD-compatible: `x86_64`
- ARM-compatible: `arm64`

---

### 3. Install Docker 🐳

1. Download from the official website: [Docker](https://www.docker.com/)

![Docker website](/user-guide/images/image-macos-5.png)

2. Run the installer to complete setup

3. Verify installation in Terminal:

```bash
docker --version
```

Expected: prints a version string

![Docker version](/user-guide/images/image-macos-6.png)

---

### 4. Sign in to the dashboard and create a node 📊

1. Register and sign in: [neuralpro.net](https://www.neuralpro.net/)

2. Open the dashboard and create a node

![Dashboard create](/user-guide/images/image-macos-7.png)

---

### 5. Create and start the node following the official guide 🚀

#### Step A — Choose machine architecture 🧩

Select the correct architecture when creating the node.

![Choose arch](/user-guide/images/image-macos-8.png)

#### Step B — Choose CPU usage percentage 📈

Set the percentage of CPU computing power to allocate.

![Choose CPU percent](/user-guide/images/image-macos-9.png)

#### Step C — Pull the official image 📥

Method 1 — Copy your personalized command:

1) Click the copy button

![Copy pull cmd](/user-guide/images/image-macos-10.png)

2) Paste into Terminal and run

![Paste pull cmd](/user-guide/images/image-macos-11.png)

Method 2 — Manually pull in Terminal:

```bash
docker pull neuralpro/neuralpro-arm:v1
```

![Pull image result](/user-guide/images/image-macos-12.png)

#### Step D — Start the container ▶️

Method 1 — Copy your personalized start command:

1) Click the copy button

![Copy run cmd](/user-guide/images/image-macos-13.png)

2) Paste into Terminal and run

![Paste run cmd](/user-guide/images/image-macos-14.png)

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
  neuralpro/neuralpro-arm:v1
```

![Run container](/user-guide/images/image-macos-15.png)

#### Step E — Wait for the node to connect ⏳

![Waiting](/user-guide/images/image-macos-16.png)

#### Step F — Connection completed ✅

![Connected](/user-guide/images/image-macos-17.png)

