```mermaid
flowchart LR
  users[Users and Browsers] -->|HTTP 80| pip
  admin[Admin and DevOps] -->|SSH 22| pip

  subgraph AZ[Azure]
    subgraph RG[Resource Group]
      pip[Public IP Address]
      nsg[Network Security Group]
      subgraph VNET[Virtual Network 10.0.0.0/16]
        subgraph SUBNET[Subnet 10.0.1.0/24]
          nic[Network Interface]
          vm[Ubuntu Linux VM]
        end
      end
    end
  end

  pip --> nic
  nic --> vm
  nsg --> nic
```
