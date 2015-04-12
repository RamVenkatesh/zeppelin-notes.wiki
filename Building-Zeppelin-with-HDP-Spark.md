Checkout the Zeppelin sources from https://github.com/apache/incubator-zeppelin.git

Make sure you are pointing to the Hortonworks maven repository for Spark at http://repo.hortonworks.com/content/repositories/releases (this is for https://issues.apache.org/jira/browse/SPARK-4461 which is fixed in Spark 1.3 but is also backported in the HDP distro).

Build using the following command: 

mvn clean install -DskipTests -Pspark-1.2 -Phadoop-2.6 -Pyarn 

Alternatively, you can use my tarball from https://www.dropbox.com/s/nhv5j42qsybldh4/zeppelin-0.5.0-SNAPSHOT.tar.gz?dl=0.

