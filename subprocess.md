# subprocess
subprocess 模块中两个常用的函数，它们都用于执行外部命令或程序。
***

### subprocess.check_output() 
是一个简单的方法，用于执行命令并捕获其输出。它返回命令的输出，如果命令执行失败则引发 CalledProcessError。

```python
import subprocess  
output = subprocess.check_output(['ls', '-l'])  
print(output)
```

### subprocess.Popen()
提供了一个更通用的接口，允许你更详细地控制子进程的执行。你可以使用它来执行任何命令，并获取命令的输出、错误输出、进程ID等。
```python
import subprocess  
process = subprocess.Popen(['ls', '-l'], stdout=subprocess.PIPE)  
output, error = process.communicate()  
print(output)
```

### 区别
1. 输出捕获: subprocess.check_output() 直接返回输出，而 subprocess.Popen() 需要你明确地捕获输出（通过 stdout 和 stderr 参数）。
2. 错误处理: subprocess.check_output() 在命令失败时会引发异常，而 subprocess.Popen() 需要你检查返回的退出码或检查错误输出。
3. 灵活性: subprocess.Popen() 提供了更多的选项和更大的灵活性，允许你控制输入、输出和错误处理，以及设置超时等。
4. 阻塞 vs 非阻塞: subprocess.check_output() 默认是阻塞的，直到命令完成。而 subprocess.Popen() 默认是非阻塞的，允许你与其他代码并行执行。
5. 返回值: subprocess.check_output() 返回命令的输出，而 subprocess.Popen() 返回一个进程对象，你可以从中获取更多信息。
6. 异常处理: 使用 subprocess.check_output() 时，如果命令失败，你需要捕获并处理异常。使用 subprocess.Popen() 时，你可以检查进程的退出码或错误输出，并根据需要处理。

