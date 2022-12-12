# Network inventory using an automated scanner
As Homelabs / HomeProd grows, you'll eventually want to get a handle on everything that is out there. If you are an enterprise, this is even more important to keep tabs on what is being introduced into your environment. It is _**literally**_ CIS Control #1. 

We are going to use a could-based tool called runZero (Formally rumble.run). (The irony is not lost we are using a cloud-based tool in a community known for HomeLabs and running it yourself; however you still have to deploy a local connector)

## Getting Started
### Requirements
1. A Linux box (or container)
     * LXC is great for this
     * 1 CPU Core
     * 512MB of ram
     * Install chrome so you can get screenshots of the web portals it finds
2. A runZero account

### Make your runZero account and deploy the explorer

Head out to https://www.runzero.com/try/signup/ and get signed up. Once you sign up for the free-tier and get logged in, on the left hand side there is an option for "Deploy -> Deploy explorers"

![image](https://user-images.githubusercontent.com/31197701/206968306-b119169c-5dc8-4675-94d7-0567c746cb16.png)

You can choose whatever OS you like here, but this guide is going to do it on Linux. 

![rumble_deploy_exporer](https://user-images.githubusercontent.com/31197701/206968357-f17e4d83-945f-4807-82b1-41156cfb0cff.png)

Choose your options, and then wget the .bin file listed in the middle section. Be careful, this download URL is customized for your implementation.  Once you get the .bin file downloaded, perform the steps as instructed. Please note, you may need to resolve some dependencies (installing curl or wget for example). That is easily accomplished by:

`sudo apt-get install <package>`

Let's get chrome installed so we get screenshots of web pages being hosted on our local network

```
sudo wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

Now that chrome is installed, we can get runZero setup

```
sudo wget <url>  
sudo chmod u+x <bin file you downloaded>  
./ <bin file you downloaded>
```

Once the installation completes, you'll be greeted with some ASCII art that shows the runZero log, a well as what instance it has connected to. 

You can verify the installation by browsing to `Deploy -> Registered Explorers`
![image](https://user-images.githubusercontent.com/31197701/206970728-904d9bf7-e112-445f-b67a-ce9d6c8522cd.png)

Now with your explorer deployed, you are ready for your first scan. 

### Performing your first scan

In the WebUI, browse to `Tasks -> Scheduled` From here, you can configure your first standard scan. The defaults are good enough for now (you can tweak them later) but go ahead and deploy a scan for the local subnet and feel free to make it recurring on whatever cadence you like.

![image](https://user-images.githubusercontent.com/31197701/206971334-40623f4b-6168-458a-9b2f-2a27f76e5d3b.png)

After selecting your options, the default 'ok' is to kick off the scan. Go ahead and do so, and wait about 5 minutes or so. 

### Using runZero
You now can browse around the various features of runZero. Start with the summary screen, and then drill down in areas that interest you. As the scanner scans the network on the cadence you set, new devices that have been introduced will be added to your web portal.

![image](https://user-images.githubusercontent.com/31197701/206979081-7e1721df-6ec1-4bbd-a791-1e0384d169ac.png)

The real power comes when we are trying to identify / correlate information across the entire enterprise.  Let's say, for example, we want to see everywhere TLS 1.1 was detected. Select `Inventory -> Assets`

![image](https://user-images.githubusercontent.com/31197701/206979677-f8d51bfa-5cf2-4980-bb4c-6f564a1f10d3.png)

In the search window, you can now type: `attribute:"tls.stack" and tls.stack:="openssl=1.1"`

![image](https://user-images.githubusercontent.com/31197701/206979838-bce4d917-5fa0-479b-8430-fb569863e8cc.png)

Look how quickly you can instantly gain valuable insight into the services / protocols running on your network. Next time a vuln drops for a certain library / piece of software...you will be MUCH better prepared to triage its impact. 

