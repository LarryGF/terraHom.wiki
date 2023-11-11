# Pre-Requisites

Before starting on your journey there are some concepts you need to know as well as some preparations necessary before we can start having fun!

- [Pre-Requisites](#pre-requisites)
  - [Terminology 📖](#terminology-)
  - [Pre-deployment 🚀](#pre-deployment-)
    - [Basic node setup 🛠](#basic-node-setup-)
      - [Control Node](#control-node)
      - [Managed Nodes](#managed-nodes)
        - [Domain and public IP](#domain-and-public-ip)
    - [Storage 🛠](#storage-)
    - [VPN Setup 🛠](#vpn-setup-)
      - [Obtaining the VPN config](#obtaining-the-vpn-config)

## Terminology 📖

- **Control Node:** Your local computer. Most actions are executed from here.
- **Managed Nodes:** These are your [Kubernetes](https://kubernetes.io/) cluster nodes where services are deployed.
  - **Master node(s):** The control plane for your Kubernetes cluster. This is where the cluster's management functions take place.
  - **Agent node(s):** Worker nodes where most services run.
  - **Storage node(s):** Can be either `master` or `agent` nodes. Represents nodes with attached external storage.

## Pre-deployment 🚀

### Basic node setup 🛠

Ensure you follow these steps in sequence before proceeding further, as they are crucial for the automation to work seamlessly.

#### Control Node

- Install [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) (only required if you're planning to use the playbooks, see more in the [Install section](./Install_2-Install)).
- Install [Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) (only required if you're not planning to use `homControl`, see more in the [Install section](./Install_2-Install)).
- Install [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/).

#### Managed Nodes

- Flash/Install [Debian GNU/Linux 11 (bullseye)](https://www.debian.org/) on the nodes (depending on your node's CPU you might need to flash an `amd64` or `arm64` image).
- Connect the node to your network.
- Set up password-less [SSH](https://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/) (this step is done from your `Control node`):

  ```bash
  ssh-copy-id {your username}@<NODE_IP>
  ```

  - It is strongly recommended that you use the same username in your `Control node` and your `Managed nodes`. [Ansible playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html) will also make changes on your local filesystem, so avoid unnecessary privilege escalation.
  
- Add your user to the `sudo` group:

  ```bash
  # as root
  usermod -aG sudo {your username}
  ```

- Grant `sudoers` permission to run commands without a password:

  - Run:
  
    ```bash
    # as root
    visudo
    ```

  - Add or modify this line in the file:

    ```bash
    %sudo ALL=(ALL) NOPASSWD:ALL
    ```

  - Alternatively, you can directly edit `/etc/sudoers`.

- Ensure the `CD-ROM` entry in `/etc/apt/sources.list` is disabled to prevent system update failures.

- Create your free public domain for valid [SSL certificates](https://www.kaspersky.com/resource-center/definitions/what-is-a-ssl-certificate). If you don't want external access, check [this](#domain-and-public-ip).
  
  - DuckDNS (deprecated):
    - Register on duckdns.org.
    - Set up your subdomain and note down the subdomain and token.
  
  - DeSec:
    - Register on [DeSec](https://desec.io/).
    - Set up your domain and save your subdomain for later.
    - Create a wildcard record targeting your **public IP address** (Find it [here](https://www.whatsmyip.org/)).
    - Once set up, a service will be deployed to auto-update this IP.
    - In the webpage, go to `Token management`, create and note down your token.

- Direct your public IP to your cluster (might be limited if your ISP _NATs_ your public IP).
  
  - Achieve this by [Port Forwarding](https://nordvpn.com/blog/port-forwarding/) ports `80`/`443` on your router to your `Master node`'s IP.
  
  - If your IP is _NATed_, consider a static IP or deploy with self-signed certificates.
  
    - Test by forwarding port `8080` to your `Control node` and run:

      ```bash
      python -m http.server 8080
      ```
  
    - Access `http://{your public ip}:8080`. If there's an error and you've followed steps correctly, your IP might be `CG-NATed` by the ISP.

##### Domain and public IP

The main reasons for us to get a domain name are:

- To be able to automatically generate SSL certificates for our services and get rid of the browser notification that we're using insecure certificates
- In case you want to be able to share some (or all) of your services with friends or access them when away from home without having to deal with a VPN

There are measures in place to improve security and restrict access to your services from outside your network, but it's still a security risk so use it with caution and I strongly advise to leave anything sensitive exclusively on your private network.

If you already own a domain name or want to use a different solution for your free domain, you should be able to do it without having to deviate from the steps here.

If you are planning on deploying this on an [Air gapped environment](https://en.wikipedia.org/wiki/Air_gap_(networking)), a possible solution to achieve this result could be to create your domain, generate a wildcard certificate (*.{your_domain}) and to use that certificate in your cluster for all services (this alternative won't be covered in the documentation).

### Storage 🛠

This is only necessary if you want to use longhorn. *_*I don't recommend using longhorn for single node deployments*_.

- Attach your external hard drive(s) or create and format a partition on your `storage` node(s) and take note of the partition's names

If you're planning on adding any additional drives later that's totally fine, and they can be added manually from the Longhorn UI, or from ansible, only thing to keep in mind is that if you are planning on using Longhorn from the beginning, you should at least have one storage node so the correct Peristent Volume Claims get created and you won't risk losing any data.

### VPN Setup 🛠

Some modules (`rtorrent` for now), have a Wireguard VPN addon, in order for this to work you need to pass it the Wireguard config. The wireguard config will be stored as a Kubernetes secret and mounted in the container, you need to pass the contents of the config file as a `base64` encoded string, you can get this string by running:

```bash
cat wireguard.config | base64
```

and then adding to your `terraform.tfvars`:

```hcl
vpn_config = "{b64 encoded string}"
```

#### Obtaining the VPN config

Your VPN provider should have a config file available for you to use, it should be a simple Google Search away. If you don't have one already you can use [Proton VPN](https://protonvpn.com/https://protonvpn.com/) that offers a free plan and lets you easily download the Wireguard [config file](https://protonvpn.com/support/wireguard-configurations/).

If you are like me and are stuck with NordVPN for the foreseeable future, you would have realized already that there's no easy way to get the config file. That's why this repo has a `git submodule` under `scripts/NordVPN-Wireguard` that will let you generate the config file yourself. You can find the instructions on how to use it in the [README](./scripts/NordVPN-Wireguard/README.md).
