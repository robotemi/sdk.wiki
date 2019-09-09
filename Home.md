Temi SDK is your way to develop skills for temi that take advantage of your robot's unique abilities! All development for temi is done on Android by creating an android application and importing Temi's SDK. Temi's tablet runs on Android 6.0.1 (SDK level 23). Always use the Sample app as a reference.

### Temi-Android Application Requirements:
***
1. AndroidManifest.xml -
   * Include the following within the **Application** section: `android:theme="@style/SkillTheme"`. This will remove the action bar included at the top of any standard application in order to make room for temi's navigational top bar.
   * All communication betweeen temi OS and your application is linked through the meta-datas included in the AndroidManifest.xml. Below you will see two meta-datas that (1) displays your app in temi OS's application selection and (2) specifies which NLP intents to listen for:

>         <meta-data
>               android:name="com.robotemi.sdk.metadata.SKILL"
>               android:value="@string/app_name" />

>         <meta-data
>               android:name="com.robotemi.sdk.metadata.ACTIONS"
>               android:value=
>                     "home.welcome,
>                      home.dance,
>                      home.sleep" />

2. MainActivity.java