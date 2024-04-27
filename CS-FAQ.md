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

### 4. python2 vs python3 unicode

> Python 2 有 ASCII str() 类型，unicode() 是单独的，不是 byte 类型。在 Python 3，我们最终有了 Unicode (utf-8) 字符串，以及一个字节类：byte 和 bytearrays;由于 Python3.x 源码文件默认使用 utf-8 编码，所以使用中文就更加方便了：

python3默认是unicode，所以python3可以直接循环，但是python2不可以

```python3
text='中文测试'
for i in text:
    print(i)
```

同样的代码，在python3下运行就没有任何问题。python3强制unicode编码，就可以拆分成一个个汉字

```python2
# encoding=utf-8

text='中文测试'
text = unicode(text, 'utf-8')

# same as below
# text=u'中文测试'

for i in text:
    print(i)
```

python2

```bash
Python 2.7.16 (default, Aug 30 2021, 14:43:11)
[GCC Apple LLVM 12.0.5 (clang-1205.0.19.59.6) [+internal-os, ptrauth-isa=deploy on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> str = "我爱北京天安门"
>>> str
'\xe6\x88\x91\xe7\x88\xb1\xe5\x8c\x97\xe4\xba\xac\xe5\xa4\xa9\xe5\xae\x89\xe9\x97\xa8'
>>> str = unicode(str, 'utf-8')
>>> str
u'\u6211\u7231\u5317\u4eac\u5929\u5b89\u95e8'
>>> print(str)
我爱北京天安门
```

### 5. json 格式化

```json
{
    "name": "china",
    "area": "asia",
    "city": 36
}
```

用法 1

```bash
$ echo '{"name": "china", "area": "asia", "city": 36}' | python -m json.tool
{
    "name": "china",
    "area": "asia",
    "city": 36
}


$ echo '{"name": "china", "area": "asia", "city": 36}' | python -m json.tool | pygmentize -l json
{
    "name": "china",
    "area": "asia",
    "city": 36
}
```

<img width="824" alt="image" src="https://github.com/brookin/repo/assets/29767879/2c7b1c93-ca98-4e18-b341-7e9e554be682">


用法 2

```
$ echo '{"name": "china", "area": "asia", "city": 36}' > /tmp/test.json

# 作为标准输入
$ python -m json.tool < /tmp/test.json
{
    "name": "china",
    "area": "asia",
    "city": 36
}

# 直接作为参数
$ python -m json.tool /tmp/test.json
{
    "name": "china",
    "area": "asia",
    "city": 36
}
```

### 6. mac 软件安装路径

Mac 系统自带的 python 环境默认启动路径在：/usr/bin
用户安装的 python 环境默认启动路径在：/usr/local/bin