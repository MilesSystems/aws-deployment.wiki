These templates were adapted from the [1Strategy AWS VPC template](https://github.com/1Strategy/vpc-starter-template). It has been updated to include have a third tier of subnets for Data.

The template was deployed to the **Shared Networking** account via the AWS CLI using the specified parameters in the `./parameters` folder. The template has been deployed to two separate CloudFormation stacks for `prod` and `non-prod` environments. These VPCs are designed to be shared to various accounts using [AWS Resource Access Manager](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html) to reduce the amount of VPCs needed and to reduce overall networking operational overhead.

## Sharing VPCs to new accounts
VPCs are shared to accounts using [AWS Resource Access Manager](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html) from the Shared Networking account (374319930067). There are existing resource shares to current Miles Systems App accounts for the [Prod VPC](https://console.aws.amazon.com/ram/home?region=us-east-1#ResourceShareView:rsId=arn:aws:ram:us-east-1:374319930067:resource-share/8af75f4f-38d1-4db8-9aac-ff8f762da4da) and the [Non-Prod VPC]([https://ram-share-path](https://console.aws.amazon.com/ram/home?region=us-east-1#ResourceShareView:rsId=arn:aws:ram:us-east-1:374319930067:resource-share/31e1ed8b-278e-4dd7-b502-a0fb05072cf7)). You can edit these existing resource shares to add new account IDs or OU IDs as Shared principals by updating the CloudFormation template ([network-shares.yaml](../network-shares/network-shares.yaml)) and updating the [network-resource-shares](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/stackinfo?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A374319930067%3Astack%2Fnetwork-resource-shares%2F881a7bb0-adcd-11eb-b338-12305fa4f4bd) stack in the Networking account with the updated template.

Please note that subnet tags are not shared with the subnets themselves. Tags are account specific. To help make copying `Name` tags to new accounts easier, a script called [copy-subnet-tags.py](../../Scripts/copy-subnet-tags.py) has been created. Please refer to the [documentation](../../Scripts/README.md) for that script for more details.

![Networking Configuration](../../../Diagrams/Networking%20Diagram.png)

## IP address allocation
| Environment |   Region  | CloudFormation Stack Name | VPC CIDR Block | HA NAT?   | VPC Flow Logs? |
| :---------- | :-------: | :-----------------------: | :------------: | :-------: | :------------: |
| Non-Prod    | us-east-1 | [non-prod-network](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/stackinfo?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A374319930067%3Astack%2Fnon-prod-network%2F963871e0-adcb-11eb-967a-0ea47a628cf7) | 10.1.0.0/16    | `false`   | `false`        |
| Prod        | us-east-1 | [prod-network](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/stackinfo?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A374319930067%3Astack%2Fprod-network%2F1ada2f40-b7f1-11eb-b40f-12afb4d5f445)  | 10.0.0.0/16    | `true`    | `false`        |



## VPC Template Parameters

To deploy this VPC template, you'll need to know the VPC CIDR block, the three public, and three private subnet CIDR blocks. You will need to choose whether the VPC will support highly available NAT Gateways, or, by default, a more cost effective single NAT Gateway. You will also need to choose whether VPC Flow Logs will be enabled, or disabled (default behavior is disabled to reduce costs).

| Parameter                 | Description                   | Example      |
|---------------------------|-------------------------------|--------------|
| _VpcCidrParam_            | IPv4 CIDR block (/16 to /28)  | 10.0.0.0/16  |
| _PublicAZASubnetBlock_    | AZ A public subnet block      | 10.0.32.0/20 |
| _PublicAZBSubnetBlock_    | AZ B public subnet block      | 10.0.96.0/20 |
| _PublicAZCSubnetBlock_    | AZ C public subnet block      | 10.0.160.0/20|
| _PrivateAZASubnetBlock_   | AZ A private subnet block     | 10.0.0.0/19  |
| _PrivateAZBSubnetBlock_   | AZ B private subnet block     | 10.0.64.0/19 |
| _PrivateAZCSubnetBlock_   | AZ C private subnet block     | 10.0.128.0/19|
| _DataAZASubnetBlock_      | AZ A data subnet block        | 10.1.48.0/21 |
| _DataAZBSubnetBlock_      | AZ B data subnet block        | 10.1.112.0/21|
| _DataAZCSubnetBlock_      | AZ C data subnet block        | 10.1.176.0/21|
| _HighlyAvailable_         | Highly Available NAT config   |     true     |
| _EnableVpcFlowLogs_       | VPC Flow Logs                 |     true     |


To make it easier to specify these parameters on the command line, you can use the example Parameters files included in the `parameters/` directory.

## VPC Flow Logs

[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) is a feature that allows you to capture information about IP traffic going to and from network interfaces in your VPC. This template is configured to deliver this data to a CloudWatch Logs Group called `FlowLogs/<CloudFormation Stack Name>`. Enabling VPC Flow Logs will increase your monthly usage costs (see [VPC Flow Logs Pricing](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html#flow-logs-pricing) and [CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/) pages).

Per the AWS Docs, Flow logs can help you with a number of tasks, such as:
- Diagnosing overly restrictive security group rules
- Monitoring the traffic that is reaching your instance
- Determining the direction of the traffic to and from the network interfaces

VPC Flow Logs require an IAM role to give the VPC Flow Logs service permission to delivery flow logs to CloudWatch Logs. This IAM role only has permission to create and read CloudWatch log groups, log streams, and put log events.

## How to Deploy

### Prerequisites

If you'd like to deploy this stack via the command line, you'll need the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html). You'll need to have your CLI credentials configured properly by using either [AWS SSO CLI login](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) or [Access Keys](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-creds). You may also want to configure an AWS CLI [Named Profile](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html) for the specific account you want to deploy to.

### Validate/Lint Stack

```shell
aws cloudformation validate-template --template-body file://vpc.yaml
```

### Deploy Stack

You will need to verify you have the appropriate parameters file for the AWS Region and account/environment you want to deploy to. See `./parameters/<region>/<acct>.json`. For example `parameters/us-east-1/non-prod.json`.

Change directories to the parent of this repository (vpc-starter-template/)

Run this command in the AWS CLI (make sure to add `--profile <profile name>` if you're using a named profile):

```shell
# non-prod
aws cloudformation deploy --template-file vpc.yaml --stack-name non-prod-network --parameter-overrides file://parameters/us-east-1/non-prod.json

# prod
aws cloudformation deploy --template-file vpc.yaml --stack-name prod-network --parameter-overrides file://parameters/us-east-1/prod.json


```

### Update Stack

Updates to the stack can also be done using the deploy command above.

## Template Outputs/Exports

AWS CloudFormation supports [exporting Resource names and properties](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-exports.html). You can import these [Cross-Stack References](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-importvalue.html) in other templates. However, these outputs **only exist in the same account and region as the CloudFormation stack**. They will not work cross-account with shared VPCs.

This VPC template exports the following values for use in other CloudFormation templates. Each export is prefixed with the **Stack Name**. For example, if you name the stack "main-vpc" when you launch it, the VPC's public route table will be exported as "_main-vpc-public-rtb_"

| Export                         | Description                                          | Example         |
|--------------------------------|------------------------------------------------------|-----------------|
| _main-vpc-vpc-id_              | VPC Id                                               | vpc-1234abcd    |
| _main-vpc-vpc-cidr_            | VPC CIDR                                             | 10.0.0.0/16     |
| _main-vpc-public-rtb_          | Public Route table Id (shared by all public subnets) | rtb-1234abcd    |
| _main-vpc-public-az-a-subnet_  | AZ A public subnet Id                                | subnet-1234abcd |
| _main-vpc-public-az-b-subnet_  | AZ B public subnet Id                                |        ""       |
| _main-vpc-public-az-c-subnet_  | AZ C public subnet Id                                |        ""       |
| _main-vpc-private-az-a-subnet_ | AZ A private subnet Id                               | subnet-abcd1234 |
| _main-vpc-private-az-b-subnet_ | AZ A private subnet Id                               |        ""       |
| _main-vpc-private-az-c-subnet_ | AZ A private subnet Id                               |        ""       |
| _main-vpc-private-az-a-rtb_    | Route table for private subnets in AZ A              | rtb-abcd1234    |
| _main-vpc-private-az-b-rtb_    | Route table for private subnets in AZ B              |        ""       |
| _main-vpc-private-az-c-rtb_    | Route table for private subnets in AZ C              |        ""       |

