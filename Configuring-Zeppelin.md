These instructions have been tried against the HDP 1.2.1 Spark distro and a HDP 2.2.4 (Hadoop 2.6) cluster.

Steps to configure Zeppelin:

1. Build Zeppelin. You can follow the instructions in [[Building Zeppelin]] or just use the following tarball:
https://www.dropbox.com/s/nhv5j42qsybldh4/zeppelin-0.5.0-SNAPSHOT.tar.gz?dl=0 

2. Install HDP Spark on the gateway node. 

3. Get the hdp version, you are going to need it soon. You can get it by running `hdp-select status hadoop-client | sed 's/hadoop-client - \(.*\)/\1/'`, it will print out something like **2.2.4.0-2633**.

4. Edit conf/zeppelin-env.sh to add the following lines:
    ```
    export HADOOP_CONF_DIR=/etc/hadoop/conf
    export ZEPPELIN_JAVA_OPTS="-Dhdp.version=2.2.4.0-2633"
    ```
5. Change HADOOP_CONF_DIR to point to your location of the Hadoop configuration files. At a minimum you will need core-site.xml and yarn-site.xml.

6. Optional: If you have the Hive metastore installed and are planning to reference the Hive metastore from within SparkSql, you also need to have a valid hive-site.xml in your zeppelin/conf directory that contains the location to the metastore as follows:

    ```
    <configuration>
    <property>
      <name>hive.metastore.uris</name>
      <value>thrift://metastore_host:9083</value>
    </property>
    </configuration>`
    ```
7. To configure the Spark interpreter for yarn-cluster mode, ensure that the following properties are set in your interpreter page:

|Property Name  | Value |
|------------- | -------------|
|master  | yarn-client|
|spark.driver.extraJavaOptions | -Dhdp.version=2.2.5.0-2644|
|spark.home|/usr/hdp/current/spark-client/|
|spark.yarn.am.extraJavaOptions|-Dhdp.version=2.2.5.0-2644|
|spark.yarn.jar|file:///path_to_zeppelin_install/interpreter/spark/zeppelin-spark-0.5.0-SNAPSHOT.jar|

8. Create a directory on HDFS for the user that the zeppelin server will be running as. For example, if your user is called zeppelin, create a directory called /user/zeppelin
````
su hdfs
hdfs dfs -mkdir /user/zeppelin;hdfs dfs -chown zeppelin:hdfs /user/zeppelin

````

