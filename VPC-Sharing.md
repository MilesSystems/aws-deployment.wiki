AWS allows VPC subnets to be shared from one account to another. This allows us to have a central place to manage
networking and reduce the overall network footprint (e.g., less NAT Gateways == lower costs). This idea is fully
discussed in an AWS Blog Post
titled [VPC sharing: A new approach to multiple accounts and VPC management](https://aws.amazon.com/blogs/networking-and-content-delivery/vpc-sharing-a-new-approach-to-multiple-accounts-and-vpc-management/)

At Miles Systems we have two VPCs: one for Production and another for Development. These VPCs are deployed to the Shared
Networking account (AWS Account ID 374319930067). From there, these accounts are shared to the Prod and Non-Prod
accounts using [AWS Resource Access Manager](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html). These
resource shares and managed via AWS CloudFormation in the ([network-shares.yaml](../network-shares/network-shares.yaml))
template file. This template is deployed as a stack to the Shared Networking account
called [network-resource-shares](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/stackinfo?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A374319930067%3Astack%2Fnetwork-resource-shares%2F881a7bb0-adcd-11eb-b338-12305fa4f4bd).
This stack contains two resource shares: [Prod VPC]()
and [Non-Prod VPC]([https://ram-share-path](https://console.aws.amazon.com/ram/home?region=us-east-1#ResourceShareView:rsId=arn:aws:ram:us-east-1:374319930067:resource-share/31e1ed8b-278e-4dd7-b502-a0fb05072cf7)).

While, it is possible to update the resource shares manually, it is **strongly encouraged** to make updates via
CloudFormation to avoid configuration drift.

![Networking Configuration](../../../Diagrams/Networking%20Diagram.png)

Please note that subnet tags are not shared with the subnets themselves. Tags are account specific. To help make
copying `Name` tags to new accounts easier, a script called [copy-subnet-tags.py](../../../Scripts/copy-subnet-tags.py)
has been created. Please refer to the [documentation](../../../Scripts/README.md) for that script for more details.