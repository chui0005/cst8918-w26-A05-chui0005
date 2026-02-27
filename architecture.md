```mermaid
flowchart LR
  user[Users] -->| HTTP 80| pip
  Admin[Users] -->|SSH 22 | pip

  subgraph AZ[Azure]
    subgraph RG[Resource Group]
      pip[Public IP Address]
      nsg[Network Security Group]
      vm[Ubuntu Linux VM]
    end
  end

  pip --> nsg
  nsg --> vm
```

