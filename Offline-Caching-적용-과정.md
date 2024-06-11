## Offline Caching

<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144005452-4464446d-2323-45f3-9315-0edbbe2a91db.png" width="600px"></p>

> 그물잠🐟 은 네트워크 연결이 끊긴 상황에서도 마지막으로 로드한 데이터를 표시하도록 Offline Caching 전략을 수립하였습니다!
> 

### 🤷‍♂️ Why Offline Caching?

- 현재 그물잠 서비스는 서버에서 대부분의 값을 요청하고 화면에 표시합니다. 따라서, 인터넷에 연결되지 않은 상태라면 화면은 대부분 비어있는 상태일  것입니다.
- 이와 같은 상태는 네트워크가 없는(혹은 끊어진) 사용자에게 좋지 않은 경험(UX)을 줍니다.
- 저희 팀에서는 Offline Caching 전략을 통해 사용자에게 보다나은 UX를 제공하고자 하였습니다!

### 🤷‍♂️ Develop detail?

네트워크의 상태에 따라, 다음과 같이 처리하였습니다.

- 네트워크에 연결되어 있는 경우
    - 서버(Firebase)에 데이터를 요청합니다.
    - 받은 데이터를 Room에 저장합니다.
    - 받은 데이터를 화면에 표시합니다.
- 네트워크에 연결되어 있지 않은 경우
    - Room에서 저장된 데이터를 불러옵니다.
    - 불러온 데이터를 화면에 표시합니다.
    - 사용자에게 현재 네트워크가 없는 상태이고, 몇시간 전 데이터인지 표시합니다.

이미지의 경우 URL만 저장하였고, 네트워가 연결안된 상태에서의 이미지 요청은 Glide에 위임하였습니다. (해당 동작을 위해 Glide의 캐싱메모리를 2GB로 설정하였습니다.)

<br/>

# 개발 과정
## Room을 쓴 이유

> Apps that handle non-trivial amounts of structured data can benefit greatly from persisting that data locally.
The most common use case is **to cache relevant pieces of data so that when the device cannot access the network**, the user can still browse that content while they are offline.
> 

(안드로이드 공식 문서 - [https://developer.android.com/training/data-storage/room](https://developer.android.com/training/data-storage/room))

> **어떤 종류의 데이터를 저장해야 하나요?**
앱에만 의미 있는 데이터가 있다면 앱별 저장소를 사용합니다. 공유 가능한 미디어 콘텐츠의 경우 다른 앱이 콘텐츠에 액세스할 수 있도록 공유 저장소를 사용합니다. 구조화된 데이터의 경우 환경설정(키-값 데이터일 때) 또는 데이터베이스(3개 이상의 열이 포함된 데이터일 때)를 사용합니다.
> 

[https://developer.android.com/training/data-storage](https://developer.android.com/training/data-storage)

- Room 라이브러리는 SQLite에 대한 추상화 계층을 제공하여 SQLite의 모든 기능을 활용할 수 있음
- 컴파일타임에 SQL 쿼리에 대한 검증 가능
- 반복되고 에러를 발생시키기 쉬운 보일러플레이트 코드를 최소화할 수 있도록 편리한 어노테이션 기능 제공
- 마이그레이션 경로가 간소화됨

<br/>

## Data Switching

피드 데이터 캐싱 방식
<p align="center"><img src="https://github.com/boostcampwm-2021/android04-God-Fisherman/assets/67893559/8f1ee108-2545-48d3-8b2d-39e90d262371" width="600px"></p>


1. 뷰모델이 데이터 요청
2. `Repository` 에서 네트워크 연결 여부 체크
3. **Online**시 Remote(Firestore)에서 데이터를 가져온 후 로컬 DB에 캐시로 저장
    1. 기존에 저장된 캐시는 삭제
4. **Offline**시 로컬 DB에 캐싱된 데이터를 가져와서 표시

<br/>

## Glide

### Cache Keys

> In Glide 4, all cache keys contain at least two elements:
> 
> - The model the load is requested for (File, Uri, Url). If you are using a custom model, it needs to correctly implements `hashCode()` and `equals()`
> - An optional `Signature`
- **Url, Uri, File**에 대해 로드가 요청된 모델
- 선택 사항 : Signature
- [https://bumptech.github.io/glide/doc/caching.html#cache-keys](https://bumptech.github.io/glide/doc/caching.html#cache-keys)

In fact, the cache keys for steps 1-3 (Active resources, memory cache, resource disk cache) also include a number of other pieces of data including:

1. The width and height
2. The optional `Transformation`
3. Any added `[Options](https://bumptech.github.io/glide/javadocs/400/com/bumptech/glide/load/Option.html)`
4. The requested data type (Bitmap, GIF, etc)

The keys used for active resources and the memory cache also differ slightly from those used from the resource disk cache to accomodate in memory `[Options](https://bumptech.github.io/glide/javadocs/400/com/bumptech/glide/load/Option.html)` like those thataffect the configuration of the Bitmap or other decode time only parameters.

To generate the name of disk cache keys on disk, the individual elements of the keys are hashed to create a single String key, which is then used as the file name in the disk cache.

<br/>

### 자원 관리

> Glide’s disk and memory caches are LRU which means that they take increasingly more memory and/or disk space until they reach their limit at which point they will use at or near the limit continuously.
> 
- 디스크와 메모리 캐시는 LRU 방식이므로 한계에 도달할 때까지 지속적으로 메모리or디스크 공간을 차지

<br/>

### 디스크 캐시

> Glide provides only limited controls for the disk cache size at run time, but the size and configuration can be changed in an `AppGlideModule`.
> 
- 런타임에 디스크 캐시 사이즈에 대한 제한된 제어를 제공
- 기본 디스크 캐시 사이즈 :  `250MB`
- 어플리케이션 캐시 폴더의 특정 디렉토리에 위치
- `AppGlideModule`을 변경해서 디스크 크기와 구성을 변경할 수 있음

- 실제 작성한 GlideModule

```kotlin
@GlideModule
class GlideModule : AppGlideModule() {

    override fun applyOptions(context: Context, builder: GlideBuilder) {
        val diskCacheSizeBytes: Long = 1024 * 1024 * 1024 //1GB

        builder.setDiskCache(
            InternalCacheDiskCacheFactory(
                context,
                diskCacheSizeBytes
            )
        )
    }
}
```

<br/>

## ExternalScope

> 뷰모델 스코프가 아니라 Application 스코프 내에서 캐시 저장/삭제가 이루어지도록 함
> 

🔊 **참고자료**
[https://medium.com/androiddevelopers/create-an-application-coroutinescope-using-hilt-dd444e721528](https://medium.com/androiddevelopers/create-an-application-coroutinescope-using-hilt-dd444e721528)

- remote에서 받아온 데이터를 비동기로 Room에 저장하도록 함

```kotlin
private fun fetchFeedDataList(feedList: List<FeedDTO>?): List<FeedData> {
        val list = mutableListOf<FeedData>()
        if (feedList != null) {
            feedList.forEach { feed ->
                when (feed.typeInfo.isTimeline) {
                    true -> list.add(feed.toFeedTimeLineData())
                    false -> list.add(feed.toFeedPhotoData())
                }
            }
            externalScope.launch {
                saveFeedListInCache(feedList)
            }
        }
        return list
    }
```

- `AppDiModule` 에서 `ExternalScope` 제공

```kotlin
@Singleton
@ApplicationScope
@Provides
fun providesCoroutineScope(
    @IoDispatcher ioDispatcher:CoroutineDispatcher
): CoroutineScope {
    return CoroutineScope(SupervisorJob() + ioDispatcher)
}
```

