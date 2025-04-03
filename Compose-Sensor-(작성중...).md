## Sensor 의 종류

움직임 감지 센서 

- 세 축(x,y,z) 를 따라 가속력과 회전력을 측정
- 가속도계, 중력 센서, 자이로스코프, 회전 벡터

환경 센서

- 주변 기온과 같은 환경 매개변수 측정
- 압력, 조명, 습도, 기압계, 광도계

위치 센서

- 기기의 물리적 위치 측정
- 방향 센서, 자기

## Android Sensor Framework

`SensorManager`

- Sensor 서비스의 인스턴스를 생성 가능하게 해주는 클래스.

```kotlin
val sensorManager =
        getSystemService(LocalContext.current, SensorManager::class.java) as SensorManager
```

`Sensor`

- SensorManager 를 통해 만들 수 있는 특정 센서의 인스턴스.

```kotlin
val sensor : Sensor? = sensorManager.getDefaultSensor(Sensor.SOME_SENSOR)
```

`SensorEvent`

- 시스템에서는 이 클래스를 사용해서 event 인스턴스를 생성함. 시스템 내부적으로 해당 Sensor 에서의 이벤트가 감지하면 `SensorEvent` 인스턴스를 생성

`SensorEventListener`

- 센서 값이 변경되거나 센서 정확도가 변경될 때 `SensorEvent` 를 수신하는 callback 메서드를 포함하는 인터페이스

```kotlin
class SensorActivity: Activity(), SensorEventListener() {
		// ... 		
		override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) {
        // Do something here if sensor accuracy changes.
    }

    override fun onSensorChanged(event: SensorEvent) {
        // The light sensor returns a single value.
        // Many sensors return 3 values, one for each axis.
        val lux = event.values[0]
        // Do something with this sensor value.
    }
    // ...
}
```

### 센서와 센서의 기능 식별하기

기기마다, Android 버전마다 존재하는 센서의 종류가 다를 수 있습니다.

해당 기기에 어떤 Sensor 가 존재하는 지 확인하기 위해서는 시스템 서비스에 접근해서 `SensorManager` 인스턴스를 만들어야 합니다.

```kotlin
private lateinit var sensorManager: SensorManager
...
sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
```

그 다음으로 모든 센서의 종류를 가져오려면 다음과 같이 작성하면 됩니다.

```kotlin
val deviceSensors: List<Sensor> = sensorManager.getSensorList(Sensor.TYPE_ALL)
```

만약 특정 유형의 센서를 가져오려면  [[센서 개요 링크](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview?hl=ko)](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview?hl=ko) 를 참고해 어떤 Sensor Type 이 있는 지 확인하고, `getDefaultSensor(Sensor.SOME_SENSOR)` 를 호출하면 됩니다.

```kotlin
private lateinit var sensorManager: SensorManager
...
sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val sensor : Sensor? = sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD)
if (sensor != null) {
    // Success! There's a magnetometer.
} else {
    // Failure! No magnetometer.
}
```

### 센서 이벤트 모니터링

Sensor 데이터를 모니터링하려면 `SensorEventListener` 인터페이스를 통해 오버라이딩되는 두 개의 callback 메서드를 구현하면 됩니다.

- `onAccuracyChanged()`
    - `Sensor` 객체의 정확도가 변경되었을 때 호출되는 메소드.
    
    ```kotlin
    // SensorManager.class
    public static final int SENSOR_STATUS_ACCURACY_HIGH = 3;
    public static final int SENSOR_STATUS_ACCURACY_LOW = 1;
    public static final int SENSOR_STATUS_ACCURACY_MEDIUM = 2;
    public static final int SENSOR_STATUS_NO_CONTACT = -1;
    public static final int SENSOR_STATUS_UNRELIABLE = 0;
    ```
    
    ```kotlin
    override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) {
        // Do something here if sensor accuracy changes.
    }
    ```
    
- `onSensorChanged()`
    - `SensorEvent` 가 발생했을 때 호출되는 메소드.
    
    ```kotlin
    // SensorEvent.class
    public int accuracy;
    public boolean firstEventAfterDiscontinuity;
    public Sensor sensor;
    public long timestamp;
    public final float[] values = null;
    ```
    
    ```kotlin
    override fun onSensorChanged(event: SensorEvent) {
        // The light sensor returns a single value.
        // Many sensors return 3 values, one for each axis.
        val lux = event.values[0]
        // Do something with this sensor value.
    }
    ```