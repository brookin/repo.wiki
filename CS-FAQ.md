### 1. Failed to connect to raw.githubusercontent.com port 443

> Homebrew installation on Mac OS X Failed to connect to raw.githubusercontent.com port 443

解决：add the line to `/etc/hosts`

```
199.232.28.133 raw.githubusercontent.com
```

### 2. 删除空行

    cat space_line.txt | tr -s "\n"


### 3. mac 软件安装路径

自带的 python 环境默认启动路径：`/usr/bin`

用户安装的 python 环境默认启动路径：`/usr/local/bin`
