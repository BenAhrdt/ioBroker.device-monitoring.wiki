## Instance settings

<img width="1155" height="773" alt="image" src="https://github.com/user-attachments/assets/28fcc8ea-1e31-488a-b618-57ea9cda45fa" />


## Warning notification template

<img width="1085" height="367" alt="image" src="https://github.com/user-attachments/assets/debb3c5a-4c9a-4367-a945-a091af428995" />





```The state {{state}} of device {{device}} has exceeded the configured warning limit ({{warningLimits}}) with a value of {{value}} {{unit}} ({{remark}}){{warningResponseTime}}{{changeFrom}}```

## Alarm notification template

<img width="1071" height="376" alt="image" src="https://github.com/user-attachments/assets/f33fbe76-4b88-46a4-9f40-b5acac569dc1" />

``` The state {{state}} of device {{device}} has exceeded the configured alarm limit ({{alarmLimits}}) with a value of {{value}} {{unit}} ({{remark}}){{alarmResponseTime}}{{changeFrom}} ```

## Timeout notification template

```The state {{state}} of device {{device}} has not reported for at least {{timeout Minutes}} minutes. Last update: {{lastUpdate}} ({{remark}})```

## Invalid source notification template

```Invalid or deleted source for {{device}} / {{state}}: {{sourceId}} ({{remark}}){{invalidResponseTime}}```

## Invalid value notification template

```Ungültiger Wert bei Gerät: {{device}} / {{state}}: {{sourceId}} ({{sourceId}}) ({{remark}}){{invalidResponseTime}}```

## Recovered after limit violation

```{{device}} / {{state}} is back to normal: {{value}} {{unit}} ({{remark}})```

## Recovered after update timeout

```The state {{state}} for device {{device}} has reported back following the timeout alarm: Set timeout: {{timeoutMinutes}}; time of last update: {{lastUpdate}}. ({{remark}})```

