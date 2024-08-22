
<p>EBS volume is like a network drive that you can attach to your instance while it is running.</p>

<ul>
  <li>You can keep your data even after restarting or stopping the instance.</li>
  <li>It can be mounted to only one instance at a time, but one instance can have multiple EBS volumes.</li>
  <li>EBS volumes are tied to a specific Availability Zone (AZ).</li>
</ul>

<h3>Free Tier</h3>
<p>You get 30 GB of SSD storage for free with the AWS free tier.</p>

<h3>Latency</h3>
<p>Communication between the instance and the EBS volume happens over the network, so there might be some delay (latency).</p>

<h3>Attaching and Detaching Volumes</h3>
<p>EBS volumes can be easily attached and detached between EC2 instances. To move a volume to another instance, you must first create a snapshot of it.</p>

<h3>Performance</h3>
<p>The performance of an EBS volume depends on its size (in GB) and the number of IOPS (Input/Output Operations per Second).</p>

<h3>Root EBS Volume</h3>
<p>The root EBS volume is automatically deleted when the instance is terminated, unless you specify otherwise.</p>
