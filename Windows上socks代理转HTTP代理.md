1. SSH登录VPS
   ```bash
   $ ssh -CfNg -D <local-socks-port> username@remotehost
   ```
   * N: 不执行远程命令
   * f: 后台运行
   * D: 指定本地端口，用于转发

2. 安装并配置`Privoxy`，在配置文件中编辑以下行
    ```
    forward-socks5 / 127.0.0.1:7070 .
    ```
    Privoxy默认端口是`8118`

   