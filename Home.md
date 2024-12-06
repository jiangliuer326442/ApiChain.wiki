https://github.com/user-attachments/assets/ccb21dc1-ed3c-4ed6-8e35-2d7f52e4b70b

ApiChain是一款基于版本迭代和项目视角的接口测试和文档生成软件，相比于postman这样的外来品，ApiChain 更“懂”你。APIChain拥有如下特色：

1. 按迭代产出接口文档，按项目汇总迭代相关接口，迭代文档可生成本机内网ip的链接地址实时共享，也可导出成html、markdown等格式；
2. 环境变量支持全局、项目、迭代三个层面；
3. 支持更多类型的随机入参；
4. 支持URL路径类型的入参的测试和文档生成；
5. 可将请求返回的header、cookie信息纳入接口文档；
6. 可将一系列接口的调用入参和返回串联起来调用接口，做成可重复运行的单测用例，甚至包括使用前面步骤返回的cookie、header里的信息；
7. 迭代单测用例可合并到项目，用于项目的回归测试；
8. 纯内网，无需连接互联网；
9. 可将迭代关联的一系列需求文档、ui设计文档的链接以及数据库变动、配置中心变动等信息汇总在这个迭代接口文档里；

🔥🔥🔥如果你也认可Ta更“懂”你，不妨 [[点击这里给个star](https://github.com/jiangliuer326442/ApiChain)](https://github.com/jiangliuer326442/ApiChain) 支持一下呗 (*￣︶￣)💋💋💋

## 软件下载

基于Electron跨平台开发，可根据你的平台下载源码自行编译，也可直接使用我们这里编译好的

windows 平台：[[ApiChain_windows_1.0.7.zip](https://github.com/jiangliuer326442/ApiChain/releases/download/v1.0%2C7/ApiChain_windows_1.0.7.zip)](https://github.com/jiangliuer326442/ApiChain/releases/download/v1.0%2C7/ApiChain_windows_1.0.7.zip)

linux 平台：[[ApiChain_linux_1.0.7.zip](https://github.com/jiangliuer326442/ApiChain/releases/download/v1.0%2C7/ApiChain_linux_1.0.7.zip)](https://github.com/jiangliuer326442/ApiChain/releases/download/v1.0%2C7/ApiChain_linux_1.0.7.zip)

mac平台请下载源码自行编译，编译方法参照 从源码编译 部分

**mac 如果遇到无法打开应用的情况，在终端执行命令`sudo spctl --master-disable` 后即可正常打开 **

## 简介

* 按照项目、文件夹管理我们的接口

  [[在迭代内点击发送请求，可以使用我们给这个迭代设置的环境变量，这些环境变量可以对这个迭代内涉及的全部项目或者某个项目有效。](https://gitee.com/onlinetool/mypostman/wikis/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F)](https://gitee.com/onlinetool/mypostman/wikis/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F)

![image-20240706090322612](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-18_17-15-21.png)

- 发送网络请求

  [[发送网络请求时，可以使用我们给特定环境设置的环境变量，这些环境变量分为全局有效、特定项目有效、特定版本迭代有效、迭代内特定项目有效。](https://gitee.com/onlinetool/mypostman/wikis/%E5%8F%91%E9%80%81%E7%BD%91%E7%BB%9C%E8%AF%B7%E6%B1%82)](https://gitee.com/onlinetool/mypostman/wikis/%E5%8F%91%E9%80%81%E7%BD%91%E7%BB%9C%E8%AF%B7%E6%B1%82)

![image-20240706090456589](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-18_17-33-57.png)

* 接口详情页

  可以查看我们接口的入参和返回示例、接口说明、字段含义说明等

![image-20240706090456589](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-18_17-17-17.png)

![image-20240706090456590](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-19_09-54-55.png)

* 接口文档页

  以迭代为单位，生成接口文档，可以标注一些这个迭代的注意事项，可导出分享，也可直接通过浏览器共享页面。

  [[mock服务器：前端在本地开发阶段，可以不必调用测试环境接口，而是调用接口文档地址的接口，返回文档中配置的mock数据，以此来画界面。](https://gitee.com/onlinetool/mypostman/wikis/mock%E6%9C%8D%E5%8A%A1%E5%99%A8)](https://gitee.com/onlinetool/mypostman/wikis/mock%E6%9C%8D%E5%8A%A1%E5%99%A8)

![image-20240706090943885](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-18_17-23-36.png)

![image-20240706090943886](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-19_09-57-35.png)

* 迭代单测页

  [[把这个迭代涉及的一系列接口入参和返回串联起来调用，就构成了这个迭代接口的一个测试用例。这些一系列的步骤之间可以顺序自动执行，也可以执行到某一步暂停下来，等待你手动按下继续执行的按钮。](https://gitee.com/onlinetool/mypostman/wikis/%E7%BC%96%E5%86%99%E8%BF%AD%E4%BB%A3%E5%8D%95%E6%B5%8B%E7%94%A8%E4%BE%8B)](https://gitee.com/onlinetool/mypostman/wikis/%E7%BC%96%E5%86%99%E8%BF%AD%E4%BB%A3%E5%8D%95%E6%B5%8B%E7%94%A8%E4%BE%8B)

  若某个测试用例执行失败，可以点击请求地址跳转到发送请求的页面，可以重复发送单测的请求，用来复现并调试bug。

![image-20240706091153839](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-18_18-04-42.png)

![image-20240706091217351](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-18_18-06-42.png)

* 填写单测参数

  我们迭代编写单测入参和断言支持大量常用的情景输入，如引起前面步骤的数据，读取项目环境变量数据等，变量支持随机字符串（uuid）、随机整数、当前时间，甚至使用 **eval** 函数自定义您对数据的处理逻辑。这样设计出来的单测，只要接口未做变更，未来无需修改可反复执行。用于迭代的测试以及项目回归测试。

![image-20240706091305806](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/image-20240706091305806.png)

- 项目接口管理 & 单测列表页

  [[迭代结束被关闭时候，这个迭代涉及的所有项目的接口会合并到对应的项目中，点击该项目可以查看这个项目所有的接口名称、含义、字段和返回值说明。你也可以把这个迭代认为值得回归测试的单测用例保留到相关的项目中，用于对项目的回归测试。](https://gitee.com/onlinetool/mypostman/wikis/%E4%BB%8E%E8%BF%AD%E4%BB%A3%E5%88%B0%E9%A1%B9%E7%9B%AE)](https://gitee.com/onlinetool/mypostman/wikis/%E4%BB%8E%E8%BF%AD%E4%BB%A3%E5%88%B0%E9%A1%B9%E7%9B%AE)

![image-20240706091305807](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-19_10-03-05.png)

项目的每个单测用例，都可以有自己的环境变量，这些环境变量属于这个单测一系列步骤的共享数据。

![image-20240706091305808](https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/Snipaste_2024-11-19_10-09-17.png)

## 从源码编译

版本依赖：

- nodejs：v20.12.2
- electron：26.2.4

1. 安装 & 配置 yarn

```cmd
npm install -g yarn
yarn config set ELECTRON_MIRROR https://registry.npmmirror.com/-/binary/electron/
yarn config set ELECTRON_BUILDER_BINARIES_MIRROR https://registry.npmmirror.com/-/binary/electron-builder-binaries/
yarn config set registry https://registry.npmmirror.com/
```

2. 下载依赖包

```cmd
yarn
```

3. 生成可执行文件

```cmd
yarn package
```

##

## 与作者交互

您对软件有任何批评建议，可以加我微信沟通，二维码如下：

<img src="https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/image-20240619222612484.png" width="50%" />

软件目前所有功能均不收费，无需连接外部网络即可使用。如果觉得帮到了你，可以不吝打赏一个鸡腿哦，打赏二维码如下：

<img src="https://raw.githubusercontent.com/jiangliuer326442/ApiChain/refs/heads/main/doc/images/image-20240619222828912.png" width="50%" />