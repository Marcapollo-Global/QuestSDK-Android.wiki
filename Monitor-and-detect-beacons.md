### Monitor and detect beacons.

To start monitoring beacons with the same UUID, you can just create a Beacon with UUID configured correctly while set both major and minor to 0.

```java
public class ScanBeaconListActivity extends BeaconListActivity implements BeaconMonitorConsumer {

    private static final String TAG = "ScanBeaconListActivity";

    public static final String ARG_TARGET_TO_SCAN = "target_to_scan";

    private Beacon mTargetBeaconGroup;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        mTargetBeaconGroup = getIntent().getParcelableExtra(ARG_TARGET_TO_SCAN);
    }

    @Override
    public void onStart() {
        super.onStart();

        if (mTargetBeaconGroup != null) {
            QuestSDK.getInstance().setBeaconMonitorConsumer(this);
            QuestSDK.getInstance().startMonitoring(mTargetBeaconGroup);
        }
    }

    @Override
    public void onStop() {
        super.onStop();

        if (mTargetBeaconGroup != null) {
            QuestSDK.getInstance().stopMonitoring(mTargetBeaconGroup);
            QuestSDK.getInstance().setBeaconMonitorConsumer(null);
        }
    }

    @Override
    public void didRangeBeacons(Collection<Beacon> collection) {
        Log.d(TAG, "didRangeBeacons");
        /* Handle the detected beacons */
    }
}
```