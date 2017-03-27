Previous steps we added SDK to project, and made connection to [gameofwhales.com](https://app.gameofwhales.com/#/). Now we are ready to init SDK.

To send some information about purchases to **Game of Whales** and receive push notifications do the following steps:

Subscribe to events:

| Event | Description |
| ----- |---- |
| GOWBilling.onItemBoughtSuccess | It gives information about success purchases |
| GOWBilling.onItemBoughtFailed | It gives information about failed purchases |
| GOWBilling.itemsReceived | It gives information about uncompleted purchases) |
| GOWController.notificationsRecieved | |
| GOWController.currentNotificationsRecieved | |
| GOWController.specialOfferOutdated |It gives information about outdated special offers | 

Call method:

```C#
GOW.init(Activity, skus);
```

