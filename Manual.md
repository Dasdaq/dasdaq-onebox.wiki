# Install
1. 安装 Docker 。确保您的开发环境中已经安装了Docker服务
2. 执行 `docker pull yuko/dasdaq-onebox`，将onebox镜像获取至本地 （您需要翻墙拉取docker镜像） 
3. 执行  
`docker run --rm --name dasdaq -d -p 8888:8888 -p 5500:5500 -p 5501:5501 -p 5502:5502 -p 5503:5503 -p 3000:3000 -p 9876:9876 -v /tmp/work:/work -v /tmp/eosio/data:/mnt/dev/data -v /tmp/eosio/config:/mnt/dev/config yuko/dasdaq-onebox  /bin/bash -c "dotnet run --project /home/dasdaq_eos/agent/Dasdaq.Dev.Agent.csproj"`

    **8888和9876是EOS测试链的端口，5500是OneBox API&UI端口，3000为Dasdaq Web的端口，请根据需要增加额外需要的端口映射。**

4. 使用浏览器访问 http://localhost:5500 ，即可启动测试链，进行上传合约、上传实例等操作

# 启动EOS测试链
1. 打开 https://localhost:5500 ，在首页检查EOS测试链状态，为 PendingLaunch 的状态时，您需要点击启动 EOS
2. 等待近1分钟
3. 状态变为 Launched 即测试链已经启动
4. 您可以访问 http://localhost:8888 的 EOS Node API 

# 配置EOS启动参数
1. 点击 OneBox 设置进入参数设置页面
2. 配置中包含了一组密钥，在OneBox中部署的智能合约、创建的账号均由该钱包创建，您可以将该私钥导入至钱包插件中。您也可以在启动EOS测试链前对这些参数进行修改 

# 上传部署EOS智能合约
1. 在首页点击EOS智能合约图标即可进入智能合约管理界面，在对合约进行管理前，请确保您已经启动了EOS测试链 
2. 进入后，您将看到已经部署的智能合约列表，以及智能合约的状态等信息。通常系统将会为您自动部署eosio.token合约，并从指定的git仓库下载初始的智能合约，您可以在OneBox里配置中，修改contracts字段以更改初始合约 
3. 您也可以点击“部署合约”按钮，部署一个新的合约，填写一个唯一的合约名称，并将该合约的cpp代码粘贴至代码编辑区。点击“上传合约”按钮，OneBox将自动为您部署该合约。 

# 启动一个应用实例
1. 在首页中点击“应用实例”按钮进入管理界面
2. 进入后，所有正在运行的应用将显示在列表中，您可以点击“新建实例”来启动一个应用实例。 
3. 填写一个唯一的实例名称，并选择上传ZIP压缩包或从Git仓库拉取应用，**确保上传或拉取的实例源代码中包含一个run.sh文件，OneBox将运行该文件以启动您的应用实例。**
4. 实例启动可能需要一定时间，请等待一段时间后再访问该应用实例。**请确启动docker容器前已经为应用实例配置了端口映射。**

# 关闭OneBox
* 在OneBox管理网站首页点击终止OneBox即可停止docker容器。 

# OneBox API
* 访问 http://localhost:5500/swagger 查看全部OneBox开放的API，使用API可以实现UI能进行的所有操作。 