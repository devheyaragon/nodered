# Automatic logging and presentation Proserv & Theben LX


# 1 Automatic logging and presentation of Theben LX WeatherStation sensors
The automatic data logging and presentation is restricted to Theben Gateways only.
Setup:
1. Optional: Copy this group to a new Tab (if you make changes and don't want it be overwritten on next update!): Right click on the group border, Select 'Copy selected nodes', Paste in new Tab
1. In the 'Enable data collection?' blue node: 
  - Change the value to true 
  - Check the Inject once after 10 sec 
1. Save (Deploy)
1. Select the 'HARD reset' to recreat charts, wait a bit 
1. Open Netdata Dashboard from Aragon menu 'Extras' 
  - Look for 'Sensors' in the menu to the right, bottom
 
## Data Collection Process
Data collection operates on an event-driven based on the BAOS WebSocket protocol. 
Upon triggering by specific events, data values are captured and stored locally within a flow 
variable, serving as a temporary cache.

Separately, and irrespective of the initial data collection phase, Netdata periodically accesses 
this cached data by querying the flow variable. 
This approach ensures that the most recent data values are readily available for processing.

### Considerations on Data Collection Frequency
Netdata is set up to gather data at intervals of 5 seconds. Any updates that occur more frequently 
than this 5-second window will not be captured.


# 2. Automatic logging and presentation of proServ sensors ('#l' tagged datapoints) plus any energy-related datapoint
The automatic data logging and presentation is restricted to ProServ.

Preparations: Tag all relevant datapoints with '#l'in ETS

1. Optional: Copy this group to a new Tab (if you make changes and don't want it be overwritten on next update!): Right click on the group border, Select 'Copy selected nodes', Paste in new Tab
1. In the 'Enable data collection?' blue node: 
  - Change the value to true 
1. Select the 'HARD reset' to recreat charts, wait a bit 
1. Open Netdata Dashboard from Aragon menu 'Extras' 
  - Look for 'Sensors' in the menu to the right, bottom

How data collection works:
The data collection (reading the datapoints from the gateway) is asynchronous. The values are read and stored internally in a flow variable. The values are collected once per minute (default) or randomly (you need to modify). In the case you have more than ~40 datapoints, you should increase the reading interval to two minutes.
Independent of the data collection, Netdata queries this flow for values (cached in flow variable).  
(Tread safetty: In Javascript/Node-RED there are no threads, JavaScript is single threaded, it's impossible for two javascript statements to run at the same time.)

