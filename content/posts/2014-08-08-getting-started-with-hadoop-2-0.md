---
title: Getting Started with Hadoop 2.0
slug: getting-started-with-hadoop-2-0
author: Haozhe Xie
type: post
date: 2014-08-08T13:30:34+00:00
readingTime: 16
featureImg: /2014/08/hadoop2-thumbnail.webp
categories:
  - DevOps
tags:
  - Distributed Systems
  - Hadoop
---

Apache™ **Hadoop**® is an open source software project that enables the distributed processing of large data sets across clusters of commodity servers. It is designed to scale up from a single server to thousands of machines, with a very high degree of fault tolerance. Rather than relying on high-end hardware, the resiliency of these clusters comes from the software’s ability to detect and handle failures at the application layer.

Hadoop 1 popularized MapReduce programming for batch jobs and demonstrated the potential value of large scale, distributed processing. MapReduce, as implemented in Hadoop 1, can be I/O intensive, not suitable for interactive analysis, and constrained in support for graph, machine learning and on other memory intensive algorithms. Hadoop developers rewrote major components of the file system to produce Hadoop 2. To get started with the new version, it helps to understand the major differences between Hadoop 1 and 2.

![Differences-between-Hadoop-1-and-2][1] 

The table below summarizes what actually changed between the two generations:

| Aspect | Hadoop 1 | Hadoop 2 |
| --- | --- | --- |
| Resource management & scheduling | JobTracker and TaskTracker, hard-wired into MapReduce | YARN: a global ResourceManager, per-node NodeManager, and a per-application ApplicationMaster |
| Programming models | MapReduce only | MapReduce plus Spark, Tez, streaming, graph processing, … all sharing one cluster |
| Resource granularity | Fixed map/reduce *slots* | Generic *containers* allocated on demand |
| HDFS NameNode | A single NameNode, a single point of failure | NameNode HA (active/standby) and HDFS Federation |
| Scalability | ~4,000 nodes | ~10,000 nodes and beyond |
| Cluster utilization | Idle reduce slots can't pick up map work, and vice versa | Fungible containers keep every node busy |

### Hadoop 2: HDFS

HDFS is the Hadoop file system and comprises two major components: namespaces and blocks storage service. The namespace service manages operations on files and directories, such as creating and modifying files and directories. The block storage service implements data node cluster management, block operations and replication.

#### NameNode and DataNodes

HDFS has a master/slave architecture. An HDFS cluster consists of a single NameNode, a master server that manages the file system namespace and regulates access to files by clients. In addition, there are a number of DataNodes, usually one per node in the cluster, which manage storage attached to the nodes that they run on. HDFS exposes a file system namespace and allows user data to be stored in files. Internally, a file is split into one or more blocks and these blocks are stored in a set of DataNodes. The NameNode executes file system namespace operations like opening, closing, and renaming files and directories. It also determines the mapping of blocks to DataNodes. The DataNodes are responsible for serving read and write requests from the file system’s clients. The DataNodes also perform block creation, deletion, and replication upon instruction from the NameNode.

![HDFS-Architecture][2] 

The NameNode and DataNode are pieces of software designed to run on commodity machines. These machines typically run a GNU/Linux operating system (OS). HDFS is built using the Java language; any machine that supports Java can run the NameNode or the DataNode software. Usage of the highly portable Java language means that HDFS can be deployed on a wide range of machines. A typical deployment has a dedicated machine that runs only the NameNode software. Each of the other machines in the cluster runs one instance of the DataNode software. The architecture does not preclude running multiple DataNodes on the same machine but in a real deployment that is rarely the case.

The existence of a single NameNode in a cluster greatly simplifies the architecture of the system. The NameNode is the arbitrator and repository for all HDFS metadata. The system is designed in such a way that user data never flows through the NameNode.

#### Data Replication

HDFS is designed to reliably store very large files across machines in a large cluster. It stores each file as a sequence of blocks; all blocks in a file except the last block are the same size. The blocks of a file are replicated for fault tolerance. The block size and replication factor are configurable per file. An application can specify the number of replicas of a file. The replication factor can be specified at file creation time and can be changed later. Files in HDFS are write-once and have strictly one writer at any time.

The NameNode makes all decisions regarding replication of blocks. It periodically receives a Heartbeat and a Blockreport from each of the DataNodes in the cluster. Receipt of a Heartbeat implies that the DataNode is functioning properly. A Blockreport contains a list of all blocks on a DataNode.

### Hadoop 2: YARN

As part of Hadoop 2.0, YARN (Yet Another Resource Negotiator) takes the resource management capabilities that were in MapReduce and packages them so they can be used by new engines. This also streamlines MapReduce to do what it does best, process data. With YARN, you can now run multiple applications in Hadoop, all sharing a common resource management. Many organizations are already building applications on YARN in order to bring them into Hadoop.

When enterprise data is made available in HDFS, it is important to have multiple ways to process that data. With Hadoop 2.0 and YARN organizations can use Hadoop for streaming, interactive and a world of other Hadoop based applications.

![Hadoop-Ecosystem][3] 

Apache Hadoop YARN joins Hadoop Common (core libraries), Hadoop HDFS (storage) and Hadoop MapReduce (the MapReduce implementation) as the sub-projects of the Apache Hadoop which, itself, is a [Top Level Project](http://projects.apache.org/indexes/quick.html) in the Apache Software Foundation. Until this milestone, YARN was a part of the Hadoop MapReduce project and now is poised to stand up on its own as a sub-project of Hadoop.

#### What YARN Does

YARN enhances the power of a Hadoop compute cluster in the following ways:

  * **Scalability**  
    The processing power in data centers continues to grow quickly. Because YARN ResourceManager focuses exclusively on scheduling, it can manage those larger clusters much more easily.
  * **Compatibility with MapReduce**  
    Existing MapReduce applications and users can run on top of YARN without disruption to their existing processes.
  * **Improved cluster utilization.**  
    The ResourceManager is a pure scheduler that optimizes cluster utilization according to criteria such as capacity guarantees, fairness, and SLAs. Also, unlike before, there are no named map and reduce slots, which helps to better utilize cluster resources.
  * **Support for workloads other than MapReduce**  
    Additional programming models such as graph processing and iterative modeling are now possible for data processing. These added models allow enterprises to realize near real-time processing and increased ROI on their Hadoop investments.
  * **Agility**  
    With MapReduce becoming a user-land library, it can evolve independently of the underlying resource manager layer and in a much more agile manner.

#### How YARN Works

The fundamental idea of YARN is to split up the two major responsibilities of the JobTracker/TaskTracker into separate entities:

  * a global ResourceManager
  * a per-application ApplicationMaster.
  * a per-node slave NodeManager and
  * a per-application Container running on a NodeManager

The ResourceManager and the NodeManager form the new, and generic, system for managing applications in a distributed manner. The ResourceManager is the ultimate authority that arbitrates resources among all the applications in the system. The per-application ApplicationMaster is a framework-specific entity and is tasked with negotiating resources from the ResourceManager and working with the NodeManager(s) to execute and monitor the component tasks. The ResourceManager has a scheduler, which is responsible for allocating resources to the various running applications, according to constraints such as queue capacities, user-limits etc. The scheduler performs its scheduling function based on the resource requirements of the applications. The NodeManager is the per-machine slave, which is responsible for launching the applications’ containers, monitoring their resource usage (cpu, memory, disk, network) and reporting the same to the ResourceManager. Each ApplicationMaster has the responsibility of negotiating appropriate resource containers from the scheduler, tracking their status, and monitoring their progress. From the system perspective, the ApplicationMaster runs as a normal container.

### Getting Hands-On: A Single-Node Cluster

Concepts only get you so far. The quickest way to make HDFS and YARN concrete is to bring up a *pseudo-distributed* cluster (every daemon runs on your own machine) and push a real job through it. The commands below use Hadoop 2.5.0, but any 2.x release behaves the same way.

#### Prerequisites

You need a JDK (Hadoop 2.x runs on Java 7) and passwordless SSH to `localhost`, because the start-up scripts `ssh` into each node to launch its daemons, even when that "node" is your own laptop:

```bash
# Java should be on the PATH
java -version

# Set up passwordless SSH to localhost
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
ssh localhost   # should connect without prompting for a password
```

#### Install and Configure

Download a binary release, unpack it, and point `JAVA_HOME` at your JDK inside `etc/hadoop/hadoop-env.sh`:

```bash
wget https://archive.apache.org/dist/hadoop/common/hadoop-2.5.0/hadoop-2.5.0.tar.gz
tar -xzf hadoop-2.5.0.tar.gz
cd hadoop-2.5.0
```

A pseudo-distributed cluster needs four config files under `etc/hadoop/`, and each one maps directly to a concept from above: `fs.defaultFS` tells clients where the NameNode lives, `dfs.replication` is the replication factor (1 is all you can do on a single node), and the MapReduce/YARN entries wire MapReduce to run on top of YARN.

`core-site.xml`:

```xml
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```

`hdfs-site.xml`:

```xml
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
</configuration>
```

`mapred-site.xml` (copy it from the template first with `cp etc/hadoop/mapred-site.xml.template etc/hadoop/mapred-site.xml`):

```xml
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

`yarn-site.xml`:

```xml
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
</configuration>
```

#### Format HDFS and Start the Daemons

Format the NameNode once (this initializes the metadata repository it keeps for the whole filesystem), then start HDFS and YARN:

```bash
bin/hdfs namenode -format
sbin/start-dfs.sh    # NameNode, DataNode, SecondaryNameNode
sbin/start-yarn.sh   # ResourceManager, NodeManager
```

Confirm every daemon is up with `jps`:

```bash
$ jps
12345 NameNode
12346 DataNode
12347 SecondaryNameNode
12348 ResourceManager
12349 NodeManager
```

You now have the two web UIs that the rest of this post described only in the abstract:

  * **NameNode** (<http://localhost:50070>): browse HDFS and watch DataNode block reports.
  * **ResourceManager** (<http://localhost:8088>): watch applications and containers in real time.

### Running Your First Job and Watching YARN Work

Run the word-count example bundled with Hadoop. First stage some input in HDFS, then submit the job:

```bash
# Stage input in HDFS
echo "hello hadoop hello yarn" > input.txt
bin/hdfs dfs -mkdir -p /user/$(whoami)
bin/hdfs dfs -put input.txt

# Submit to YARN
bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.5.0.jar \
  wordcount input.txt output

# Read the result back out of HDFS
bin/hdfs dfs -cat output/part-r-00000
```

```text
hadoop  1
hello   2
yarn    1
```

That single `hadoop jar` command exercises every YARN component described earlier. Open the ResourceManager UI at <http://localhost:8088> while it runs and you'll see exactly the sequence from the "How YARN Works" section:

  1. The **client** submits the application to the **ResourceManager**.
  2. The RM allocates a container, and a **NodeManager** launches the **ApplicationMaster** (`MRAppMaster`) inside it.
  3. The ApplicationMaster negotiates more containers from the RM, one per map and reduce task, and the NodeManagers launch them.
  4. The ApplicationMaster monitors the tasks and re-requests containers for any that fail.
  5. When the job finishes, the ApplicationMaster deregisters, its containers are released, and the output lands in HDFS.

When you're done, shut everything down in the reverse order you started it:

```bash
sbin/stop-yarn.sh
sbin/stop-dfs.sh
```

 [1]: /2014/08/Differences-between-Hadoop-1-and-2.webp
 [2]: /2014/08/HDFS-Architecture.webp
 [3]: /2014/08/Hadoop-Ecosystem.webp