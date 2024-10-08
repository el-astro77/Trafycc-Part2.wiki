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

- The instance remains on the same host computer[4].
- It maintains its public DNS name, private IP address, and any data on its instance store volumes[4].
- The public IPv4 address is retained if one was assigned to the instance[4].
- Any Elastic IP addresses associated with the instance remain associated[4].
- There is no new instance billing period started, unlike stopping and starting an instance[4].

### Rebooting Process

1. Log into the AWS account and access the EC2 console[6].
2. Find the instance needing a reboot[6].
3. Reboot the instance[6].

For detailed steps, visit: [Reboot an EC2 Instance](https://www.cloud.northwestern.edu/resources/howtos/reboot-an-ec2-instance/)[6]

### IP Address Considerations

If you want to publish a URL to the public and ensure it remains consistent, you have the following options:

1. **Use an Elastic IP address**: This is a static IPv4 address designed for dynamic cloud computing. 
2. **Use DNS with your domain**: You can specify the Elastic IP address in a DNS record for your domain.

### Fees and Costs

- Rebooting an instance does not incur additional charges[4].
- Elastic IP addresses may involve costs:
  - AWS charges for all public IPv4 addresses, including Elastic IP addresses.
  - You are charged for Elastic IP addresses that are allocated to your account but not associated with an instance.

## Amazon Machine Images (AMIs)

An Amazon Machine Image (AMI) is an image that provides the software required to set up and boot an Amazon EC2 instance[1]. Key points about AMIs:

- AMIs are specific to region, operating system, processor architecture, root device type, and virtualization type[1].
- You can launch multiple instances from a single AMI[1].
- You can create an AMI from your Amazon EC2 instances and use it to launch instances with the same configuration[1].
- AMIs can be copied to other AWS Regions and shared with other accounts[1].

For more information, visit: [Amazon Machine Images in Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)[1]

## EC2 Image Builder

EC2 Image Builder is a fully managed AWS service that centralizes image management for both virtual machine and container workloads[2]. It offers:

- Centralized image management for virtual machines and containers[2].
- Integration of organization-specific configurations[2].
- Security scanning of built images using Amazon Inspector[2].
- Distribution of hardened images across accounts and regions[2].

For a detailed overview and hands-on walkthrough, visit: [Centralize image administration using EC2 Image Builder](https://aws.amazon.com/blogs/mt/centralize-image-administration-for-virtual-machines-and-containers-using-ec2-image-builder/)[2]

## Resources

- [Amazon Machine Images in Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)[1]
- [Centralize image administration using EC2 Image Builder](https://aws.amazon.com/blogs/mt/centralize-image-administration-for-virtual-machines-and-containers-using-ec2-image-builder/)[2]
- [Automate Image Creation in AWS with EC2 Image Builder (Video)](https://www.youtube.com/watch?v=K5d2VdByohs)[3]
- [What happens when I reboot an EC2 instance?](https://stackoverflow.com/questions/637790/what-happens-when-i-reboot-an-ec2-instance)[4]
- [Stop and start Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html)[5]
- [Reboot an EC2 Instance](https://www.cloud.northwestern.edu/resources/howtos/reboot-an-ec2-instance/)[6]