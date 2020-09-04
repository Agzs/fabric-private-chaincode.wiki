目前问题：镜像已成功制作，但是示例代码尚未调通

注意：go get 翻墙需要设置goproxy, 并且`GO111MODULE=on`

编译fabric-v1.4.3版本的源码时，报错如下:
```
github.com/hyperledger/fabric/core/chaincode/shim: module github.com/hyperledger/fabric@latest found (v2.1.1+incompatible), but does not contain package github.com/hyperledger/fabric/core/chaincode/shim
```
上述版本不匹配的原因是因为`GO111MODULE=on`，go mod自动找包，解决方法是在编译前：`export GO111MODULE=off`

**如果只是想安装体验FPC，请直接阅读第三部分**

本文安装流程，参考[README](https://github.com/Agzs/fabric-private-chaincode/blob/concept-release-1.0/README.md)

### 一、配置安装Fabric

安装、配置、部署Fabric相关操作步骤，详见 [Fabric-samples](https://github.com/Agzs/fabric-samples/wiki)

### 二、安装SGX

安装、配置、运行SGX的相关操作步骤以及安装包，详见 [BaiduYun](https://pan.baidu.com/s/11Pg11arw5HcZEFP-LpTr1Q)

关于IAS认证服务，目前暂时不考虑

### 三、搭建开发环境

支持两种开发环境的搭建，下面分别介绍：
- 基于Docker container的开发环境
- 基于local system的开发环境

#### 3.1 基于Docker container的开发环境

1. 命令行进入项目目录，切换为release-1.0分支

2. 编译容器镜像
```
cd utils/docker
make dev
```

上述指令可能会报错，比如“i/o timeout”，这是由于墙的问题，需要设置goproxy如下，然后重新`make dev`
```
export GO111MODULE=on
export GOPROXY=https://goproxy.cn
```

3. 查看镜像`docker images`

```
REPOSITORY                                  TAG                 IMAGE ID            CREATED             SIZE
hyperledger/fabric-private-chaincode-dev    cr1.0.1             912645f1c67f        19 seconds ago      1.83GB
hyperledger/fabric-private-chaincode-dev    latest              912645f1c67f        19 seconds ago      1.83GB
hyperledger/fabric-private-chaincode-base   cr1.0.1             112de60e000f        3 hours ago         591MB
hyperledger/fabric-private-chaincode-base   latest              112de60e000f        3 hours ago         591MB
ubuntu                                      bionic              6526a1858e5d        4 days ago          64.2MB

REPOSITORY                                      TAG                 IMAGE ID            CREATED             SIZE
hyperledger/fabric-private-chaincode-dev        cr1.0.1             24adedf2e531        3 days ago          1.94GB
hyperledger/fabric-private-chaincode-ccenv      cr1.0.1             a9b9ec64d075        3 days ago          593MB
hyperledger/fabric-private-chaincode-base       cr1.0.1             a9b9ec64d075        3 days ago          593MB
hyperledger/fabric-private-chaincode-base       latest              a9b9ec64d075        3 days ago          593MB

```

4. 运行使用
```
cd utils/docker
make run
# 进入容器后，执行以下指令
export GO111MODULE=on
make godeps
cp -r /protject/src/
```
Create, build and test your first private chaincode with this [tutorial](https://github.com/Agzs/fabric-private-chaincode/blob/concept-release-1.0/examples/README.md)

5. -（可选）镜像的备份与恢复

注：此处的镜像备份好像用处不大，原因是拷贝到目的主机上以后，重新加载运行镜像，好像也得重新根据源码编译
```bash
# 将上述Docker镜像存储到fabric-images文件中
docker save $(docker images | grep fabric-private-chaincode | awk '{print $1}') -o fabric-private-chaincode-images

# 连同源码一同打包
fabric-private-chaincode-offline-install
├── fabric-private-chaincode-images
└── fabric-private-chaincode.tar.gz

# 压缩文件
tar zcvf fabric-private-chaincode-offline-install.tar.gz fabric-private-chaincode-offline-install

# 若需要多机部署，则通过下列命令将其分发到其他机器，比如
scp fabric-private-chaincode-offline-install.tar.gz root@119.45.39.161:~

# 在119.45.39.161解压
tar -zxvf fabric-private-chaincode-offline-install.tar.gz

# 进入目录，加载docker镜像，解压源码
cd fabric-private-chaincode-offline-install
docker load -i fabric-private-chaincode-images

# 进入目录，解压源码，重新编译
tar xzvf fabric-private-chaincode.tar.gz -C /root/go/src/github.com/hyperledger-labs/
cd /root/go/src/github.com/hyperledger-labs/fabric-private-chaincode/utils/docker
make dev
```

#### 3.2 基于local system的开发环境
该过程比较复杂繁琐，详细安装步骤详见[本机安装](https://github.com/Agzs/fabric-private-chaincode/blob/concept-release-1.0/README.md#option-2-setting-up-your-system-to-do-local-development)
