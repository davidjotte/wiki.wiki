
![Synology Install TiddlyWiki With Portainer](https://mariushosting.com/wp-content/uploads/2024/05/Synology-Install-TiddlyWiki-With-Portainer.png)

My **previous guide for TiddlyWiki** involved the use of [**[Task Scheduler](https://mariushosting.com/how-to-install-tiddlywiki-on-your-synology-nas/)**](https://mariushosting.com/how-to-install-tiddlywiki-on-your-synology-nas/). Today I’m offering a recommended and excellent alternative for installing the latest TiddlyWiki version via **Portainer**. TiddlyWiki is a personal wiki and a **non-linear notebook** for organizing and sharing complex information. It is an open-source single page application wiki in the form of a single HTML file that includes CSS, JavaScript, and the content. It is designed to be easy to customize and re-shape depending on application. In this step by step guide I will show you how to install **TiddlyWiki** on your **Synology NAS** using Docker & Portainer.

## 



- ## **STEP 3**

Go to **File Station** and open the docker folder. Inside the docker folder, create one new folder and name it **tiddlywiki**. Follow the instructions in the image below.  
**Note**: Be careful to enter only lowercase, not uppercase letters.

![TiddlyWiki Synology NAS Set up 1](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Synology-NAS-Set-up-1.png)

- ## **STEP 4**

Log into Portainer using your username and password. On the left sidebar in Portainer, click on **Stacks** then **\+ Add stack**. Follow the instructions in the image below.

![1 Synology Portainer Add Stack](https://mariushosting.com/wp-content/uploads/2022/08/1-Synology-Portainer-Add-Stack.png)

- ## **STEP 5**

In the Name field type in **tiddlywiki**. Follow the instructions in the image below.

**Note:** Copy Paste the code below in the Portainer Stacks **Web editor**.

```
services:
  tiddlywiki:
    container_name: TiddlyWiki
    image: jbardi/tiddlywiki5-lazy-images:latest
    security_opt:
      - no-new-privileges:false
    environment:
     USERNAME: <span><strong>marius</strong></span>
     PASSWORD: <span><strong>mariushosting</strong></span>
    volumes:
      - /volume1/docker/tiddlywiki:/var/lib/tiddlywiki:rw
    ports:
      - 5645:8080
    restart: on-failure:5
```

**Note**: Before you paste the code above in the Web editor area below, change the value for **USERNAME**. Type in your own username. marius is an example for a username.  
**Note**: Before you paste the code above in the Web editor area below, change the value for **PASSWORD**. Type in your own password. mariushosting is an example for a password.

![TiddlyWiki Portainer Synology NAS Set up 2 new 2026](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Portainer-Synology-NAS-Set-up-2-new-2026.png)

- ## **STEP 6**

Scroll down on the page until you see a button named **Deploy the stack**. Click on it. Follow the instructions in the image below. The installation process can take up to a few minutes. It will depend on your Internet speed connection.

![TiddlyWiki Portainer Synology NAS Set up 3 new 2026](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Portainer-Synology-NAS-Set-up-3-new-2026.png)

- ## **STEP 7**

If everything goes right, you will see the following message at the top right of your screen: “**Success Stack successfully deployed**“.

![TiddlyWiki Synology NAS Set up 4](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Synology-NAS-Set-up-4.png)

- ## **STEP 8**

[**[🟢Please Support My work by Making a Donation](https://mariushosting.com/support-my-work/)**](https://mariushosting.com/support-my-work/). Almost **99,9%** of the people that install something using my guides **forget to support my work**, or just **ignore STEP 1**. I’ve been very honest about this aspect of my work since the beginning: I don’t run any ADS, I don’t require subscriptions, paid or otherwise, I don’t collect IPs, emails, and I don’t have any referral links from Amazon or other merchants. I also don’t have any POP-UPs or COOKIES. I have repeatedly been told over the years how much I have contributed to the community. It’s something I love doing and have been honest about my passion since the beginning. But **I also Need The Community to Support me Back** to be able to continue doing this work.

- ## **STEP 9**

The installation process can take up to a few seconds/minutes. It will depend on your Internet speed connection. Now open your browser and type in **http://synology-ip-address:5645/** Add your own **Username** and **Password** you have previously created at **STEP 5**. Click **Sign In**. Follow the instructions in the image below.

![TiddlyWiki Synology NAS Set up 5](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Synology-NAS-Set-up-5.png)

- ## **STEP 10**

You can start adding your first post. Follow the instructions in the image below.

![TiddlyWiki Synology NAS Set up 6](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Synology-NAS-Set-up-6.png)

- ## **STEP 11**

After adding your first post, save it. Follow the instructions in the image below.

![TiddlyWiki Synology NAS Set up 7](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Synology-NAS-Set-up-7.png)

- ## **STEP 12**

You can change your current TiddlyWiki theme by clicking the little gear icon at the top of the page. Click “**Palette**“. Follow the instructions in the image below.

![TiddlyWiki Synology NAS Set up 8](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Synology-NAS-Set-up-8.png)

- ## **STEP 13**

Your new TiddlyWiki skin at a glance!

![TiddlyWiki Synology NAS Set up 9](https://mariushosting.com/wp-content/uploads/2024/05/TiddlyWiki-Synology-NAS-Set-up-9.png)

Enjoy TiddlyWiki!

## **

🆘TROUBLESHOOTING

**

If you encounter issues by using this container, make sure to check out the [**[Common Docker issues](https://mariushosting.com/synology-common-docker-issues-and-fixes/)**](https://mariushosting.com/synology-common-docker-issues-and-fixes/) article.

**Note**: If you want to run the TiddlyWiki container over HTTPS, check [**[How to Run Docker Containers Over HTTPS](https://mariushosting.com/synology-how-to-run-docker-containers-over-https/)**](https://mariushosting.com/synology-how-to-run-docker-containers-over-https/). In order to make TiddlyWiki work via HTTPS, it’s mandatory to activate [**[WebSocket](https://mariushosting.com/synology-some-docker-containers-need-websocket/)**](https://mariushosting.com/synology-some-docker-containers-need-websocket/).

**Note**: Can I run Docker on my Synology NAS? [**[See the supported models](https://mariushosting.com/can-i-run-docker-on-my-synology-nas/)**](https://mariushosting.com/can-i-run-docker-on-my-synology-nas/).  
**Note**: [**[How to Back Up Docker Containers on your Synology NAS.](https://mariushosting.com/synology-how-to-back-up-docker-containers/)**](https://mariushosting.com/synology-how-to-back-up-docker-containers/)  
**Note**: Find out [**[how to update the TiddlyWiki container](https://mariushosting.com/synology-how-to-update-docker-image/)**](https://mariushosting.com/synology-how-to-update-docker-image/) with the latest image.  
**Note**: [**[How to Free Disk Space on Your NAS if You Run Docker](https://mariushosting.com/synology-how-to-free-disk-space-on-your-nas-if-you-run-docker/)**](https://mariushosting.com/synology-how-to-free-disk-space-on-your-nas-if-you-run-docker/).  
**Note**: [**[How to Schedule Start & Stop For Docker Containers](https://mariushosting.com/synology-schedule-start-stop-for-docker-containers/)**](https://mariushosting.com/synology-schedule-start-stop-for-docker-containers/).  
**Note**: **[[How to Activate Email Notifications](https://mariushosting.com/synology-how-to-activate-email-notifications/)](https://mariushosting.com/synology-how-to-activate-email-notifications/)**.  
**Note**: [**[How to Add Access Control Profile on Your NAS](https://mariushosting.com/synology-how-to-add-access-control-profile-on-your-nas/)**](https://mariushosting.com/synology-how-to-add-access-control-profile-on-your-nas/).  
**Note**: [**[How to Change Docker Containers Restart Policy](https://mariushosting.com/synology-how-to-change-docker-containers-restart-policy/)**](https://mariushosting.com/synology-how-to-change-docker-containers-restart-policy/).  
**Note**: [**[How to Use Docker Containers With VPN](https://mariushosting.com/synology-how-to-use-docker-containers-with-vpn/)**](https://mariushosting.com/synology-how-to-use-docker-containers-with-vpn/).  
**Note**: [**[Convert Docker Run Into Docker Compose](https://mariushosting.com/synology-convert-docker-run-into-docker-compose/)**](https://mariushosting.com/synology-convert-docker-run-into-docker-compose/).  
**Note**: **[[How to Clean Docker](https://mariushosting.com/synology-how-to-clean-docker/)](https://mariushosting.com/synology-how-to-clean-docker/)**.  
**Note**: **[[How to Clean Docker Automatically](https://mariushosting.com/synology-how-to-clean-docker-automatically/)](https://mariushosting.com/synology-how-to-clean-docker-automatically/)**.  
**Note**: [**[Best Practices When Using Docker and DDNS](https://mariushosting.com/synology-best-practices-when-using-docker-and-ddns/)**](https://mariushosting.com/synology-best-practices-when-using-docker-and-ddns/).  
**Note**: [**[Some Docker Containers Need WebSocket](https://mariushosting.com/synology-some-docker-containers-need-websocket/)**](https://mariushosting.com/synology-some-docker-containers-need-websocket/).  
**Note**: [**[Find out the Best NAS Models For Docker](https://mariushosting.com/synology-best-nas-for-docker/)**](https://mariushosting.com/synology-best-nas-for-docker/).  
**Note**: [**[Activate Gmail SMTP For Docker Containers](https://mariushosting.com/synology-activate-gmail-smtp-for-docker-containers/)**](https://mariushosting.com/synology-activate-gmail-smtp-for-docker-containers/).

This post was updated on Thursday / January 9th, 2025 at 7:59 PM