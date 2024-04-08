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