In order to run all of the examples, you will need to need to run through the following steps:

# Create or access an AWS Account and grant IAM privileges

1. Go to the [Amazon Web Services](https://aws.amazon.com/) page.
1. Select **Create a Free Account**.
1. If you don’t have any account with AWS, choose **I'm a New User**; Otherwise, select enter your credentials.
1. Enter your login information, contact and billing information and read/accept AWS terms. During the account creation process, you will need to enter a code into your phone for verification purposes.
1. Once you've completed the registration process, you will be sent an email with further instructions. You can access the console at anytime by clicking the [link here](https://console.aws.amazon.com/).
1. Setup a new user and permissions using the [IAM Console](https://console.aws.amazon.com/iam/).

# Fork the DevOps Essentials GitHub repository

1. If you don't have a GitHub account, create a free one by going to [GitHub Signup](https://github.com/signup/). Make a note of the userid you created (will refer to as `YOURGITHUBUSERID`)
1. [Login](https://github.com/login) to your GitHub account.
1. Go to the [devops-essentials](https://github.com/stelligent/devops-essentials) GitHub repository.
1. Click the **Fork** button. A message will display "Where do you want to fork this to?".
1. Click on the button that displays Fork to `YOURGITHUBUSERID`.
1. The command for cloning the DevOps Essentials GitHub repository will look something like this -
`git clone https://github.com/YOURGITHUBUSERID/devops-essentials.git`

# Create an OAuth token in GitHub

To integrate with GitHub, AWS CodePipeline uses OAuth tokens. Go to [GitHub's Token Settings](https://github.com/settings/tokens) to generate your token and ensure you enable the following two scopes:.

* **admin:repo_hook**, which is used to detect when you have committed and pushed changes to the repository
* **repo**, which is used to read and pull artifacts from public and private repositories into a pipeline

# Create an EC2 Key Pair

1. Access the list of key pairs by going to this [link](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#KeyPairs:sort=keyName).
1. Select **Create Key Pair** and enter a *unique name* in the **Key Pair Name** field and select **Create**. 1. Save the file onto your computer for future use. Select **Close**.

# Install and Configure the AWS CLI

1. Follow the [Installing the AWS Command Line Interface instructions](http://docs.aws.amazon.com/cli/latest/userguide/installing.html). Configure your AWS CLI, using this command:
`aws configure`
1. For more information, see [Configuring the AWS CLI](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html).