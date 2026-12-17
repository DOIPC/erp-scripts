# erp-scripts
独立的 ERP 安装/部署脚本仓库

### Docker 运行项目（推荐使用一键部署脚本）

> [!NOTE]
> **先决条件**
> - 已安装 Docker 并正常运行
> - 已创建 Docker 数据持久化根目录（可选，脚本会自动创建子目录）：  
>   - Windows: `D:\VolumesDocker`  
>   - Linux: `~/docker-volumes`  
> - 脚本支持自动选择数据库（PostgreSQL / MySQL / SQL Server）并创建所需目录

#### 脚本部署（推荐）

脚本功能：
- 自动创建 Docker 网络（`my-network`）
- 可选数据库类型（PostgreSQL 默认、MySQL/MariaDB、SQL Server）
- 可选是否删除旧数据
- 自动等待数据库就绪
- MySQL 分支可选自动安装 phpMyAdmin
- 自动拉取并启动 Erp.WebAPI 容器
- 部署完成后可选设置容器开机自启

**Linux / macOS（bash）**

从 Gitee 下载并执行：

```bash
# 下载脚本并自动执行
bash <(curl -fsSL https://gitee.com/doipc/erp-scripts/raw/main/deploy.sh)
```

```bash
# 下载脚本到本地
wget https://gitee.com/doipc/erp-scripts/raw/main/deploy.sh -O deploy.sh

# 执行
bash deploy.sh
```

或从 GitHub 下载：

```bash
# 下载脚本并自动执行
bash <(curl -fsSL https://raw.githubusercontent.com/doipc/erp-scripts/main/deploy.sh)
```

```bash
# 下载脚本到本地
wget https://raw.githubusercontent.com/doipc/erp-scripts/main/deploy.sh -O deploy.sh

# 执行
bash deploy.sh
```

**Windows（PowerShell）**

```powershell
# 下载脚本并自动执行
irm https://gitee.com/doipc/erp-scripts/raw/main/deploy.ps1 | iex
```

```powershell
# 下载脚本到本地
Invoke-WebRequest -Uri "https://gitee.com/doipc/erp-scripts/raw/main/deploy.ps1" -OutFile deploy.ps1

# 执行
powershell -ExecutionPolicy Bypass -File .\deploy.ps1
```
