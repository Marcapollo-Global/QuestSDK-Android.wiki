
```java
QuestSDK.getInstance().listBeaconNotifications(beacon, new QueryCallback<ListResult<Notification>>() {
    @Override
    public void onComplete(ListResult<Notification> result) {
        /* handle notifications */
    }

    @Override
    public void onFailure(Throwable t) {
        Log.e(TAG, "List Beacon Notifications failure");
    }
});
```