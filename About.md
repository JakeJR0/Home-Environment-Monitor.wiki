# Home Environment Monitor(HEM) Overview

<p align="center" style="margin-bottom: 0px !important;">
  <img width="200" src="https://github.com/JakeJR0/Home-Environment-Monitor/blob/6a0f06b4ce062bc6c6ddabe026d901ec972c943d/Server/static/app_logo_black.svg" alt="Material Bread logo" align="center">
</p>

The HEM is a monitoring system used to mainly monitor the temperature and humidity of the house to then adjust the temperature to a desired temperature by the user, whether that is by controlling the fan, air conditioner or heater. HEM currently uses a [Flask Framework](https://github.com/pallets/flask) to make a website where the user can view and/or control the information from the censors i.e., temperature and humidity to then adjust it based off the data given by said censors. 

As of now, HEM can do the following:
- Store Environment Data via Censors
- Work with multiple people / accounts
- Control Smart Devices within the House
- Act on the environment data acquired

Below shows the current HEM front page:
![image](https://user-images.githubusercontent.com/98747226/196258503-a245d44e-6efa-4a5f-81fb-c2a101c5dd04.png)
