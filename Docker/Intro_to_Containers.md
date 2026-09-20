# Containers and Docker

### Why use containers?
Containers encapsulted all the dependencies and configuration necessary to run whatever application. From the outside, they all lokk the same and are all run(almost) the same way. This leads to among others:
- Simplified setup
- Portability
- Consistent environments
- Isolation
- Efficiency
- Better resource control
- Easily scalable applications

### Containers and Virtual Machines (VM)
- Virtual Machines requires: 
Hardware Infrastructure, Host OS, Hypervisor, (Dependencies, Code, packaged OS)
- Containerization requires:
Hardware Infrastructure, Host OS, Container Engine, (Dependencies, Code)

| Feature | Virtual Machine | Docker Containers | 
| ------- | -------- | -------- |
| Isolation | Strong isolation: Each VM has its own OS, provideing complete isolation | Process-level isolation: Container share the host OS kernel |
| Size/Overhead | Larger: VMs have larger footprint due to the guest OS and virtual hardware | Lightweight: Containers have minimal overhead, as they share the kernel |
| Portability | Less Portable: VMs can be tied to specific hypervisors and guest OS configurations | Highly portable:Containers are platform-agnostic and run consistently |

When to use VMs:
- You need strong isolation between different environments
- Dealing with legacy applications that might not be easily containerized
- You want to replicate a complete system environment for testing or development
When to use Docker Containers:
- You're building modern, cloud-native applications using microservices architecture
- You need to scale your application quickly and efficiently
- Portability across different environments is a top priority

### Docker Components
Docker Client:
- Docker CLI
- API Calls
Docker Host:
- REST API
- Docker Daemon
- Containers
- Image Cache 
Image Registry:
- Retrieve images
- Store Docker images

Running a container from an image:
1. Issue `docker run` in the CLI
2. CLI sends a request to the host's REST API
3. Docker Host checks if the image is present in the local cache
4. If not, it downloads it from the image registry
5. Docker Host instantiates a new container based on the image

Building and pushing an Image
1. Issue `docker build` in the CLI
CLI sends a request to the host's REST API
- This alos includes the respective Dockerfile and context
3. Docker Host builds the image according to the Dockerfile
4. Docker Host tags the image and stores it locally
5. Issue `docker push` command on the CLI