package solid.ren.accessibilityservicedemo.service;
import android.accessibilityservice.AccessibilityService;
import android.annotation.TargetApi;
import android.app.KeyguardManager;
import android.app.KeyguardManager.KeyguardLock;
import android.app.Notification;
import android.app.PendingIntent;
import android.content.Context;
import android.os.Build;
import android.os.Bundle;
import android.os.PowerManager;
import android.util.Log;
import android.view.KeyEvent;
import android.view.accessibility.AccessibilityEvent;
import android.view.accessibility.AccessibilityManager;
import android.view.accessibility.AccessibilityNodeInfo;

import java.util.List;


public class MyAccessibilityService extends AccessibilityService {

    private AccessibilityManager mAccessibilityManager;
    private Context mContext;
    private static MyAccessibilityService mInstance;
    //锁屏、解锁相关
    private KeyguardManager km;
    private KeyguardLock kl;
    //唤醒屏幕相关
    private PowerManager pm;
    private PowerManager.WakeLock wl = null;
    private static final String TAG = "MyAccessibilityService:";

    private static boolean flag = false;
    @Override
    public void onAccessibilityEvent(AccessibilityEvent event) {
        Log.i(TAG, ":onAccessibilityEvent");

        int eventType = event.getEventType();

        switch (eventType) {
            case AccessibilityEvent.TYPE_NOTIFICATION_STATE_CHANGED:
                wakeAndUnlock(false);
                handleNotification(event);
                flag=true;
                break;
            case AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED:
            case AccessibilityEvent.TYPE_WINDOW_CONTENT_CHANGED:
                String className = event.getClassName().toString();
                if (className.equals("com.tencent.mm.ui.LauncherUI")) {
                    Log.i(TAG, ":className.equals(\"com.tencent.mm.ui.LauncherUI\")");
                    if(flag) {
                        getperson();
                        flag=false;
                    }
                }
                break;
        }
    }


        private void handleNotification(AccessibilityEvent event) {
            List<CharSequence> texts = event.getText();
            if (!texts.isEmpty()) {
                for (CharSequence text : texts) {
                    String content = text.toString();
                    //如果微信红包的提示信息,则模拟点击进入相应的聊天窗口

                        if (event.getParcelableData() != null && event.getParcelableData() instanceof Notification) {
                            Notification notification = (Notification) event.getParcelableData();
                            PendingIntent pendingIntent = notification.contentIntent;
                            try {
                                pendingIntent.send();
                            } catch (PendingIntent.CanceledException e) {
                                e.printStackTrace();
                            }
                        }

                }
            }
        }



    @Override
    protected boolean onKeyEvent(KeyEvent event) {
        Log.i(TAG, "onKeyEvent(int)");

        return super.onKeyEvent(event);
    }

    @Override
    public void onInterrupt() {

    }


    @Override
    protected void onServiceConnected() {
        super.onServiceConnected();
        Log.i("demo", "开启");
//获取电源管理器对象
        pm=(PowerManager)getSystemService(Context.POWER_SERVICE);
//得到键盘锁管理器对象
        km= (KeyguardManager)getSystemService(Context.KEYGUARD_SERVICE);
//初始化一个键盘锁管理器对象
        kl = km.newKeyguardLock("unLock");
//初始化音频

    }

    /**
     * 模拟点击,打开抢红包界面
     */
    @TargetApi(Build.VERSION_CODES.JELLY_BEAN)
    private void getperson() {
        String nc = "你好";
        AccessibilityNodeInfo rootNode = getRootInActiveWindow();
        List<AccessibilityNodeInfo> nichenginfos = rootNode.findAccessibilityNodeInfosByViewId("com.tencent.mm:id/hj");
        for (AccessibilityNodeInfo item : nichenginfos) {
            nc=item.getText().toString();
            nc = nc.substring(0, (nc.length() < 4 ? nc.length() : 4));

        }


        Bundle arguments = new Bundle();
        arguments.putCharSequence(AccessibilityNodeInfo.ACTION_ARGUMENT_SET_TEXT_CHARSEQUENCE,
                nc+"你好，我是贾鑫开发的小秘书，现在他已经休息了，你可以留言，明天早上他看到会回复的");
        List<AccessibilityNodeInfo> editinfos = rootNode.findAccessibilityNodeInfosByViewId("com.tencent.mm:id/aab");
        for (AccessibilityNodeInfo item : editinfos) {

            item.performAction(AccessibilityNodeInfo.ACTION_SET_TEXT, arguments);
        }

        List<AccessibilityNodeInfo> sendinfos = rootNode.findAccessibilityNodeInfosByText("发送");
        for (AccessibilityNodeInfo item : sendinfos) {

            item.performAction(AccessibilityNodeInfo.ACTION_CLICK);
        }

    }



    public void wakeAndUnlock(boolean unLock) {

        if (unLock) {
//若为黑屏状态则唤醒屏幕
            if (!pm.isScreenOn()) {
//获取电源管理器对象，ACQUIRE_CAUSES_WAKEUP这个参数能从黑屏唤醒屏幕
                wl = pm.newWakeLock(PowerManager.SCREEN_BRIGHT_WAKE_LOCK | PowerManager.ACQUIRE_CAUSES_WAKEUP, "bright");
//点亮屏幕
                wl.acquire();
            }
            if (km.inKeyguardRestrictedInputMode()) {
//设置解锁标志，以判断抢完红包能否锁屏

//解锁
                kl.disableKeyguard();
                Log.i("demo", "解锁");
            }
        }
    }






}
