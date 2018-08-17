# Install
1. 安装 Docker 。确保您的开发环境中已经安装了Docker服务
2. 执行 docker pull yuko/dasdaq-onebox，将onebox镜像获取至本地 （您需要翻墙拉取docker镜像） 
3. 执行  
`docker run --rm --name dasdaq -d -p 8888:8888 -p 5500:5500 -p 5501:5501 -p 5502:5502 -p 5503:5503 -p 3000:3000 -p 9876:9876 -v /tmp/work:/work -v /tmp/eosio/data:/mnt/dev/data -v /tmp/eosio/config:/mnt/dev/config yuko/dasdaq-onebox  /bin/bash -c "dotnet run --project /home/dasdaq_eos/agent/Dasdaq.Dev.Agent.csproj"`

_8888和9876是EOS测试链的端口，5500是OneBox API&UI端口，3000为Dasdaq Web的端口，请根据需要增加额外需要的端口映射。 _

4. 使用浏览器访问 http://localhost:5500 ，即可启动测试链，进行上传合约、上传实例等操作

# 启动EOS测试链
打开https://localhost:5500，在首页检查EOS测试链状态，为PendingLaunch的状态时，您需要点击启动EOS。 
等待近1分钟后，状态变为Launched即测试链已经启动，您可以访问http://localhost:8888的EOS Node API 

#配置EOS启动参数