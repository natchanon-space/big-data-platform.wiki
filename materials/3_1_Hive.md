# Hive

## Dependencies
|dependencies |installation|
|-------------|------------|
|apache-hive-2.3.9|[Install Hive](#install-hive)|
|my-sql||

### Install Hive

```bash
wget https://dlcdn.apache.org/hive/hive-2.3.9/apache-hive-2.3.9-bin.tar.gz

tar xzf apache-hive-2.3.9-bin.tar.gz

mv apache-hive-2.3.9-bin hive
```

### Setup Environment Variables
Edit `~/.bashrc` with
```bash
export HADOOP_USER_CLASSPATH_FIRST=true
export HADOOP_PREFIX=$HADOOP_HOME
export HIVE_HOME=/home/hadoop/hive
export PATH=$HIVE_HOME/bin:$PATH
```
And then apply changes with `source ~/.bashrc`

## Start Hive

Before running hive we need to create several directories for hive in hdfs system.

```bash
hdfs dfs -mkdir /user1
hdfs dfs -mkdir /user1/hive
hdfs dfs -mkdir /user1/hive/warehouse
hdfs dfs -chmod g+w /tmp
hdfs dfs -chmod g+w /user1/hive/warehouse
```

If we install hive correctly, we could connect to hive console by using
```bash
hive
```

### conflicting version of `guava.jar`

There will be two version of `guava` installed in hive lib, if we followed previous steps. The simplest solution is to remove problematic `guava` version, which is `guava-14.0.1.jar` (hadoop using `guava-27.0-jre.jar`)

```bash
rm  /home/hadoop/hive/lib/guava-14.0.jar
```

## Initiate `metastore` for storing data in hive

### Install `my-sql`
Hive requires metastore backend to store data. Here we will use MySQL. 

Install
```bash
sudo apt-get update
sudo apt-get install mysql-server
 
sudo ufw allow mysql
```

And start service
```bash
sudo systemctl start mysql
```

### Download MySQL Connector from Hadoop USer

```bash
wget https://downloads.mysql.com/archives/get/p/3/file/mysql-connector-java-5.1.48.tar.gz

tar xvf mysql-connector-java-5.1.48.tar.gz

cp mysql-connector-java-5.1.48/mysql-connector-java-5.1.48.jar /home/hadoop/hive/lib/
```

Edit `~/.bashrc` with
```bash
export CLASSPATH=$CLASSPATH:/home/hadoop/hive/lib
```
And then apply changes with `source ~/.bashrc`

### Create Config Files

Create `/home/hadoop/hive/conf/hive-site.xml`
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>

<property>
    <name>hive.exec.local.scratchdir</name>
    <value>/tmp</value>
</property>
<property>
    <name>hive.server2.active.passive.ha.enable</name>
    <value>false</value> # change false to true
</property>
<property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://localhost/metastore?createDatabaseIfNotExist=true</value>
</property>

<property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://localhost/metastore?createDatabaseIfNotExist=true</value>
</property>

<property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.jdbc.Driver</value>
</property>

<property>
    <name>hive.server2.enable.doAs</name>
    <value>false</value> 
</property>

<property>
    <name>javax.jdo.option.ConnectionUserName</name>
    <value>root</value>
</property>

<property>
    <name>javax.jdo.option.ConnectionPassword</name>
    <value>password</value>
</property>

<property>
    <name>datanucleus.autoCreateSchema</name>
    <value>true</value>
</property>

<property>
    <name>datanucleus.fixedDatastore</name>
    <value>true</value>
</property>

<property>
    <name>datanucleus.autoCreateTables</name>
    <value>True</value>
</property>

<property>
    <name>hive.metastore.warehouse.dir</name>
    <value>hdfs://server1:9000/user/hive/warehouse</value>
</property>

</configuration>
```

Create `/home/hadoop/hive/conf/core-site.xml`
```xml
<?xml version="1.0"?>
<!--
  Licensed to the Apache Software Foundation (ASF) under one or more
  contributor license agreements.  See the NOTICE file distributed with
  this work for additional information regarding copyright ownership.
  The ASF licenses this file to You under the Apache License, Version 2.0
  (the "License"); you may not use this file except in compliance with
  the License.  You may obtain a copy of the License at
      http://www.apache.org/licenses/LICENSE-2.0
  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.
-->
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>

<configuration>

<!-- OOZIE proxy user setting -->
<property>
    <name>hadoop.proxyuser.oozie.hosts</name>
    <value>*</value>
</property>
<property>
    <name>hadoop.proxyuser.oozie.groups</name>
    <value>*</value>
</property>

<!-- HTTPFS proxy user setting -->
<property>
    <name>hadoop.proxyuser.httpfs.hosts</name>
    <value>*</value>
</property>
<property>
    <name>hadoop.proxyuser.httpfs.groups</name>
    <value>*</value>
</property>

<!-- HS2 proxy user setting -->
<property>
    <name>hadoop.proxyuser.hive.hosts</name>
    <value>*</value>
</property>
<property>
    <name>hadoop.proxyuser.hive.groups</name>
    <value>*</value>
</property>

<!-- metastore proxy user setting -->
<property>
    <name>hadoop.proxyuser.superuser.hosts</name>
    <value>*</value>
</property>
<property>
    <name>hadoop.proxyuser.superuser.groups</name>
    <value>*</value>
</property>

</configuration>
```

### Start Service

```bash
hive --service metastore
```
This should be background service, so we can use `screen` to help this run in backgroud.

## Load Data Into Hive

If we want to upload this into table in hive, then we should do the following steps.
1. Upload file to `hdfs`
2. Create table that can hold all fields in text files
3. Load data in `hdfs` to created table. (Uploaded files will be disappeared after data stored in table)

### Example 1: Simple Data In Text File

Suppose that we have a `demo.txt` file that include several names like this
```txt
chantana
ploy
arnon
putchong
mudang
bundit
wandee
```

First we upload this file to hdfs
```bash
hdfs dfs -copyFromLocal demo.txt /demo.txt
```

Then in create table hive
```bash
hive> CREATE TABLE demo1 (name STRING);
```

And load data with
```bash
hive> LOAD DATA INPATH 'hdfs://server1:9000/demo.txt' INTO TABLE demo1;
```

If everything is correct, then you should be able to query data from this table.

### Exmaple 2: Simple CSV Files
Suppose that we have a `demo2.csv` file that include several names like this
```csv
chantana,10,20
ploy,30,30
arnon,50,10
putchong,12,3
mudang,11,123
bundit,3,2
wandee,123,2
```

First we upload this file to hdfs
```bash
hdfs dfs -copyFromLocal demo2.csv /demo2.csv
```

Then in create table hive
```bash
hive> CREATE TABLE demo2 (name STRING, num1 INT, num2 INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
```

And load data with
```bash
hive> LOAD DATA INPATH 'hdfs://server1:9000/demo2.csv' INTO TABLE demo2;
```

If everything is correct, then you should be able to query data from this table.