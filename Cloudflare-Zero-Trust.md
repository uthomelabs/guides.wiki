In this guide we'll walk you through the process of getting a Cloudflare tunnel set up and exposing a service to the public Internet that lives inside your network. Doing this through Cloudflare is a really convenient batteries-included option that gives everyone a lot of protections by default and for free!

## Prerequisites

The main prerequisite that we'll be assuming for this guide is that you already have a Cloudflare account, a configured domain there, and DNS being hosted there for the domain. Additional prerequisites:

* A computer or server to run this on
* Docker and Docker Compose set up on the computer or server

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
docker compose up -d
```