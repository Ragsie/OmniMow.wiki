
The project utilizes a **GitHub Actions** workflow to automatically cross-compile (via QEMU) multi-architecture Docker images (ARM64 and AMD64). 

### How it works:
1. **Push:** When code is pushed to the `main` branch or a release tag is created.
2. **Build:** GitHub automatically builds the YOLO, ToF, and ROSbridge containers.
3. **Deploy:** The containers are pushed directly to Docker Hub. 

The main brain (Raspberry Pi) runs a simplified `docker-compose.yml` that pulls these pre-built images. This setup eliminates the need to compile heavy C++ or Python packages on the Pi's limited hardware, saving time and resources.