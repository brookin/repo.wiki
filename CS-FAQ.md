### 1. Failed to connect to raw.githubusercontent.com port 443

> Homebrew installation on Mac OS X Failed to connect to raw.githubusercontent.com port 443

解决：add the line to `/etc/hosts`

```
199.232.28.133 raw.githubusercontent.com
```

### 2. Python3.8 模块命名导致循环引用

> Fatal Python error: init_import_size: Failed to import the site module Python runtime state: initialized

原因：自定义的包名（etc: keyword）与 pip 引入的第三方包名冲突

解决：删除或修改 自定义场景中的冲突包名


### 3. 删除空行

tr
```
cat space_line.txt | tr -s "\n"
```
