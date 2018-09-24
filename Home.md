# Code_00_Notification:

## 1. define constants
```java
    public static final String CHANNEL_ID = "channel-id";
    public static final String CHANNEL_NAME = "channel-name";
    
    public static final int PENDING_INTENT_REQUEST_CODE = 1000;
    public static final int NOTIFICATION_ID = 2000;
```

## 2. get NotificationManager
```java
NotificationManager notificationManager = (NotificationManager) context.getSystemService(Context.NOTIFICATION_SERVICE);

```

## 3. create NotificationChannel (Android O)
```java
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            NotificationChannel notificationChannel = new NotificationChannel(CHANNEL_ID,
                    CHANNEL_NAME,
                    NotificationManager.IMPORTANCE_HIGH);

            notificationManager.createNotificationChannel(notificationChannel);
        }

```
## 4. create helper methods
```java
   private static PendingIntent pendingIntent(Context context) {

       Intent startActivityIntent = new Intent(context, MainActivity.class);
        
       return PendingIntent.getActivity(context,
               PENDING_INTENT_REQUEST_CODE,
               startActivityIntent,
               PendingIntent.FLAG_CANCEL_CURRENT);
   }
```
```java
    private static Bitmap largeIcon(Context context) {

        Resources res = context.getResources();
        Bitmap bitmap = BitmapFactory.decodeResource(res, android.R.drawable.stat_notify_sdcard);
        return bitmap;
    }
```

## 5. create NotificationCompat.Builder
```java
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

```

## 6. setPriority (Android JELLY_BEAN)
```java
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
            builder.setPriority(Notification.PRIORITY_HIGH);
        }
```

## 7. build Notification and notify
```java
        notificationManager.notify(NOTIFICATION_ID, builder.build());
````