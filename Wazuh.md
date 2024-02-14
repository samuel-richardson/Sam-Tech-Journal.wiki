# Wazuh Quick Install

## Installation
Based on [documentation](https://documentation.wazuh.com/current/quickstart.html), run the script and log in with the generated admin login.

## Adding Agents

Add a group for the agents being added. The groups can be accessed by the following screenshot.
<img width="421" alt="image" src="https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/1e4fd5bb-7560-49a3-abec-9288e3c238b8">

Similarly, add a new agent.
<img width="1138" alt="image" src="https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/70fd675a-a733-4f41-a0a3-e78f7009e957">

Complete the fields and use the generated command to install an agent on the machine to monitor, not the server.
<img width="485" alt="image" src="https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/9026c54d-2650-48a6-ab59-f8b3402619ee">

After adding the agent, it will show up in the agent's dashboard.

## Directory structure
The root for agents' data is `/var/losses.` The subdirectories contain important information that can be configured or found through the web interface. For example `/var/ossec/logs/alerts/alerts.json` contains the generated alerts.