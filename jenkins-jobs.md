##jenkins-kanban
	git@bitbucket.org:agileancn/valuekanban.git

#1、Kanban-build
~~~
source ~/.profile
cd ui
npm install -g npm
npm install -g bower
npm install -g gulp
npm install -g bower-npm-resolver
node --version
npm version
npm install -q
bower install --config.interactive=false --allow-root
gulp prod       

cd server
mvn clean package -DskipTests
cd ../stats-server
mvn clean package -DskipTests
cd ../vaa-server
mvn clean package -DskipTests
cd ../agilean-rbac-server
mvn clean package -DskipTests         

echo "curl --retry 5 -u $FTP_USERNAME:FTP_PASSWORD -T server/target/kanban.jar $FTP_URL/"
curl -u $FTP_USERNAME:$FTP_PASSWORD -T server/target/kanban.jar $FTP_URL/

echo "curl --retry 5 -u $FTP_USERNAME:FTP_PASSWORD -T stats-server/target/stats.jar $FTP_URL/"
curl -u $FTP_USERNAME:$FTP_PASSWORD -T stats-server/target/stats.jar $FTP_URL/

echo "curl --retry 5 -u $FTP_USERNAME:FTP_PASSWORD -T vaa-server/target/vaa.jar $FTP_URL/"
curl -u $FTP_USERNAME:$FTP_PASSWORD -T vaa-server/target/vaa.jar $FTP_URL/

echo "curl --retry 5 -u $FTP_USERNAME:FTP_PASSWORD -T agilean-rbac-server/target/rbac.jar $FTP_URL/"
curl -u $FTP_USERNAME:$FTP_PASSWORD -T agilean-rbac-server/target/rbac.jar $FTP_URL/

echo "find server/src/main/resources/static -type f -exec curl --retry 5 -u $FTP_USERNAME:FTP_PASSWORD --ftp-create-dirs -T {} $FTP_URL/{} \;"
find server/src/main/resources/static -type f -exec curl -u $FTP_USERNAME:$FTP_PASSWORD --ftp-create-dirs -T {} $FTP_URL/{} \;
~~~


#2、Kanban-deploy
~~~
source ~/.profile
ssh root@121.42.176.13 "pwd"
ssh root@121.42.176.13 "./kanban/deploy.sh"

ssh root@121.42.176.13 "cd kanban; pwd"
~~~
#3、Kanban-gauge
~~~
source ~/.profile
cd gauge-test
mvn test
~~~
#4、Kanban-sonar
~~~
source ~/.profile
cd server
mvn clean package -DskipTests
cd ../stats-server
mvn clean package -DskipTests
cd ../vaa-server
mvn clean package -DskipTests
cd ../agilean-rbac-server
mvn clean package -DskipTests 

agilean-rbac-server/jacoco-build.xml dump
server/jacoco-build.xml dump
vaa-server/jacoco-build.xml dump
stats-server/jacoco-build.xml dump

source ~/.profile
cd server
mvn sonar:sonar -Dsonar.host.url=http://localhost:8081 -Dsonar.jacoco.reportPath=target/coverage-reports/kb-jacoco-unit.exec -Dsonar.jacoco.itReportPath=kb-jacoco.exec -Dsonar.dynamicAnalysis
cd ../stats-server
mvn sonar:sonar -Dsonar.host.url=http://localhost:8081 -Dsonar.jacoco.reportPath=target/coverage-reports/st-jacoco-unit.exec -Dsonar.jacoco.itReportPath=st-jacoco.exec -Dsonar.dynamicAnalysis
cd ../vaa-server
mvn sonar:sonar -Dsonar.host.url=http://localhost:8081 -Dsonar.jacoco.reportPath=target/coverage-reports/vaa-jacoco-unit.exec -Dsonar.jacoco.itReportPath=vaa-jacoco.exec -Dsonar.dynamicAnalysis
cd ../agilean-rbac-server
mvn sonar:sonar -Dsonar.host.url=http://localhost:8081 -Dsonar.jacoco.reportPath=target/coverage-reports/rbac-jacoco-unit.exec -Dsonar.jacoco.itReportPath=rbac-jacoco.exec -Dsonar.dynamicAnalysis 
~~~
#5、Kanban-sonar-ui
~~~
source ~/.profile
cd ui
npm install -g npm
npm install -g bower
npm install -g gulp
npm install -g bower-npm-resolver
node --version
npm version
npm install -q
bower install --config.interactive=false --allow-root
gulp sonar       

~~~