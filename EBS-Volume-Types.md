
<ul>
  <li> <strong>gp2/gp3 (SSD):</strong> General purpose SSD volume that balance price and personal for wide variety of workload  </li>
   <li> <strong>io1/io2 Block Express(SSD):</strong> High performance SSD volume for mission critical low latency or high-throughout workload  </li>
  <li> <strong>st1 (HDD):</strong> Low cost HDD volume design for frequently accessed, throughput intestive workloads </li>
  <li> <strong>sc1 (HDD):</strong> Low cost HDD volune design for less frequently accessed workloads </li>
  <li> Only gp2/gp3 and io1/io2 Block Express can be used as bool volumes</li>
</ul>

<p>EBS Volume type use cases :</p>
<strong>General purpose SSD:</strong>
<ul>
  <li>System boot volume, Virtual desktop, development and test environment. </li>
  <li>Range : 1 GB to 16TB</li>
  <li><strong>gp3 :</strong> Baseline 3000 IOPS and thoroughtput 125 MB. Can be increase to 16000 IOPS and 1000 MB independently</li>
  <li><strong>gp2 :</strong> Small GP2 volume burst to 3000 IOPS. Size of volume and IOPS linked, max IOPS 16000. 3 IOPS per GB so 5334 GB, max IO  reache </li>
</ul>
<strong>Provisioned IOPS (PIOPS) SSD:</strong>
<ul>
  <li>Critical business application with sustained IOPS performance</li>
  <li>OR application need more than 16000 IOPS</li>
  <li>Great for Database workload</li>
  <li><strong>io1 (4GB-16TB): </strong>Max IOPS 64000 for Nitro EC2 instance and 32000 for others</li>
  <li>Can increase PIOPS independently from storage size</li>
  <li><strong>io2 Block Express (4GB-64TB):</strong> Sub millisecond latency </li>
  <li>Max IOPS 256000 with IOPS:GB ratio of 1000:1</li>
  <li>EBS support multi attached</li>
</ul>

<strong>HDD:</strong>
<ul>
  <li>Can not be use as root volume</li>
  <li>125 GB to 16TB</li>
  <li><strong>Throughput optimize HDD (st1):</strong> Use for Bigdata, Data warehouses, log processing</li>
  <li> Max IOPS 500, max throughout 500MB</li>
  <li><strong>Cold HDD (sc1):</strong> Use for data infrequently accessed</li>
  <li>Max IOPS 250 and max throughout 250 MB</li>
</ul>

<h3>EBS Multi-Attached - io1/io2 family </h3>
<ul>
  <li>Attached the same EBS volume to multiple EC2 instance within same AZ</li>
  <li>Use case : Achieve higher application availability in clustered Linux application</li>
  <li>Application must manage concurrent write operation</li>
  <li>Volume can attached max 16 instance at a time</li>
  <li>Must use a file system that clusterd aware </li>
</ul>