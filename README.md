# R 项目环境配置说明

## 依赖环境
- R 版本4.5.2
- renv 包（用于环境隔离）

## 复现步骤
1. 安装 R
2. 打开 RStudio，在项目目录下运行以下命令：
   ```r
   install.packages("renv")
   renv::restore()