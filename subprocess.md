
subprocess.check_output() 是一个简单的方法，用于执行命令并捕获其输出。它返回命令的输出，如果命令执行失败则引发 CalledProcessError。

```python
import subprocess  
output = subprocess.check_output(['ls', '-l'])  
print(output)
```

subprocess.Popen() 提供了一个更通用的接口，允许你更详细地控制子进程的执行。你可以使用它来执行任何命令，并获取命令的输出、错误输出、进程ID等。
```python
import subprocess  
process = subprocess.Popen(['ls', '-l'], stdout=subprocess.PIPE)  
output, error = process.communicate()  
print(output)
```

