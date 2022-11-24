# Overview

One of the most important good practices to follow with regard to passwords and account security is to use a password manager. There are a lot of options out there - some free, some paid, some in-between. A really good one that is open source, has good free and self-hosted options, and is what a lot of people would call a "good" password manager is [Bitwarden](https://bitwarden.com/). While they do have hosted options and paid features that you can sign up for we will be focusing on self-hosting it in this guide.

## Why self-host?

In today's world there are increasingly more data breaches, companies selling off user data, and many closed-source products that users have no way of knowing anything about from a security standpoint. We are often left having to just trust whatever SaaS company we have been suckered into paying for their software and services. Whether it be to save money or because you are concerned about privacy or the security of your data it is an enticing alternative to host software yourself so that you have the peace of mind and fewer monthly services to pay for. Some people really don't want to devote the time and effort it might take to self-host things but many home labbers don't mind and hopefully this can be something that helps.

## Prerequisites

This guide will be walking you how to get a server up and running using Docker. If you don't have experience with Docker that's fine... we'll walk through all the steps together. The basics that you will need are:
* A computer or server to run the server-side software on:
  * You could learn by just installing Docker on your computer and running it locally
  * Get a spare computer on your home network up and running with Docker
  * Get a cloud-hosted server/VPS: AWS, Google Cloud, Digital Ocean, Linode, etc.
* The Docker software:
  * The Docker Desktop software for macOS/Windows
  * Linux-native Docker packages

## Choosing a server implementation

