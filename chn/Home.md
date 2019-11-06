Temi SDK是你通过机器人独特能力开发temi技能的途径！通过创建Android应用并接入temi的SDK，你可以在Android上为temi完成所有的开发工作。Temi平板的操作系统版本为Android 6.0.1（Android SDK级别为23）。请始终将我们提供的示例应用作为开发过程中的参考。

### Temi-Android应用接入要求:
***
1. AndroidManifest.xml -
   * 在 **Application** 部分包含以下内容： `android:theme="@style/SkillTheme"` ， 这样就会移除掉标准应用程序中的 **Action Bar** ，以便为temi的顶部导航栏 **Top Bar** 腾出空间。
   * temi OS与你的应用程序之间的所有通信都是通过 **AndroidManifest.xml** 中的 `meta-data` 进行链接的。下面你将看到两个 `meta-data` ，第一个是在temi OS的应用程序列表中显示你的应用程序，第二个是注册要监听的NLP意图（`debug.test` 这个意图可以用语料“开始调试机器人”、“开始测试机器人”进行测试）：

     ``` xml
       <meta-data
             android:name="com.robotemi.sdk.metadata.SKILL"
             android:value="@string/app_name" />

       <meta-data
             android:name="com.robotemi.sdk.metadata.ACTIONS"
             android:value=
                   "debug.test,
                    xxx.xxx" />
     ```

2. MainActivity.java -

    在MainActivity中你可以根据你感兴趣的状态事件回调去实现特定的接口。例如：

    ``` java
      public class MainActivity extends AppCompatActivity implements
          Robot.NlpListener,
          OnRobotReadyListener,
          Robot.ConversationViewAttachesListener,
          Robot.WakeupWordListener,
          Robot.ActivityStreamPublishListener,
          Robot.TtsListener,
          OnBeWithMeStatusChangedListener,
          OnGoToLocationStatusChangedListener,
          OnLocationsUpdatedListener
    ```

    实现这些接口之后，Android Studio会提示你要重写这些接口的方法。

    当然你还需要在Activity的生命周期中添加或移除这些监听接口：

    ``` java
      protected void onStart() {
          super.onStart();
          Robot.getInstance().addOnRobotReadyListener(this);
          Robot.getInstance().addNlpListener(this);
          Robot.getInstance().addOnBeWithMeStatusChangedListener(this);
          Robot.getInstance().addOnGoToLocationStatusChangedListener(this);
          Robot.getInstance().addConversationViewAttachesListenerListener(this);
          Robot.getInstance().addWakeupWordListener(this);
          Robot.getInstance().addTtsListener(this);
          Robot.getInstance().addOnLocationsUpdatedListener(this);
      }

      protected void onStop() {
          super.onStart();
          Robot.getInstance().removeOnRobotReadyListener(this);
          Robot.getInstance().removeNlpListener(this);
          Robot.getInstance().removeOnBeWithMeStatusChangedListener(this);
          Robot.getInstance().removeOnGoToLocationStatusChangedListener(this);
          Robot.getInstance().removeConversationViewAttachesListenerListener(this);
          Robot.getInstance().removeWakeupWordListener(this);
          Robot.getInstance().removeTtsListener(this);
          Robot.getInstance().removeOnLocationsUpdateListener(this);
      }
    ```

    实现 `OnRobotReadyListener` 接口并重写 `onRobotReady(boolean isReady)` 方法并再方法中添加如下代码以确保你的应用图标在temi的顶部导航栏 **Top Bar** 上展示，并且可以作为一个快捷方式进入你的应用。例如：

    ``` java
      @Override
      public void onRobotReady(boolean isReady) {
          if (isReady) {
              try {
                  final ActivityInfo activityInfo = getPackageManager().getActivityInfo(getComponentName(), PackageManager.GET_META_DATA);
                  robot.onStart(activityInfo);
              } catch (PackageManager.NameNotFoundException e) {
                  throw new RuntimeException(e);
              }
          }
      }
    ```
