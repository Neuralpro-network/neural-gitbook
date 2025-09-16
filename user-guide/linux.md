## 🐧 Linux

### 1. Determine the CPU architecture 🧭

Run in terminal:

```bash
uname -m
```

![uname output](/user-guide/images/image-linux-1.png)

Interpretation:

- AMD-compatible: `x86_64`, `i386`, `i486`, `i586`, `i686`, `amd64`
- ARM-compatible: `aarch64`, `arm64`, `armv7l`, `armv6l`, `armv5tel`

---

### 2. Install Docker 🐳

Follow the official guide for your distribution:

- General: [Docker Docs](https://docs.docker.com/desktop/setup/install/linux/)
- Ubuntu: [Install on Ubuntu](https://docs.docker.com/desktop/setup/install/linux/ubuntu/)
- Debian: [Install on Debian](https://docs.docker.com/desktop/setup/install/linux/debian/)
- Fedora: [Install on Fedora](https://docs.docker.com/desktop/setup/install/linux/fedora/)
- Arch: [Install on Arch Linux](https://docs.docker.com/desktop/setup/install/linux/archlinux/)
- RHEL: [Install on RHEL](https://docs.docker.com/desktop/setup/install/linux/rhel/)

Verify installation:

```bash
docker --version
```

Expected: prints a version string

![Docker version](/user-guide/images/image-linux-2.png)

---

### 3. Sign in to the dashboard and create a node 📊

1. Register and sign in: [neuralpro.net](https://www.neuralpro.net/)

2. Open the dashboard and create a node

![Dashboard create](/user-guide/images/image-linux-3.png)

---

### 4. Create and start the node following the official guide 🚀

#### Step A — Choose machine architecture 🧩

Select the correct architecture when creating the node.

![Choose arch](/user-guide/images/image-linux-4.png)

#### Step B — Choose CPU usage percentage 📈

Set the percentage of CPU computing power to allocate.

![Choose CPU percent](/user-guide/images/image-linux-5.png)

#### Step C — Pull the official image 📥

Method 1 — Copy your personalized command:

1) Click the copy button

![Copy pull cmd](/user-guide/images/image-linux-6.png)

2) Paste into terminal and run

![Paste pull cmd](/user-guide/images/image-linux-7.png)

Method 2 — Manually pull in terminal:

```bash
docker pull neuralpro/neuralpro-amd:v1
```

![Pull image result](/user-guide/images/image-linux-8.png)

#### Step D — Start the container ▶️

Method 1 — Copy your personalized start command:

1) Click the copy button

![Copy run cmd](/user-guide/images/image-linux-9.png)

2) Paste into terminal and run

![Paste run cmd](/user-guide/images/image-linux-10.png)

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

![Run container](/user-guide/images/image-linux-11.png)

#### Step E — Wait for the node to connect ⏳

![Waiting](/user-guide/images/image-linux-12.png)

#### Step F — Connection completed ✅

![Connected](/user-guide/images/image-linux-13.png)

