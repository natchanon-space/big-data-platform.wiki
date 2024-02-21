# MapReduce

## Setup Hadoop Configuration

Edit `~/.bashrc` by adding the following environment variables
```bash
export JAVA_HOME="$(jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty("java.home"));')"
export PATH=$PATH:$JAVA_HOME/bin:$JAVA_HOME/jre/bin
export CLASSPATH=./
export CLASSPATH=$CLASSPATH:`hadoop classpath`:.:
export PATH=$JAVA_HOME/bin:$PATH
export HADOOP_CLASSPATH=$JAVA_HOME/lib/tools.jar
```
Then apply with `source ~/.bashrc`

Update `~/hadoop/etc/hadoop/mapred-cite.xml` to be
```xml
<configuration>  

    <property>
        <name>mapreduce.framework.name</name>  
        <value>yarn</value> 
    </property>

    <property>     
        <name>mapreduce.application.classpath</name>     
        <value>$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/*,$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/lib/*,$HADOOP_MAPRED_HOME/share/hadoop/common/*,$HADOOP_MAPRED_HOME/share/hadoop/common/lib/*,$HADOOP_MAPRED_HOME/share/hadoop/yarn/*,$HADOOP_MAPRED_HOME/share/hadoop/yarn/lib/*,$HADOOP_MAPRED_HOME/share/hadoop/hdfs/*,$HADOOP_MAPRED_HOME/share/hadoop/hdfs/lib/*</value> 
    </property>

    <property>  
        <name>yarn.app.mapreduce.am.env</name> 
        <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
    </property>

    <property>  
        <name>mapreduce.map.env</name>  <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value> 
    </property>

    <property>  
        <name>mapreduce.reduce.env</name> 
        <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value> 
    </property> 

</configuration>
```

## Word Count Example

### Download Data and Upload to `hdfs`

Create directory for this example (optional, but it is better to organize things).
```bash
mkdir ~/mapreduce_scripts
cd ~/mapreduce_scripts
```

Get data
```bash
wget https://raw.githubusercontent.com/bwhite/dv_hadoop_tests/master/python-streaming/word_count/input/4300.txt
```

Make directory for word count input,
```bash
hdfs dfs -mkdir /dft
```

Upload data to `hdfs`
```bash
hdfs dfs -copyFromLocal 4300.txt /dft
```

Get `jar` file for word count program
```bash
cp /home/hadoop/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.2.1.jar .
```

### Run `jar` Files
Run this
```bash
hadoop jar ./hadoop-mapreduce-examples-3.2.1.jar wordcount /dft  /dft-output
```

If we run this correctly, we can check the result with
```bash
hdfs dfs -head /dft-output/part-r-00000
```


## Compile custom jar files

This section is a simplified version of this [tutorial](https://hadoop.apache.org/docs/current/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html).
