**前置准备：**
[openssh安装启动说明文档](https://learn.microsoft.com/zh-cn/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui)

**代码实现**
```python
# -*- coding: utf-8 -*-

import time
import re

import ping3
import paramiko
from loguru import logger


class WindowSsh:

    def __init__(self, ip='10.94.212.150', port=22, user='root', password='Huawei12#$'):
        self.ip = ip
        self.port = port
        self.user = user
        self.password = password
        self._ssh = None

    def is_connect(self, timeout=0) -> bool:
        """
        判断服务器地址能否连接
        :param timeout: 判断延时，timeout秒未连接成功返回
        :return:bool
        """
        wait = 0
        if timeout == wait:
            result = ping3.ping(self.ip)
            if result is not None and result is not False:
                logger.info('服务器连接成功')
                return True

        for _ in range(timeout):
            result = ping3.ping(self.ip, timeout=0.01)
            # print(result)
            if result is not None and result is not False:
                print(f"\r连接成功: {wait}秒")
                logger.error('服务器连接成功')
                return True
            time.sleep(1)
            wait += 1
            print(f"\r等待连接: {wait}/{timeout}秒", end='')
        else:
            return False

        def cmd(self, command: str = '', is_result=True) -> str:
            self._connect()

        stdin, stdout, stderr = self._ssh.exec_command(command)
        result = f'执行了命令：{command}'
        if is_result:
            result = stdout.read().decode('gbk')
        self._ssh.close()
        return result

    def sftp_put(self, local_path: str, path: str):
        self._connect()
        sftp = self._ssh.open_sftp()
        sftp.put(local_path, path)
        sftp.close()
        self._ssh.close()
        return

    def sftp_get(self, path: str, local_path: str, ):
        self._connect()
        sftp = self._ssh.open_sftp()
        sftp.get(path, local_path)
        sftp.close()
        self._ssh.close()
        return

    def _connect(self):
        self._ssh = paramiko.SSHClient()
        self._ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        self._ssh.connect(self.ip, self.port, username=self.user, password=self.password)


if __name__ == '__main__':
    win = WindowSsh(ip='', port=22, user='', password='')
    print(win.cmd('ping 127.0.0.1'))
```