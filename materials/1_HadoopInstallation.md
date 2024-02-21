# Hadoop Installation

## Dependencies
|dependencies |installation|
|-------------|------------|
|openjdk-8-jdk|`sudo apt install openjdk-8-jdk`|
|hadoop-3.2.1 |[Install Hadoop](#install-hadoop)

### Install Hadoop

Download `hadoop-3.2.1`
```bash
wget  https://archive.apache.org/dist/hadoop/common/hadoop-3.2.1/hadoop-3.2.1.tar.gz
```

Extract and rename
```bash
tar xzf hadoop-3.2.1.tar.gz; mv hadoop-3.2.1 hadoop
```

## Hadoop Configuration


### Setup Environment Variables
Edit `~/.bashrc` with
```bash
export HADOOP_HOME=/home/hadoop/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```
And then apply changes with `source ~/.bashrc`


### Setup Java Path in Hadoop Environment
Edit `$HADOOP_HOME/etc/hadoop/hadoop-env.sh` by adding the following line:
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

### Setup Hadoop Configuration File
Go to the Hadoop configuration directory.
```bash
cd $HADOOP_HOME/etc/hadoop
```

And then edit the following files by adding the given parameters.
* `core-site.xml`
```xml
<configuration>
    <property>
        <name>fs.default.name</name>
        <value>hdfs://localhost:9000</value>
    </property>
</configuration>
```
* `hdfs-site.xml`
```xml
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>

    <property>
        <name>dfs.name.dir</name>
        <value>file:///home/hadoop/hadoopdata/hdfs/namenode</value>
    </property>

    <property>
        <name>dfs.data.dir</name>
        <value>file:///home/hadoop/hadoopdata/hdfs/datanode</value>
    </property>
</configuration>
```
* `mapred-site.xml`
```xml
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
</configuration>
```
* `yarn-site.xml`
```xml
<configuration>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
</configuration>
```

Then, format the name node with
```bash
hdfs namenode -format
```

And, finally, start cluster
```bash
start-all.sh
```

### Verify That Everything Is Running

To check that everything is running, we can check with `jps` or Java Virtual Machine Process Status.
```bash
jps
```

We should have something like this
![jps-result](/images/materials/hadoop-installation-jps-result.png)

Additionally, we should be able to connect to
* node status `http://<yourip>:9870/`
* all information `http://<yourip>:8042/`
