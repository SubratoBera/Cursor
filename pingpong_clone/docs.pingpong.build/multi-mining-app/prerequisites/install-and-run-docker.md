# Install and Run Docker

## What is Docker?&#x20;

Docker is a platform that allows developers to package applications and their dependencies into a container. Containers are lightweight, standalone, and include everything needed to run an application, ensuring that it works the same across different environments. This makes it easier to develop, deploy, and manage applications consistently.

Learn more about Docker [here](https://docs.docker.com/get-started/docker-overview/).

## Why does our Multi-Mining App need to install and run Docker?

* **Consistency**: Docker ensures that our Multi-Mining App runs consistently across different devices and environments, reducing potential setup issues.&#x20;
* **Isolation**: By using Docker, the app runs in its own isolated environment, avoiding conflicts with other software on your computer.&#x20;
* **Ease of Use**: Docker simplifies the installation process, bundling all necessary components together, so you can get started with mining quickly.

## Docker Requirements

1. **Hardware Requirements**

<table data-header-hidden><thead><tr><th width="298"></th><th></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Operating System</strong></td><td><strong>Processor</strong></td><td><strong>Memory</strong></td><td><strong>Free Disk Space</strong></td></tr><tr><td>Mac (macOS 13 and above)</td><td>Intel 9th Gen and M-series</td><td>8GB and more</td><td>100GB and more</td></tr><tr><td>Windows (Windows 10 and above)</td><td>4-core processor and better</td><td>8GB and more</td><td>100GB and more</td></tr><tr><td>Linux (Ubuntu 22.04 or above / Debian 11 and above)</td><td>4-core processor and better</td><td>8GB and more</td><td>100GB and more</td></tr></tbody></table>

2. **Version Requirements**

* Our Multi-Mining App requires **Docker v24.0.0 or higher,** which corresponds to **Docker Desktop v4.20.0 and above**.

## Install and Run Docker

{% embed url="<https://docs.docker.com/desktop/install/mac-install/>" %}

{% content-ref url="install-and-run-docker/on-windows" %}
[on-windows](https://docs.pingpong.build/multi-mining-app/prerequisites/install-and-run-docker/on-windows)
{% endcontent-ref %}

{% content-ref url="install-and-run-docker/on-linux" %}
[on-linux](https://docs.pingpong.build/multi-mining-app/prerequisites/install-and-run-docker/on-linux)
{% endcontent-ref %}

## How to Check Your Docker Version:

* Open your terminal, type the following command and press Enter:

```
docker version
```

* In the output, look under the **Server** section to find your Docker version.
