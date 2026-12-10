# Sun Baby Backend Platform (`sunbaby-backend-platform`)

Parent repository aggregating the **Spring Cloud platform infrastructure components** for the **Sun Baby English Student Management System** (ITS 2130 – Enterprise Cloud Architecture).

## Git Submodules
| Submodule | Repository | Role | Port |
|---|---|---|---|
| `sunbaby-config-server` | `https://github.com/Dmlehan/sunbaby-config-server.git` | Spring Cloud Config Server | `8888` |
| `sunbaby-eureka-server` | `https://github.com/Dmlehan/sunbaby-eureka-server.git` | Netflix Eureka Service Registry | `8761` |
| `sunbaby-api-gateway` | `https://github.com/Dmlehan/sunbaby-api-gateway.git` | Spring Cloud API Gateway | `8080` |

## Cloning with Submodules
```bash
git clone --recurse-submodules https://github.com/Dmlehan/sunbaby-backend-platform.git
```
Or, if already cloned without `--recurse-submodules`:
```bash
git submodule update --init --recursive
```

## Status
Repository and Git submodule structure initialized. Application implementation pending design approval.
