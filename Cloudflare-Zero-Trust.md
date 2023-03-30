In this guide we'll walk you through the process of getting a Cloudflare tunnel set up and exposing a service to the public Internet that lives inside your network. Doing this through Cloudflare is a really convenient batteries-included option that gives everyone a lot of protections by default and for free!

## Prerequisites

The main prerequisite that we'll be assuming for this guide is that you already have a Cloudflare account, a configured domain there, and DNS being hosted there for the domain. Additional prerequisites:

* A computer or server to run this on
* Docker and Docker Compose set up on the computer or server

If this is the first service you are setting up, go ahead and make a directory to contain the relevant files we will be working with:
```sh
mkdir lab-guides && cd lab-guides
touch docker-compose.yml
```

## Setting up a tunnel

To get started you will need to first need to get a token from Cloudflare. To do that sign into your [Cloudflare dashboard](https://one.dash.cloudflare.com), expand `Access` in the sidebar on the left and click `Tunnels`. On the Tunnels page click the button labeled `Create a tunnel`.

![Cloudflare Create Tunnel](https://user-images.githubusercontent.com/1640672/228775478-303ef8ea-f75a-4160-8d34-b3665b06bad6.png)

In the box give it a name such as `My Services` or the name of the server you are running it on and then click `Next`. Once you've done that go ahead and click the button for `Docker` instructions. Make sure you copy the token that it gives you the command it shows. You certainly _can_ run the container just as they show without using Docker Compose but we're going to have you do it using Compose so that it can be saved to a file and the container can be recreated/updated easily at will.

![Cloudflare Docker Token](https://user-images.githubusercontent.com/1640672/228777810-7c5e19d9-cb44-4f2d-9ae5-e291af8ea1a2.png)

Once you have a token you need to add the following to your `docker-compose.yml` file:

```yml
services:
  cloudflared-tunnel:
    image: "cloudflare/cloudflared:latest"
    container_name: "cloudflared-tunnel"
    command:
      - "tunnel"
      - "--no-autoupdate"
      - "run"
      - "--token"
      - "<CLOUDFLARE TOKEN>"
    restart: "on-failure"
```

With all of that in place go ahead and bring up the service:

```sh
$ docker compose up -d cloudflared-tunnel
[+] Running 4/4
 ⠿ cloudflared-tunnel Pulled                                                                                                         4.8s
   ⠿ 383e1c5dd0c1 Pull complete                                                                                                      1.1s
   ⠿ c59673e9fae3 Pull complete                                                                                                      1.7s
   ⠿ a5c9ac488186 Pull complete                                                                                                      2.2s
[+] Running 2/2
 ⠿ Network lab-guides_default    Created                                                                                             0.1s
 ⠿ Container cloudflared-tunnel  Started                                                                                             1.8s
```

If all of that went well you should be able to look back in your browser at the create tunnel flow that is in progress and see your tunnel connector listed like this:

![Cloudflare Connector](https://user-images.githubusercontent.com/1640672/228977112-92776133-f261-476d-af51-a44b8caeb998.png)

With that in place, click `Next` at the bottom to go to the final configuration page. This is where we can actually begin setting up the public-facing subdomains that map to our internal services.

## Adding services

For this part we'll assume you have a service set up in your `docker-compose.yml` already that is up and running. Other lab guides can help you get services running that you may be interested in but let's use an example of having a [Bitwarden](https://github.com/uthomelabs/guides/wiki/Bitwarden) service running. If I wanted to expose this service to the Internet all I need to do now is map a public hostname to the internal service relative to where the Cloudflare tunnel is running on my network. Choose a useful subdomain, select the domain from the dropdown, and then tell it where to proxy to on your internal network.

![Cloudflare Hostname](https://user-images.githubusercontent.com/1640672/228981421-962bb9b1-7519-4314-9491-f9bbaae9b0bf.png)

Click `Save tunnel` to save it and if all goes well you should now be able to access your service publicly with some automatic safeguards built in. Cloudflare will shield your service from DoS/DDoS attacks and has free WAF protection that covers at least the most common attack types.