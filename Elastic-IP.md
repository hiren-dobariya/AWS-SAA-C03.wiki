<p>In AWS, a new public IP address is assigned each time an EC2 instance is stopped and started. To maintain a fixed public IP, an Elastic IP address is required. However, AWS limits users to a maximum of 5 Elastic IP addresses per account. It is recommended to minimize their use as they are not considered a best practice.</p>

<h3>Placement Groups</h3>
<p>Placement Groups allow control over the placement of EC2 instances, optimizing for performance, resilience, or cost. Three strategies are available:</p>
<ul>
  <li><strong>Cluster:</strong> Groups instances in a single Availability Zone to minimize latency and maximize throughput.</li>
  <li><strong>Spread:</strong> Distributes instances across distinct hardware, with a limit of 7 instances per group per Availability Zone. This is ideal for critical applications requiring isolation from hardware failure.</li>
  <li><strong>Partition:</strong> Spreads instances across multiple partitions, which utilize separate racks within an Availability Zone. This strategy supports up to hundreds of instances and is suited for large-scale distributed systems like Hadoop, Cassandra, and Kafka.</li>
</ul>