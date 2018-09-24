```java
import android.app.Notification;
import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.app.PendingIntent;
import android.content.Context;
import android.content.Intent;
import android.content.res.Resources;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.graphics.Color;
import android.os.Build;
import android.support.v4.app.NotificationCompat;

public class NotificationUtils {

    public static final String CHANNEL_ID = "channel-id";
    public static final String CHANNEL_NAME = "channel-name";

    public static final int PENDING_INTENT_REQUEST_CODE = 1000;
    public static final int NOTIFICATION_ID = 2000;


    public static void drinkNotify(Context context) {

        //get NotificationManager
        NotificationManager notificationManager = (NotificationManager) context.getSystemService(Context.NOTIFICATION_SERVICE);

        //create NotificationChannel if Android O or newer
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            NotificationChannel notificationChannel = new NotificationChannel(CHANNEL_ID,
                    CHANNEL_NAME,
                    NotificationManager.IMPORTANCE_HIGH);

            notificationManager.createNotificationChannel(notificationChannel);
        }


        /**
         * create NotificationCompat.Builder
         * 
         * and specify Notification attributes
         */
        NotificationCompat.Builder builder = new NotificationCompat.Builder(context, CHANNEL_ID)
                .setSmallIcon(android.R.drawable.ic_notification_overlay)
                .setLargeIcon(largeIcon(context))
                .setContentTitle("Title")
                .setContentText("Text")
                .setContentIntent(pendingIntent(context))
                .setDefaults(Notification.DEFAULT_SOUND |
                        Notification.DEFAULT_LIGHTS | Notification.DEFAULT_VIBRATE)
                .setColor(Color.GREEN)
                .setAutoCancel(true);

        /**
         * set Priority on builder if Android between JELLY_BEAN and O
         */
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
            builder.setPriority(Notification.PRIORITY_HIGH);
        }

        /**
         * build Notification and notify
         */
        notificationManager.notify(NOTIFICATION_ID, builder.build());
    }

    /**
     * create PendingIntent with REQUEST_CODE  , Intent which fired when clicked on the notification , FLAG_CANCEL_CURRENT
     * 
     * here MainActivity will appear when clicked on the notification
     * 
     * @param context
     * @return
     */
    private static PendingIntent pendingIntent(Context context) {

        Intent startActivityIntent = new Intent(context, MainActivity.class);

        return PendingIntent.getActivity(context,
                PENDING_INTENT_REQUEST_CODE,
                startActivityIntent,
                PendingIntent.FLAG_CANCEL_CURRENT);
    }

    /**
     * create Bitmap for largeIcon
     * 
     * @param context
     * @return
     */
    private static Bitmap largeIcon(Context context) {

        Resources res = context.getResources();
        Bitmap bitmap = BitmapFactory.decodeResource(res, android.R.drawable.alert_dark_frame);
        return bitmap;
    }
}
```