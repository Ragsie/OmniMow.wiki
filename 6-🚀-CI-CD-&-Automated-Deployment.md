
The project utilizes a **GitHub Actions** workflow to automatically cross-compile (via QEMU) multi-architecture Docker images (ARM64 and AMD64). 

### How it works:
1. **Push:** When code is pushed to the `main` branch or a release tag is created.
2. **Build:** GitHub automatically builds the AI vision and ROSbridge containers.
3. **Deploy:** The containers are pushed directly to Docker Hub. 

The main brain (Radxa Dragon Q6A) runs a simplified `docker-compose.yml` that pulls these pre-built images. This setup eliminates the need to compile heavy C++ or Python packages on the Orange Pi's limited hardware, saving time and resources.