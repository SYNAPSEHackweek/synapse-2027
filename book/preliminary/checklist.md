# Checklist

```{admonition} Complete this checklist BEFORE the hackweek!
:class: attention

<div>
  <input type="checkbox" name="checklist-1">
  <label for="checklist-1">Create an Earthdata Login</label>
</div>
<div>
  <input type="checkbox" name="checklist-2">
  <label for="checklist-2">Create a GitHub Account</label>
</div>
<div>
  <input type="checkbox" name="checklist-3">
  <label for="checklist-3">Login to the CryoCloud JupyterHub</label>
</div>
<div>
  <input type="checkbox" name="checklist-4">
  <label for="checklist-4">Say Hello on Slack</label>
</div>
<div>
  <input type="checkbox" name="checklist-5">
  <label for="checklist-5">Nerd Nite: Consider the Possibilites!</label>
</div>
<div>
  <input type="checkbox" name="checklist-6">
  <label for="checklist-6">Review PACE Mission Information & Trainings</label>
</div>
```

## Earthdata

Each participant will need an Earthdata login to access NASA data. You will need to know your Earthdata username and password.
If you do not already have an Earthdata login, then navigate to the [Earthdata login] page,
register, and record your username and password somewhere for use during the hackweek.

## GitHub

{term}`GitHub` is a hosting service for {term}`git` repositories, enabling us to collaborate on code within and across teams.
There are two reasons you are required to have a GitHub account for the hackweek:
1. GitHub is the authentication provider for access to the event {term}`JupyterHub`.
2. Project teams will be encouraged to use GitHub to collaborate on code.
If you do not already have a GitHub account, sign up at https://github.com.
You will need to answer a few required questions in the following dialogs.
Be sure to save your username and password somewhere for use during the hackweek.

## StratusGeo

We are partnering with {term}`StratusGeo`, which is a {term}`JupyterHub` built for NASA Earth science communities.
All that is required to write and run code on this web platform is a browser and a {term}`GitHub` account for authentication.
Please follow these instructions which will guide you through gaining access to the StratusGeo.

1. Fill out the [Getting started with StratusGeo] form to provide your GitHub username and other information to get you on the hub.
   The "Award Number" was sent in a welcome email.

2. A day or two after registering, you will receive an invite to the `StratusGeoUsers` team within the StratusGeo organization.
   This will be an email from GitHub at the email you linked to your GitHub profile.
   ***Accept this invitation within 7 days, before it becomes invalid.***
   `StratusGeoUsers` team membership provides you with access to the StratusGeo.
   You will be invited to join our Slack Workspace at the same time.

3. Browse over to the [StratusGeo JupyterHub] to confirm access. You will need your GitHub username and password to sign on.

Feel free to choose and start a server.
To shut a server down when you are done exploring, please navigate to `File` > `Hub Control Panel` and click the `Stop my Server` button.
We ask you to do this on every use because keeping a session active uses AWS resources that are billed per time of use.
If you forget this step, the server will shut down automatically after 90 min of no use.
*To save our community money, when you are finished working for the day it is really helpful for you to manually stop your server before logging out of your JupyterHub session.*

:class: warning

When you get to the "Server Options" page after logging in at {{ jupyterhub_url }}, you can select 'StratusGeo Python Image', which is a cryo-geo-ocean environment maintained by the StratusGeo team. Other environments are also available, so feel free to explore the options and choose the one that best suits your needs.


![server_options](../img/server_options.png)


## Slack

You will receive a Slack Workspace invite after you sign up for StratusGeo.
Add yourself to the `#synapse_hackweek` channel at {{ slack_workspace_url }} to join the community, get updates, develop project ideas, and ask questions.

## Review Material

There is way more than one-week’s worth of information about PACE! We suggest reviewing some of the following material before the hackweek:
* videos and slides from the [2022 training course]
* videos and tutorials from the [2024 hackweek]
* video on [group work dynamic] from the 2024 hackweek
* the [Ocean Color Help Hub] collection of tutorials and videos


[Earthdata login]: https://urs.earthdata.nasa.gov/
[StratusGeo]: https://book.stratusgeo.org/
[Getting started with StratusGeo]: https://docs.google.com/forms/d/e/1FAIpQLScb2B5LRy7qU9qDfUp5a51n87sumOxivXbQhc02wFX_FxEbXg/viewform
[StratusGeo JupyterHub]: https://hub.stratusgeo.org/hub/login
[2022 training course]: https://www.us-ocb.org/pace-mission-training-activity/
[2024 hackweek]: https://pacehackweek.github.io/pace-2024/intro.html
[group work dynamic]: https://www.youtube.com/watch?v=kvFtrC2VwDA
[Ocean Color Help Hub]: https://oceancolor.gsfc.nasa.gov/resources/docs/tutorials/
