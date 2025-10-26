# 进入docker-compose.yml所在目录
cd data

# 启动Neo4j服务
docker-compose up -d

# 检查服务状态
docker-compose ps

# 访问Neo4j浏览器界面
# 打开浏览器并访问以下URL：
http://172.18.2.217:7474/browser/
# 如果是在自己的window系统上运行docker，则访问：
http://localhost:7474/browser/

# 默认登录凭据
# 用户名: neo4j
# 密码: 12345678
# （如果你修改了docker-compose.yml中的NEO4J_AUTH变量，请使用相应的用户名和密码）