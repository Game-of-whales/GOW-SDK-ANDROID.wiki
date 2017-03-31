On the previous step, we added the SDK to a project and made a connection to [gameofwhales.com](https://app.gameofwhales.com/#/). Now we are ready to init the SDK.

To send some information about purchases to **Game of Whales** and receive push notifications do the following steps:

Subscribe to events:

| Event | Description |
| ----- |---- |
| GOWBilling.onItemBoughtSuccess | It gives information about successful purchases |
| GOWBilling.onItemBoughtFailed | It gives information about failed purchases |
| GOWBilling.itemsReceived | It gives information about uncompleted purchases) |
| GOWController.notificationsReceived | It gives information about received push notifications |
| GOWController.currentNotificationsReceived | It gives information about current push notification (user has click on it) |
| GOWController.specialOfferOutdated |It gives information about outdated special offers | 

Call method:

```C#
GOW.init(Activity, skus);
```

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| Activity| Activity | yes | Apps' activity |
| skus | String[] | yes | The list of SKUs (products identifiers) |

For example:
```C#
GOW.init(getActivity(), skus);
```

After this you can call your method for purchase products. For example:

```C#
GOW.buy(sku)
```

After unzip the SDK files you can find an example of using the SDK inside _gow.android.plugin.example\app\src\main\java\com\x3m\gow_test\GOWTestActivity.java_ folder.
