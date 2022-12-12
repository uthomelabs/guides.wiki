# Network inventory using an automated scanner
As Homelabs / HomeProd grows, you'll eventually want to get a handle on everything that is out there. If you are an enterprise, this is even more important to keep tabs on what is being introduced into your environment. It is _**literally**_ CIS Control #1. 

We are going to use a could-based tool called runZero (Formally rumble.run). (The irony is not lost we are using a cloud-based tool in a community known for HomeLabs and running it yourself; however you still have to deploy a local connector)

## Getting Started
### Requirements
1. A Linux box (or container)
2. A runZero account

### Make your runZero account

Head out to https://www.runzero.com/try/signup/ and get signed up. Once you sign up for the free-tier and get logged in, on the left hand side there is an option for "Deploy -> Deploy explorers"

![image](https://user-images.githubusercontent.com/31197701/206968306-b119169c-5dc8-4675-94d7-0567c746cb16.png)

You can choose whatever OS you like here, but this guide is going to do it on Linux. 

![rumble_deploy_exporer](https://user-images.githubusercontent.com/31197701/206968357-f17e4d83-945f-4807-82b1-41156cfb0cff.png)

Choose your options, and then wget the .bin file listed in the middle section. Be careful, this download URL is customized for your implementation.  Once you get the .bin file downloaded, perform the steps line by line as instructed in the above screenshot. Please note, you may need to resolve some dependencies (installing curl or wget for example). That is easily accomplished by:

`sudo apt-get install <package>`





