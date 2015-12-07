### Step 1. Initialize QuestSDK with your app key.

```java
    QuestSDK.init(context, YOUR_APP_KEY);
```

### Step 2. Authorization
```java
        QuestSDK.getInstance().auth(new AuthCallback() {
            @Override
            public void onComplete() {
                Log.d(TAG, "Auth complete");
                /* Start any request to Quest */
            }

            @Override
            public void onFailure(Throwable t) {
                Log.e(TAG, "Auth failure");
                /* Handle failure of authorization */
            }
        });
```

### Step 3. Start to request Quest backend.
Once authorization is completed successfully, you can start to request Quest backend