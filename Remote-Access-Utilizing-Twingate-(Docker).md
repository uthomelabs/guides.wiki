This lab is going to allow you to create remote access to your homelab utilizing principles of SASE and ZeroTrust in less than 15 minutes! We are going to be utilizing a service provided by Twingate under their free tier. 

Required Components:
1. A docker host 
3. An account on Twingate

What you don't need:
1. A static IP at home
2. Any form of dynamic DNS setup
3. Knowledge of certificates 
4. VPN configuration files
5. Forwarding any ports into your home network

** Folks that are using an ISP that utilizes CGNAT (Starlink users, looking at you) this is a FANTASTIC option to get access to your home network

# 1. Sign up for Twingate

Browse out to [Twingate](https://www.twingate.com) and select "Try for Free"

![image](https://user-images.githubusercontent.com/31197701/191670697-ed8d3dd8-a3da-434c-911e-ffd4256b9b07.png)

From here, you will need to choose what identity provider you'd like to authenticate against. 

After choosing your identity provider, the wizard will ask you a few marketing-style questions about how you intend to use the project. Proceed through them and on the last step you'll select a name / URL to access your home network.

![image](https://user-images.githubusercontent.com/31197701/191671632-5d786aca-4b1a-49b0-83f3-52c3009b6f53.png)

After this wizard, the main interface will load and you'll be asked to define a network:
![image](https://user-images.githubusercontent.com/31197701/191671811-53cdc806-1cdc-4ef4-93bd-88b270ac3b5d.png)
Choose your network type (Azure, AWS, etc.) For this example we are going to choose on-prem.

![image](https://user-images.githubusercontent.com/31197701/191671875-46d376d8-a66c-4e28-beb6-a0ecb8023146.png)

Once you choose on-prem, you'll see two connectors (for redundancy) that we need to deploy:

![image](https://user-images.githubusercontent.com/31197701/191671996-cdfc7f36-1e52-4075-90b5-92fde82e6952.png)

There are several options here, but we're going to go with docker:

![image](https://user-images.githubusercontent.com/31197701/191672133-2c5e5794-8467-49c4-97dd-935a73f8041a.png)

After you choose docker, you'll click generate tokens. Please protect these as they are the connectors into your new environment. For your convenience, the docker command is generated for you:

![image](https://user-images.githubusercontent.com/31197701/191672335-92644fef-b332-4278-a224-20a5e5fad788.png)

If all goes well, the connector light will light up indicating everything is connected:

![image](https://user-images.githubusercontent.com/31197701/191672830-3b2970f3-fbd9-4ac6-a833-2c90ce65c17c.png)

Now it is time to define a resource. Remember, be specific here as the whole idea behind SASE is to be specific in what we give access to. Sure, you can do the whole network, but if you JUST want access to Home Assistant; limit down to the host and IP of Home Assistant.

![image](https://user-images.githubusercontent.com/31197701/191673354-4f8baf2c-d429-4e87-83ad-e2473d407e4b.png)

Limiting just down to Home Assistant:

![image](https://user-images.githubusercontent.com/31197701/191673088-ed18f2f2-3ecb-4568-99e6-179ae162db08.png)

Now, let's define the users that are allowed to access this resource:

![image](https://user-images.githubusercontent.com/31197701/191673456-a414b352-17a5-4d3b-86a7-9c7d9a947ad4.png)

Here, you define the users or groups that will have access to this resource:

![image](https://user-images.githubusercontent.com/31197701/191673634-c443bdfd-c9d0-4d0c-b9e7-e135b236659d.png)

Once this is done, you are now free to test your resource. You will need to download the Twingate agent for whatever device you want to connect from. https://www.twingate.com/download/

![twingate-join](https://user-images.githubusercontent.com/31197701/206831661-b6746f29-e28c-468e-99e9-2afe5498fe55.png)

Once you run through the installer, you will need to authenticate your client to your Twingate environment. You defined this earlier in this guide.

![twingate-2idp](https://user-images.githubusercontent.com/31197701/206831669-411f537d-1503-46cd-9f80-3ffc9cb1a105.png)

Once you authenticate with your chosen IDP, Twingate will be open / running and you are free to test your resource.

![authd-to-twingate](https://user-images.githubusercontent.com/31197701/206831687-f4744fc7-266f-4262-b41d-e5c52af50162.png)


















