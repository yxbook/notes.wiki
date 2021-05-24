echo " ------------------------- jar_build start ------------------------";
APP_NAME="tooling"
PROJECT_NAME="tool-admin"
APP_DIR="/qn/${APP_NAME}/"
ROOT_DIR="/qn/${APP_NAME}/root/${PROJECT_NAME}/"
CODE_DIR="/qn/${APP_NAME}/code/${PROJECT_NAME}/"
APP_JAR_FILE="${CODE_DIR}/target/${PROJECT_NAME}.jar"

echo " - APP_NAME is $APP_NAME"
echo " - PROJECT_NAME is $PROJECT_NAME"
echo " - APP_DIR is $APP_DIR"
echo " - ROOT_DIR is $ROOT_DIR"
echo " - CODE_DIR is $CODE_DIR"
echo " - APP_JAR_FILE is $APP_JAR_FILE"

#检查git 
echo " - git update"
cd "${CODE_DIR}"
git checkout
git pull

#构建及编译jar
echo " - mvn clean install -Dmaven.test.skip=true"
mvn clean install -Dmaven.test.skip=true

#检查是否存在jar包
echo " - check jar"
if [ ! -e ${APP_JAR_FILE} ]; then
        echo " - the build jar not find ! use : jar_build.sh";
        exit 1
fi

#检查
if [ ! -d "${ROOT_DIR}" ]; then
  echo " - mkdir dir $ROOT_DIR"
  mkdir "${ROOT_DIR}"
fi

#拷贝
echo " - copy jar to $ROOT_DIR"
cp -f ${APP_JAR_FILE} ${ROOT_DIR};

#检查是否拷贝成功
cd "${ROOT_DIR}"
if [ -e "./${PROJECT_NAME}.jar" ]; then
        echo " - [./${PROJECT_NAME}.jar] is copy success!";
else
        echo " - [./${PROJECT_NAME}.jar] is not exist!";
        exit 1;
fi

#删除pid
if [ -e "./pid.txt" ]; then
        PID=$(cat "./pid.txt")
        echo " - kill pid ${PID}";
        kill -9 $PID
        sleep 2
        rm -f "./pid.txt"
        rm -f "./stop.sh"
fi

#日志
#DATE=$(date "+%Y-%m-%d_%H:%M:%S");
LOG_NAME="${APP_NAME}.log"

#日志输出脚本
if [ ! -e "./log_look.sh" ]; then
        echo "tail -f ${LOG_NAME}" > "./look_log.sh";
        chmod +x "./look_log.sh"
fi

#启动
nohup java -jar "./${PROJECT_NAME}.jar" > "${LOG_NAME}" 2>&1 &

#检查进程及创建pid文件
NPID=$(ps aux|grep "${PROJECT_NAME}.jar"|grep -v grep|awk '{print $2}');
if [ -n "$NPID" ]; then
        #pid文件
        echo "$NPID" > "./pid.txt";

        #进程终止脚本
        echo "echo - kill pid $NPID " > "./stop.sh";
        echo "kill -9 $PID" >> "./stop.sh";
        echo "sleep 2" >> "./stop.sh";
        echo "rm -f ./pid.txt" >> "./stop.sh";
        echo "rm -f ./stop.sh" >> "./stop.sh";

        chmod +x "./stop.sh"
else
        echo " - save pid.txt fail , pid is null !";
        exit 1;
fi

#提示
echo " - run ${APP_NAME}/${PROJECT_NAME}.jar , start success !";
echo " ------------------------- jar_build end ------------------------";
tail -f ${LOG_NAME}
