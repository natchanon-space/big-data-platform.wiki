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

There are several commands that nessessary for compiling and running `jar` file suppose that we want to start from `.java` file.

```bash
# compile .java to .class
javac <map-reduce>.java -cp $(hadoop classpath)

# general-purpose archiving and compression tool that make java package
jar cf <map-reduce>.jar <map-reduce>*.class

# run .jar file
hadoop jar <map-reduce>.jar <map-reduce> <hdfs_input_dir>  <hdfs_output_dir>
```

### Example `WordCount.java`

This section is a simplified version of this [tutorial](https://hadoop.apache.org/docs/current/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html) (better version of this program can be found here as well).

Suppose that we have map reduce source `WordCount.java` as follows
```java
import java.io.IOException;
import java.util.StringTokenizer;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class WordCount {

  public static class TokenizerMapper
       extends Mapper<Object, Text, Text, IntWritable>{

    private final static IntWritable one = new IntWritable(1);
    private Text word = new Text();

    public void map(Object key, Text value, Context context
                    ) throws IOException, InterruptedException {
      StringTokenizer itr = new StringTokenizer(value.toString());
      while (itr.hasMoreTokens()) {
        word.set(itr.nextToken());
        context.write(word, one);
      }
    }
  }

  public static class IntSumReducer
       extends Reducer<Text,IntWritable,Text,IntWritable> {
    private IntWritable result = new IntWritable();

    public void reduce(Text key, Iterable<IntWritable> values,
                       Context context
                       ) throws IOException, InterruptedException {
      int sum = 0;
      for (IntWritable val : values) {
        sum += val.get();
      }
      result.set(sum);
      context.write(key, result);
    }
  }

  public static void main(String[] args) throws Exception {
    Configuration conf = new Configuration();
    Job job = Job.getInstance(conf, "word count");
    job.setJarByClass(WordCount.class);
    job.setMapperClass(TokenizerMapper.class);
    job.setCombinerClass(IntSumReducer.class);
    job.setReducerClass(IntSumReducer.class);
    job.setOutputKeyClass(Text.class);
    job.setOutputValueClass(IntWritable.class);
    FileInputFormat.addInputPath(job, new Path(args[0]));
    FileOutputFormat.setOutputPath(job, new Path(args[1]));
    System.exit(job.waitForCompletion(true) ? 0 : 1);
  }
}
```

First, we have to compile and package this file.
```bash
javac WordCount.java -cp $(hadoop classpath)
```
The output should be a bunch of `.class` files. For example,

[[/images/materials/wordcount-01.png]]

After that, we make package with `jar` command
```bash
jar cf WordCount.jar WordCount*.class
```
Now, we will have all classes in `.jar`

[[/images/materials/wordcount-02.png]]

And, we are now ready to run `.jar`.
```bash
hadoop jar WordCount.jar WordCount /dft /dft-output2
```
The result can be found in `hdfs`
```bash
hdfs dfs -head /dft-output2/part-r-00000
```
