Hi Piyush ,

I am getting this error .Could you check this 


Hi ,
I am working on scala spark project .I am using these dependency
build.sbt

libraryDependencies ++= Seq(
“org.apache.spark” % “spark-core_2.11” % “2.0.0”,
“org.apache.spark” % “spark-sql_2.11” % “2.0.0”,
“org.scala-lang” % “scala-reflect” % “2.12.1”,
“org.elasticsearch” % “elasticsearch-spark-20_2.11” % “5.0.0”

I am running this by shell script .
abc.sh

/home/centos/SPARK/spark-2.1.0-bin-hadoop2.6/bin/spark-submit --jars /home/centos/workspace/ABC/StagingTest/elasticsearch-hadoop-5.0.0.jar --class com.sparknew.examples.spark2.MyTest --driver-memory 20G --executor-memory 8G --num-executors 8 /home/centos/workspace/ABC/NewPro/spark-2.0/target/scala-2.11/spark2-0examples_2.11-1.0.jar

When I run this script , Data is not being ingested into ES .I am getting this error

------------------------------------ Error Logs -----------------------------------------------------------------------------

Exception in thread “main” java.lang.UnsupportedClassVersionError: org/elasticsearch/spark/rdd/CompatUtils : Unsupported major.minor version 52.0
at java.lang.ClassLoader.defineClass1(Native Method)
at java.lang.ClassLoader.defineClass(ClassLoader.java:800)
at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
at java.net.URLClassLoader.defineClass(URLClassLoader.java:449)
at java.net.URLClassLoader.access$100(URLClassLoader.java:71)
at java.net.URLClassLoader$1.run(URLClassLoader.java:361)
at java.net.URLClassLoader$1.run(URLClassLoader.java:355)
at java.security.AccessController.doPrivileged(Native Method)
at java.net.URLClassLoader.findClass(URLClassLoader.java:354)
at java.lang.ClassLoader.loadClass(ClassLoader.java:425)
at java.lang.ClassLoader.loadClass(ClassLoader.java:358)
at java.lang.Class.forName0(Native Method)
at java.lang.Class.forName(Class.java:274)
at org.elasticsearch.hadoop.util.ObjectUtils.loadClass(ObjectUtils.java:73)
at org.elasticsearch.spark.package$.(package.scala:32)
at org.elasticsearch.spark.package$.(package.scala)
at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
at java.lang.reflect.Method.invoke(Method.java:606)
at org.apache.spark.deploy.SparkSubmit$.org$apache$spark$deploy$SparkSubmit$$runMain(SparkSubmit.scala:738)
at org.apache.spark.deploy.SparkSubmit$.doRunMain$1(SparkSubmit.scala:187)
at org.apache.spark.deploy.SparkSubmit$.submit(SparkSubmit.scala:212)
at org.apache.spark.deploy.SparkSubmit$.main(SparkSubmit.scala:126)
at org.apache.spark.deploy.SparkSubmit.main(SparkSubmit.scala)

But when I am running this project using “sbt run” then all things going well .