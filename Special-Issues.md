# AWS EC2 Instance Management

## Stopping an EC2 Instance

When an AWS EC2 instance stops running, several things happen:

### Instance State Changes

- The instance status changes to "stopping" and then "stopped".
- The instance is shut down at the operating system level.
- The instance stops running on the host machine.

### Data and Resource Changes

- Data stored in RAM is lost.
- Data stored on instance store volumes (ephemeral storage) is lost.
- The public IPv4 address assigned by Amazon EC2 is released, unless an Elastic IP address is associated with the instance.

### What Persists

- The instance retains its private IPv4 addresses.
- Any Elastic IP addresses associated with the instance remain associated.
- Any attached Amazon EBS volumes and the data on those volumes are preserved.

### Costs Involved

- You are no longer charged for instance usage or data transfer fees.
- You continue to incur charges for the storage of any attached Amazon EBS volumes.
- When you start a stopped instance:
  - You are charged for a minimum of one minute of usage.
  - After one minute, you are billed only for the seconds you use.
  - If you start and stop an instance multiple times within a single hour, you are charged for each second the instance runs, with a one-minute minimum for each start.

## Rebooting an EC2 Instance

When you reboot an EC2 instance:

### Effects of Rebooting

- The instance remains on the same host computer.
- It maintains its public DNS name, private IP address, and any data on its instance store volumes.
- The public IPv4 address is retained if one was assigned to the instance.
- Any Elastic IP addresses associated with the instance remain associated.
- There is no new instance billing period started, unlike stopping and starting an instance.

### IP Address Considerations

If you want to publish a URL to the public and ensure it remains consistent, you have the following options:

1. **Use an Elastic IP address**: This is a static IPv4 address designed for dynamic cloud computing. 
2. **Use DNS with your domain**: You can specify the Elastic IP address in a DNS record for your domain.

### Fees and Costs

- Rebooting an instance does not incur additional charges.
- Elastic IP addresses may involve costs:
  - AWS charges for all public IPv4 addresses, including Elastic IP addresses.
  - You are charged for Elastic IP addresses that are allocated to your account but not associated with an instance.

### Learner Lab Environment

In the AWS Academy Learner Lab environment:

- EC2 instances are suspended at the end of a session and restart when you start the lab again.
- You can monitor your spend using the information at the top of the lab interface.
- The lab environment provides a temporary AWS account with certain restrictions and a limited budget.
- While you can allocate and use Elastic IP addresses, it's important to be mindful of costs and release them when not in use.

## Resources

- [Exporting EC2 Instances](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ExportingEC2Instances.html)
- [Instance Addressing](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html)
- [Elastic IP Addresses](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)