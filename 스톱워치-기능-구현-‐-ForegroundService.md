## Foreground Service

<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144003942-67ab6ed5-21a9-4da7-acf1-ec9488599453.png" width="800px"><p/>

> 그물잠🐟 은 어플이 종료되어도 스톱워치 실행이 유지되고, 사용자와 상호작용 할 수 있도록 Foreground Servicie를 사용하였습니다
> 

### 🤷‍♂️ Why Foreground Service?

- 낚시타임 기록(스톱워치) 기능에서 아래와 같은 요구사항(기획)이 있었습니다.
    - 실행중인 기능이 어플이 종료되어도 계속 실행되기
    - 어플이 종료되어도 Notification(알림)을 통해 계속해서 사용자에게 정보를 주기
    - Notification을 통해 어플을 다시 실행하기
    - 어플이 실행되면 Service를 종료하고, 어플에서 이어서 기능을 실행하기
- 위의 요구사항을 구현하기 위해 Foreground Service를 사용하였고, 아래와 같은 흐름으로 구현하였습니다.

<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144003898-18ff1d12-9b15-47a2-9907-064b86693638.png" width="800px"><p/>

### 🤷‍♂️ Develop detail

- 어플이 종료되어도 서비스에서 스톱워치가 이어서 실행됩니다.
    - 어플 종료시 Foreground Service를 실행시키고, 인텐트로 시간을 전달합니다.
- Notification에서 현재 스톱워치 시간을 확인할 수 있고, 터치를 통해 어플을 실행할 수 있습니다.
    - Notification을 터치하면 Pending Intent로 어플을 실행합니다.
- 어플이 다시 실행되면, 서비스가 종료되고 어플에서 스톱워치가 이어서 실행됩니다.
    - 어플 시작시 서비스를 종료하고, 서비스의 스톱워치 시간을 어플에게 브로드캐스팅 합니다.

<br/>

# 개발 과정
그물잠의 메인기능 중, 스톱워치가 포함된 기능이 있다. 스톱워치는 어플리케이션에서 실행 후, 어플리케이션이 백그라운드 상태나 종료가 되어도 계속 실행되어야 한다. 

유사한 매커니즘으로 동작하는 안드로이드 기본 내장 스톱워치 어플을 보자. 스톱워치 실행 후, 홈 키를 누르거나 스톱워치 어플을 종료하면(이하 유휴상태), 스톱워치가 알림(Notification)에서 실행되는 것을 확인할 수 있다. 이를 통해 해당 어플은 어플 실행중에는, 스톱워치 타이머가 어플에서 돌아가고, 어플이 유휴상태가 되면 ForegroundService(알림이 생성되므로)에서 스톱워치 타이머가 실행되는 것을 유추할 수 있다.

### Service?

단순히 기본 스톱워치 어플에서 ForegroundService를 써서가 아닌, 우리 어플의 스톱워치 기능이 어플 유휴상태에서 ForegroundService로 실행되어야 하는 이유를 생각해보자.

1. 어플 기획 요구사항에 따라, 어플을 사용 중일 때는 서비스가 아닌 어플에서 스톱워치 타이머가 실행되어야 한다.
2. 알림을 통해 사용자에게 현재 스톱워치 시간을 표시해야 한다.
3. 알림 터치를 통해 어플을 다시 실행 시킬 수 있어야 한다.
4. 스탑워치는 폰이 꺼지는 상황을 제외하곤 계속 실행되어야 한다. (종료되면 안된다)

위와 같은 이유로 ForegroundService를 구현하고자 한다.

### Notification? Channel?

ForegroundService의 경우 알림(Notification)을 의무적으로 표시하여야 한다. 

어플 실행시 MainActivity(onCreate)에서 (오레오 버전 이상에서만) Notification 채널을 만들어주자 

(오레오 이상의 버전에서는 Service를 백그라운드에서 실행할 수 없다.)

```kotlin
fun createChannel(context: Context) {
    if (Build.VERSION.SDK_INT>= Build.VERSION_CODES.O) {
        val serviceChannel = NotificationChannel(
            CHANNEL_ID,
            "Stopwatch Channel",
            NotificationManager.IMPORTANCE_LOW
)
        val manager = context.getSystemService(NotificationManager::class.java)
        manager?.createNotificationChannel(serviceChannel)
    }
}
```

(서비스 적인 측면을 생각해 볼때, 소리 없이 알림이 생기는 것이 자연스러우므로 IMPORTANCE_LOW로 한다. importance에 따라 소리, 진동 차이)

### 스톱워치 타이머 서비스로 전환

어플이 유휴상태(해당어플에서는 onStop에서 아래의 메소드 호출)가 되면 현재까지의 시간을 intent를 통해 전달하고 (Foreground) Service를 시작한다.

```kotlin
serviceIntent = Intent(this, StopwatchService::class.java)

private fun passStopwatchToService(time: Double) {
    if (viewModel.isStopwatchStarted.value== true) {
        serviceIntent.putExtra(StopwatchService.TIME_EXTRA, time)
        if (Build.VERSION.SDK_INT>= Build.VERSION_CODES.O) {
            startForegroundService(serviceIntent)
        } else {
            startService(serviceIntent)
        }
    }
}
```

서비스를 시작했다면 해당 서비스가 Foreground에서 실행되도록 요청한다. 이때 Notification ID와 Notification가 파라미터로 필요하다.

### Notification

먼저 알림(Notification)을 만들어보자.

알림을 터치했을 때 어플이 실행되기 위해, PendingIntent에 어플실행시 초기화면인 MainActivity를 Intent로 넣어주었다.

이때, Intent와 pending Intent는 무엇일까?

**Intent**

먼저 인텐트란 안드로이드의 4대 컴포넌트간의 통신을 맡고 있는 메시징 객체이다.

액티비티, 서비스, 브로드캐스트 리시버, 컨텐트 프로바이더 등을 실행하고 데이터를 주고 받기 위한 용도로 쓰인다.

**PendingIntent**

그렇다면 Pending Intent는 무엇인가? 말그대로 특정시점까지 기다리는 Intent이다.

Intent를 바로 수행하지 않고, 특정시점(알림 터치와 같은)에 실행이 되는데, 여기서 Intent와 차이점이 있다면 그 주체가 Intent를 발행한 어플리케이션이 아니라는 것이다. Intent 실행의 권한을 다른 어플리케이션이나 시스템에 넘겨, 특정시점에 실행할 수 있도록 하는 것이다. 

```kotlin
override fun onStartCommand(passedIntent: Intent, flags: Int, startId: Int): Int {
    saveTime = passedIntent.getDoubleExtra(TIME_EXTRA, 0.0)
		stopwatch.scheduleAtFixedRate(StopwatchTask(), 0, 1000)
		val intent = Intent(this, MainActivity::class.java)
    intent.action= STOPWATCH_ENTER
    intent.flags= Intent.FLAG_ACTIVITY_NEW_TASK or
            Intent.FLAG_ACTIVITY_CLEAR_TASK
intent.putExtra(FROM_SERVICE, true)

    val pendingIntent = PendingIntent
        .getActivity(this, 0, intent, PendingIntent.FLAG_IMMUTABLE)
...
```

intent의 플래그는 실행할려는 액티비티(태스크)를 어떻게 실행할지에 관한 내용이다.

- FLAG_ACTIVITY_NEW_TASK : 실행할려는 액티비티를 새 태스크로 생성 (이미 존재한다면 해당 태스크로 들어감)
- FLAG_ACTIVITY_CLEAR_TASK : 실행할려는 액티비티외 기존 태스크 모두 제거 (위의 플래그와 같이 써야만 함)

Pending Intent의 플래그는 Pending Intent 생성 및 이미 존재하는 경우에 대한 처리이다. (version 31이상에서는 대부분의 상황에서 FLAG_IMMUTABLE를 사용하라고 명시되어 있다. Pending Intent에서 변화가 생기는 경우에만 MUTABLE 사용(ex. inline replies))

위에서 만든 PendingIntent를 가진 알림을 생성한다.

```kotlin
notification = NotificationCompat.Builder(this, StopwatchNotification.CHANNEL_ID)
    .setContentTitle("그물잠")
    .setSmallIcon(R.drawable.ic_fish_type)
    .setOngoing(true)
    .setAutoCancel(true)
    .setPriority(NotificationCompat.PRIORITY_HIGH)
    .setContentIntent(pendingIntent)
...
```

### startForeground

실행된 서비스를 Foreground에서 실행할려면 서비스가 실행되고 나서 5초이내에 starForeground를 호출하여야 한다(강제종료됨). 파라미터로 Notification ID와 위에서 만든 Notification을 넣어준다.

`startForeground(NOTIFICATION_ID, createNotification())`

### 서비스 시작

위의 내용은 모두 Service의 onStartCommand에서 실행된다.

onStartCommand의 return 플래그 값에 따라 메모리 부족으로 서비스가 종료되고 이후 다시 시스템에의해 실행될 것인지에 대한 처리를 할 수 있다.

- START_STICKY : 서비스가 재시작되고 null Intent가 전달된다.
- START_NOT_STICKY : 서비스가 재시작되지 않는다.
- START_REDELIVER_INTENT : 서비스가 재시작되고 처음 전달 받았던 Intent가 다시 전달된다.

이 리턴값이 효과 없는 줄 알았는데 효과가 있었다.

- **문제**
    
    **상황** : 시스템에 의해 서비스가 종료되어도 재실행 되지 않는다.
        
    **해결방안** : 서비스의 onDestroy에서 alarmManager를 등록하여 새로운 서비스(이하 NewService)를 실행하도록 한다. NewService가 실행되면 서비스의 onDestroy에서 alarmManager를 등록하여 새로운 서비스(이하 NewService)를 실행하도록 한다. NewService가 실행되면 다시 되살리고자 하는 서비스를 포그라운드 서비스로 실행해준다.
    

이제, 어플이 유휴상태에 들어가면 서비스가 호출되고 서비스에서 스톱워치 타이머가 이어서 실행된다. 다음으로 어플이 어떤경로로든 다시 실행되면 실행중인 서비스를 종료하고 타이머를 어플에서 이어서 실행되도록 해보자

### 서비스가 실행중인지 확인 및 종료

서비스 실행 후, 어플리케이션이 실행되는 두가지 경우가 있다. 각 경우에 대해 서비스 실행여부를 판단하는 방법은 아래와 같다.

1. 알림 터치를 통한 어플리케이션 실행
    
    알림의 Intent를 통해 어플리케이션이 실행되고, 이때 intent안에 값(flag)를 확인하면 된다.)
    
    ```kotlin
    private fun checkFromService() {
        val flag =intent.getBooleanExtra(StopwatchService.FROM_SERVICE, false)
        MainViewModel.isFromService = flag
        if (flag) viewModel.stopwatchOnFlag.value= true
    }
    ```
    
2. 어플 클릭을 통한 어플리케이션 실행
    
    해당 경우는 어플리케이션(onResume)에서 현재 서비스가 실행중인지 확인해주어야 한다. 
    
    ActivityManager에 있는 `getRunningService`를 사용할려고 했지만, Deprecate 되었고 별다른 대안책이 없다.
    
    companion object로 플래그를 만들어두고 체크하도록 하였다.
    
    어플리케이션 유휴상태가 되어도, Foreground에서 계속 Service가 실행됨으로 companion object의 플래그가 초기화 되지 않는 것 같았다.
    
    ```kotlin
    override fun onResume() {
        super.onResume()
        viewModel.isServiceRequestWithOutCamera = true
        if (isStopwatchServiceRunning) {
            stopService(serviceIntent)
            isStopwatchServiceRunning = false
        }
    }
    ```
    

어플리케이션이 다시 실행되고 플래그를 통해 현재 서비스가 실행중인 것을 확인하게 되면, 서비스를 종료한다.

### Broadcast

`stopService()` 를 통해 서비스가 종료되면 서비스의 onDestroy가 호출된다.

이때, 지금의 시간을 어플리케이션에게 다시 넘겨주어야 한다. 서비스와 액티비티사이의 통신을 생각하다 BroadCast로 구현하였다.

```kotlin
override fun onDestroy() {
    super.onDestroy()
    stopwatch.cancel()
    val intent = Intent(SERVICE_DESTROYED)
    intent.putExtra(SERVICE_DESTROYED, saveTime)
    sendBroadcast(intent)
    NotificationManagerCompat.from(this).cancel(NOTIFICATION_ID)
}
```

BroadCast의 intent에 현재 시간을 넣어 전달하도록 하였다.

- **문제**
    
    **상황** : 스톱워치의 시간에 오차가 생긴다.
    
    **원인** : 현재 스톱워치 타이머는 0부터 시간을 더해주는 식으로 시간을 나타낸다.
    
    하지만, 이 방식은 어플리케이션 ↔ 서비스 사이에서 시간을 주고 받을 때, 통신 지연시간만큼 오차가 생기게 된다. 
    
    **해결방안** : 시작시각을 전달하도록 하고, 현재시각과 시작시각 사이의 차이를 통해 시간을 나타내도록 해야한다.
    

### Broadcast Receiver

어플리케이션에서 BroadCast를 수신할 수 있도록 MainActivity(onCreate)에서 Receiver를 등록해주었다.

```kotlin
private val receiveTime: BroadcastReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, receiveIntent: Intent) {
            val receivedTime = receiveIntent.getDoubleExtra(StopwatchService.SERVICE_DESTROYED, 0.0)
            viewModel.passedTimeFromService(receivedTime)
        }
    }
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
		...
    registerReceiver(receiveTime, IntentFilter(StopwatchService.SERVICE_DESTROYED))

    checkFromService()
    ...
}
```

등록된 Receiver에 해당 IntentFilter의 Intent가 BroadCasting 되면 BroadcastReceiver의 onReceive가 실행되고 Intent로 넘겨받은 시간을 스톱워치 타이머에게 전달해준다.
