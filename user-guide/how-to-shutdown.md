# 🔌 How to Shutdown

## 🛑 Simple Shutdown

Enter the following command in the terminal to stop the container:

```bash
docker stop neuralpro-integrated
```

![image-windows-close](/user-guide/images/image-windows-close.png)

## 🗑️ Complete Removal

### 📍 Step 1: Stop the Container

Enter the following command in the terminal to stop the container:

```bash
docker stop neuralpro-integrated
```

![image-windows-close](/user-guide/images/image-windows-close.png)

### 📍 Step 2: Remove the Container

Enter the following command in the terminal to remove the container:

```bash
docker rm neuralpro-integrated
```

![image-windows-rm](/user-guide/images/image-windows-rm.png)

### 📍 Step 3: Remove the Image

Enter the following command in the terminal to remove the image:

#### 💻 AMD (MacOS Intel chip/Windows/Linux)

```bash
docker rmi neuralpro/neuralpro-amd:v1
```

![image-windows-rm](/user-guide/images/image-windows-rmi.png)

#### 🖥️ ARM (MacOS M chip/Windows/Linux)

```bash
docker rmi neuralpro/neuralpro-arm:v1
```

![image-macos-rmi](/user-guide/image-macos-rmi.png)
