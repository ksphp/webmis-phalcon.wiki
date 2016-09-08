### 安装Phalcon框架
https://phalconphp.com/zh/download

### 无法编译C的解决方法(阿里云ECS、腾讯云CVM)
```bash
# 编译时内存不足导致
gcc: internal compiler error: Killed (program cc1)

# 增加SWAP文件
dd if=/dev/zero of=/var/swapfile bs=1M count=2048

# 创建SWAP文件
mkswap /var/swapfile

# 激活SWAP文件
swapon /var/swapfile

# 查看SWAP
free -m

# 添加到fstab文件中让系统引导时自动启动
echo "/var/swapfile swap swap defaults 0 0" >>/etc/fstab

```

