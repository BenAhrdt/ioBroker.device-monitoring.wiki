Welcome to the ioBroker.device-monitoring wiki!

## **ioBroker.device-monitoring** 

is an ioBroker adapter that continuously watches selected device states and generates info, warning, or alarm notifications when configured limits, timeouts, or invalid values occur. 

- It works independently of specific device adapters, so it can monitor any ioBroker state, including aliases and user-created states. 
- Each monitored state can have its own thresholds, timeout rules, response times, and per-event notification level. 
- It supports change-based alerts, including absolute and percentage changes from the previous value, with separate positive and negative directions. 
- Notifications can be routed by severity through ioBroker’s notification manager, for example info by email, warnings by Telegram, and alarms by Pushover. 
- Additional features include Cron-based recurring summaries, configurable quiet periods, recovery notifications, and JSON event output for further automation. 