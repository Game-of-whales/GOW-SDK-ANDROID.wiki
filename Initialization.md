>This article is for SDK 1.0.0 only.

On the previous step, we added the SDK to a project and made a connection to [gameofwhales.com](https://app.gameofwhales.com/#/). Now we are ready to init the SDK.

To send the information about purchases to **Game of Whales** and receive push notifications do the following steps:

Subscribe to events:

| Event | Description |
| ----- |---- |
| GOWBilling.onItemBoughtSuccess | Gives information about successful purchases |
| GOWBilling.onItemBoughtFailed | Gives information about failed purchases |
| GOWBilling.itemsReceived | Gives information about uncompleted purchases |
| GOWController.notificationsReceived | Gives information about received push notifications |
| GOWController.currentNotificationsReceived | Gives information about current push notification (user should click on it) |
| GOWController.specialOfferOutdated |Gives information about outdated special offers | 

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

After that, you can call your method for purchase products. For example:

```C#
GOW.buy(sku)
```

You can find an example of using the SDK inside after unzipping the SDK files  _gow.android.plugin.example\app\src\main\java\com\x3m\gow_test\GOWTestActivity.java_ folder.
