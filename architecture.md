```mermaid
flowchart LR
  user[Users and Admin] -->|SSH 22 / HTTP 80| pip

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

