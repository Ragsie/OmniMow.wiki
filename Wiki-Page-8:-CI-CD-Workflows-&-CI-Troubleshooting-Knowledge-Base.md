### 8.1 Multi-Container Parallel Build Matrix (`docker_build.yml`)
To build all five microservices for the ARM64 platform in parallel, OmniMow uses a highly automated GitHub Actions workflow utilizing a build matrix and layer caching to prevent build timeouts under QEMU:

```yaml
name: OmniMow Docker Build and Release

on:
  push:
    branches: [ "main" ]

jobs:
  build-images:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    strategy:
      fail-fast: false
      matrix:
        service: [stereo_vision, depth_fusion, docking_control, app_backend, rosbridge_websocket]
    steps:
    - name: Checkout Code
      uses: actions/checkout@v4

    - name: Convert Repository Path to Lowercase
      run: |
        echo "REPO_LC=${GITHUB_REPOSITORY,,}" >> ${GITHUB_ENV}

    - name: Set up QEMU (ARM64 emulation)
      uses: docker/setup-qemu-action@v3

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Log in to GHCR
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Build and Push ${{ matrix.service }}
      uses: docker/build-push-action@v5
      with:
        context: ./${{ matrix.service }}
        platforms: linux/arm64
        push: true
        tags: ghcr.io/${{ env.REPO_LC }}/${{ matrix.service }}:latest
        cache-from: type=gha
        cache-to: type=gha,mode=max
```

### 8.2 CI Troubleshooting & Resolution Log (Knowledge Base)

Here are the 5 major pipeline issues resolved during the development of OmniMow’s build and test workflows:

#### 1. QEMU ARM64 libc-bin Segmentation Fault
*   **Symptom:** During QEMU ARM64 cross-compilation on GitHub, the build failed with `qemu: uncaught target signal 11 (Segmentation fault) - core dumped` inside the `libc-bin` package configuration phase.
*   **Cause:** The emulated execution of `ldconfig` (which updates library paths inside Ubuntu/Debian) crashed under QEMU's thread management translator on x86 host machines.
*   **Resolution:** Implemented an dynamic **`ldconfig-hack`** directly inside the Dockerfiles. Before package installation, the actual `ldconfig` is temporarily swapped with `/bin/true` (which bypasses the command instantly and returns success). Once installation completes, the real `ldconfig` is restored and executed safely:
    ```dockerfile
    # Bypass ldconfig during apt installation to prevent QEMU segfault
    RUN [ -f /sbin/ldconfig ] && mv /sbin/ldconfig /sbin/ldconfig.real && ln -s /bin/true /sbin/ldconfig || true
    RUN apt-get update && apt-get install -y <packages> && rm -rf /var/lib/apt/lists/*
    RUN [ -f /sbin/ldconfig.real ] && rm /sbin/ldconfig && mv /sbin/ldconfig.real /sbin/ldconfig && ldconfig || true
    ```
    Additionally, the QEMU setup action was upgraded to `@v3` to enforce the stable QEMU v8+ emulating motor.

#### 2. GHCR Uppercase Repository Name Refusal
*   **Symptom:** The workflow build step aborted with: `invalid tag "ghcr.io/Ragsie/OmniMow/app_backend:latest": repository name must be lowercase`.
*   **Cause:** Docker registries and GHCR strictly refuse registry paths containing uppercase letters. The default GitHub variables `${{ github.repository }}` returned `Ragsie/OmniMow` containing capital letters.
*   **Resolution:** Added a dedicated Bash step using lowercase translation operators (`${GITHUB_REPOSITORY,,}`) to cast the path to lowercase, exporting it into the global pipeline environment as `REPO_LC` before triggering the build step.

#### 3. GHCR Push Denied (Permissions Error)
*   **Symptom:** Push attempts returned: `denied: installation not allowed to Create organization package`.
*   **Cause:** The default security scope of GitHub’s `GITHUB_TOKEN` is set to read-only for security reasons. It lacks authorization to create or overwrite package artifacts inside GHCR.
*   **Resolution:** Declared an explicit `permissions` block within the workflow definition under the build job, granting write access to the package registry:
    ```yaml
    permissions:
      contents: read
      packages: write
    ```

#### 4. Setup-Python Package Cache Crash in Monorepo
*   **Symptom:** `code_check.yml` failed with `No file in /home/runner/work/OmniMow/OmniMow matched to [**/requirements.txt or **/pyproject.toml]`.
*   **Cause:** Enabling `cache: 'pip'` inside `setup-python` forced the runner to search for a global Python requirements/project file in the repository root directory. Since OmniMow is structured as a monorepo with multiple independent services containing local configurations, this search failed.
*   **Resolution:** Removed the `cache: 'pip'` constraint from the `code_check.yml` Python setup action, allowing Python static quality tests (Flake8) to execute normally.

#### 5. Missing ROS 2 Dependencies in Docking Control Container
*   **Symptom:** `docking_control` image compilation failed with `Unable to locate package python3-rclpy` and multiple missing geometry and sensor package errors.
*   **Cause:** The original Dockerfile used a plain, raw `ubuntu:24.04` image as a base. This image lacks any pre-configured ROS 2 package sources, and the package names were incorrect for typical debian package installations.
*   **Resolution:** Migrated the container's base image to the official, pre-configured **`ros:humble-ros-base-jammy`**. This base image comes pre-loaded with stable ARM64 binaries of `rclpy`, `geometry_msgs`, and `sensor_msgs`, simplifying the Dockerfile so that it only needs to install `ros-humble-nav2-msgs` over apt.

---