# Compose-Navigation

## 주요 개념
- NavHost
- NavGraph
- NavController
- NavDestination
- Route

### NavHost

Destination 들이 포함된 UI 컴포넌트. 사용자가 앱 내부에서 Navigating을 할 때 앱은 기본적으로 **`NavHost`** 를 통해서 화면 간 전환을 구현합니다. **`NavHost`** 의 `builder` 람다블록 파라미터를 통해 **`destination`** 들을 추가할 수 있고, **`navController`** 를 통해 화면 전환 기능을 할 수 있습니다.

```kotlin
public fun NavHost(
		navController: NavHostController,
    startDestination: Any,
    ...
    enterTransition: ...,
    exitTransition: ...,
    popEnterTransition: ... = enterTransition,
    popExitTransition: ... = exitTransition,
    sizeTransform: ... = null,
    builder: NavGraphBuilder.() -> Unit
) {
		NavHost(
				navController,
				remember(route, startDestination, builder) {
				    navController.createGraph(startDestination, route, typeMap, builder)
				},
				...
    )
}
```

여러 **Transition** 을 적용해서 화면 이동 애니메이션을 구현하고, 커스텀 가능합니다.

`navController.createGraph()` 함수를 사용해서 `remember` 되는 **`NavGraph`** 데이터를 생성하고, `navController.graph` 에 할당합니다.

```kotlin
public fun NavHost(
		...
		graph: NavGraph, // remember(...) { navController.createGraph(...) }
		...
) {
		...
    // Then set the graph
    navController.graph = graph
```

### NavGraph

앱 내의 모든 **`NavDestination`** 과 연결 방법들이 정의된 데이터 구조 입니다. 아래 사진과 같이 트리 구조로 되어 있고, 탐색 시엔 DFS(Depth-First-Search) 방식으로 트리를 순회합니다. **`NavGrpah`** 안에 **`NavGrpah`** 가 존재할 수 있으며, 이를 **`Nested NavGraph`** 라고 합니다.

![](https://velog.velcdn.com/images/ikseong00/post/506bd8be-e51b-40a9-ac44-3a20049911f9/image.png)


**`NavHost`** 에 있는  `navController.createGraph()` 함수에서 `NavGraphBuilder(…).apply(builder).build()` 함수를 리턴하는데, 이때 마지막 `build()` 함수에서 그래프에 destination 들이 추가됩니다.

```kotlin
// NavGraphBuilderkt

override fun build(): NavGraph = 
		super.build().also { navGraph ->
				navGraph.addDestinations(destinations)
				...
    }
}
```

### NavController

**`NavDestination`** 들을 관리하고 네비게이팅하는 중앙 코디네이터입니다. **`NavDestination`** 간 탐색, Deep Link 처리, BackStack 관리 등의 작업을 위한 여러가지 메소드를 제공합니다. **`NavHost`** 에서 생성한 **`NavGraph`** 를 컨트롤러의 graph 에 할당합니다.

```kotlin
navController.graph = graph
```

### NavDestination

**`NavGraph`** 의 하나의 노드에 해당합니다. `Navigator.createDestination` 함수를 통해 생성됩니다.

앱이 이 노드로 이동하면 **`NavHost`** 가 현재 **`NavDestination`** 에 해당하는 콘텐츠(화면)을 표시합니다. 각 목적지는 **`arguments`** set 을 가질 수 있고, 네비게이팅을 하면서 default value 를 오버라이드해서 할당할 수 있습니다.

### Route

**`NavDestination`** 이 고유하게 가지는 식별값입니다. 이 Route 를 통해서 Navigator 가 특정 **`NavDestination`** 으로 네비게이팅이 가능합니다.

직렬화 가능한 모든 데이터 유형이 대상이 될 수 있으며, `String` 뿐만 아니라 `@Serializable` 한 모든 객체를 사용할 수 있습니다.

## 장점 및 기능

애니메이션

- 화면 간 이동을 할 시에 애니메이션 효과를 제공합니다. `fadeIn` , `fadeOut` 을 기본적으로 제공하고, 필요에 따라 파라미터를 넘겨주는 방식으로 간단하게 커스텀할 수 있습니다.

Deep Link

- 내부적으로 deep link 를 다루고 구현하고 있기 때문에 간편하게 사용자를 startDestination 이 아닌 **`NavDestination`** 으로 이동시킬 수 있습니다.

여러 UI 에 적용 가능

- 화면 전환을 사용하는 여러 UI 패턴(Drawer, Bottom Nav 등) 에 최소한에 작업으로 네비게이팅 기능을 삽입할 수 있습니다.

Type Safety

- **Kotlin Serialization** 을 통한 Route 를 지원합니다. `@Serializable` 한 객체를 경로로 설정할 수 있어 컴파일 단계에서 경로 설정 오류를 잡을 수 있으며, 객체의 생성자 파라미터를 통해서 데이터를 안전하게 주고받을 수 있습니다. (이 또한 컴파일 단계에서 오류를 잡을 수 있습니다.)

ViewModel

- ViewModel 의 스코프를 Navigation Graph 로 지정해서 NavDestination 간에 데이터를 공유할 수 있습니다.
- 그 외 Jetpack 라이브러리들과도 상호작용을 할 수 있습니다.

Back Handler

- 핸드폰의 기본 뒤로가기 버튼을 내부적으로 처리해 일반적인 사용자 경험(UX) 를 유지할 수 있습니다.

## 사용법

### build.gradle.kts

```kotlin
plugins {
		kotlin("plugin.serialization") version "2.0.21" // Serialization
}

dependencies {
  val nav_version = "2.8.9"

  // Jetpack Compose integration
  implementation("androidx.navigation:navigation-compose:$nav_version")

  // Testing Navigation
  androidTestImplementation("androidx.navigation:navigation-testing:$nav_version")

  // JSON serialization library, works with the Kotlin serialization plugin
  implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
}
```

### NavController

```kotlin
val navController: NavHostController = rememberNavController()
```

이 `navController` 인스턴스는 `NavHost(navController = navController, …)` 에 넘겨줄 것이기 때문에 **`NavHost`** 보다 높은 위치에서 만들어야 합니다.

### NavHost

1. Route 설정

Route 는 직렬화 가능한 데이터 형식을 사용할 수 있습니다. 간단하게 String 으로 (`route = "home"`) 넣어줄 수 있지만, Type Safety 를 위해 `object` 나 `class` 에 `@Serializable` 어노테이션을 붙여서 직렬화 하는 것을 추천합니다.

```kotlin
@Serializable
object Profile
@Serializable
object FriendsLists
```

1. NavHost 선언

인자에 `navController` 와 `startDestination` 을 넘겨줍니다.

```kotlin
NavHost(navController = navController, startDestination = Profile) {
    composable<Profile> { ProfileScreen( /* ... */ ) }
    composable<FriendsList> { FriendsListScreen( /* ... */ ) }
}
```

잘 쓰이진 않지만 내부 개념을 이해하면 다음과 같이도 만들 수 있습니다. (밑에서 기술)

```kotlin
val navGraph by remember(navController) {
  navController.createGraph(startDestination = Profile)) {
    composable<Profile> { ProfileScreen( /* ... */ ) }
    composable<FriendsList> { FriendsListScreen( /* ... */ ) }
  }
}
NavHost(navController, navGraph)
```

### 화면 이동 구현

**기본 화면 이동 방법**

```kotlin
val navController = rememberNavController()

navController.navigate(route = Home)
```

**NavHost 와 같이 쓰기**

화면 ↔ 화면 간 네비게이팅은, 시작화면과 도착화면이 존재합니다.

시작화면에 `navController.navigate(route = {도착화면경로})` 를 인자로 넘겨줍니다.

```kotlin
SimpleHomeRoute(
		navigateToProfile = { navController.navigate(route = Profile) }
		...
)
```

navController 를 넘겨서 화면 안에서 네비게이팅 기능을 정의해도 되지만, 이는 권장되지 않습니다. UDF(단방향 데이터 흐름) 에 어긋나기 때문입니다. 그래서 State 인 `navController` 를 상위로 올려 State Hoisting 을 구현합니다.

> 참고 : UDF(Unidirectional Data Flow) 
`https://developer.android.com/topic/architecture/ui-layer?hl=ko#udf`
> 

**전체 코드**

```kotlin
NavHost(navController = navController, startDestination = Simple.Home) {
        composable<Simple.Home> {
            SimpleHomeRoute(
                padding = padding,
                navigateToProfile = {
                    navController.navigate(route = Simple.Profile(it)) {
                        popUpTo(route = Simple.Home) { inclusive = true }
                    }
                })
        }
        composable<Simple.Profile> { backStackEntry ->
            val profile = backStackEntry.toRoute<Simple.Profile>()
            SimpleProfileRoute(
                padding = padding,
                name = profile.name,
                navigateToHome = { navController.navigate(Simple.Home) }
            )
        }
    }
```

**딥 링크**

```kotlin
@Serializable data class Profile(val id: String)
val uri = "https://www.example.com"

composable<Profile>(
  deepLinks = listOf(
    navDeepLink<Profile>(basePath = "$uri/profile")
  )
) { backStackEntry ->
  ProfileScreen(id = backStackEntry.toRoute<Profile>().id)
}
```

> 딥 링크(Deep Link) 란, 앱에서 특정한 콘텐츠나 화면으로 직접 연결해주는 기술입니다.
사용자를 특정 앱으로 이동시켜서 원하는 화면을 보여줍니다.
참고 : https://brunch.co.kr/@144ce42dff304dd/14
> 

**Nested NavGraph**

NavHost 는 `builder` 람다 블록에 있는 NavGraphBuilder 의 확장함수들을 **`NavGraph`** 로 만듭니다. **`NavGraph`** 의 하위에 **`NavGraph`** 가 존재할 수 있고 이를 Nested NavGraph(중첩 그래프) 라고 합니다.

> composable() , navigation() , dialog() 모두 NavGraphBuilder 의 확장함수 입니다.
> 

```kotlin
NavHost(navController, startDestination = Title) {
   composable<Title> {
       TitleScreen(...)
   }
   navigation<Game>(startDestination = Match) {
       composable<Match> {
           MatchScreen(..)
       }
       composable<InGame> {
           InGameScreen(...)
       }
   }
}
```

**Navigation Code 캡슐화**

중첩된 그래프가 많아거나, 네비게이팅할 화면이 많아진다면, `NavHost` 의 `builder` 람다 블록의 코드들이 매우 길어지고 유지보수하기 어려워질 수 있습니다.

이 때 Nested NavGraph 부분들 따로 커스텀해서 캡슐화해 코드의 간결성과 유지보수성을 챙길 수 있습니다.

- 일반적인 코드

```kotlin
NavHost(navController, startDestination = Title) {
   ...
   navigation<Game>(startDestination = Contact) {
		  composable<ContactDetails> { 
  		    ContactDetailsScreen(
				    navigateToContact = navigateToContact
		    )
		  }
		  composable<Contact> { 
				  ContactScreen(
						  navigateToContactDetail = navigateToContactDetail(it)
				  )
		  }
  }
   ...
}
```

- 캡슐화된 파일 생성하기

```kotlin
// ContactNavGraph.kt
fun NavGraphBuilder.contactNavGraph(
		navigateToContact : () -> Unit,
		navigateToContactDetails : () -> Unit
) {
  composable<ContactDetails> { navBackStackEntry ->
    ContactDetailsScreen(
		    contact = navBackStackEntry.toRoute(),
		    navigateToContact = navigateToContact
    )
  }
  composable<Contact> { 
		  ContactScreen(
				  navigateToContactDetail = navigateToContactDetail(it)
		  )
  }
}
```

- 캡슐화된 코드 사용하기

```kotlin
NavHost(navController, startDestination = Title) {
   ...
//   navigation<Game>(startDestination = Contact) {
//		  composable<ContactDetails> { 
//		    ContactDetailsScreen(
//				    navigateToContact = navigateToContact
//		    )
//		  }
//		  composable<Contact> { 
//				  ContactScreen(
//						  navigateToContactDetail = navigateToContactDetail
//				  )
//		  }
// }
			contactNavGraph(
					navigateToContact : { navController.navigate(route = Contact) },
					navigateToContactDetails : { navController.navigate(route = ContactDetail) }
   ...
}
```

### NavOptions

네비게이팅을 할 때 추가적으로 설정할 수 있는 옵션들입니다.

> 참고 :  https://developer.android.com/reference/androidx/navigation/NavOptions
> 
- popUpTo(route) : route 까지 백스택을 모두 제거함
- inclusive : popUpTo 와 같이 쓰이며, true 일 경우 popUpTo(route) 의 route 도 같이 백스택에서 제거함
- launchSingleTop : 동일한 destination 이 중복되게 스택에 쌓이는 것을 방지함
    - 만약 같은 destination 이 backStack 에 있다면 그 destination 을 지움.
    - 기본적으로 최상단에 쌓이기 때문에 singleTop 이 됨.
- restoreState : 다른 화면에 갔다가 다시 돌아왔을 때 이전 상태를 유지함.
    - 보통 BottomNavigation 에서 쓰임

## Bottom Navigation 구현
바텀 네비게이션을 구현하려면 아래와 같은 작업을 하면 된다.

- Route , Enum Class 구현
- BottomNavController 클래스
- Bottom NavHost 생성
- 바텀 네비게이션 컴포넌트 구현

### 바텀 탭 Route, 바텀 탭 Enum Class 구현

**바텀 탭 Route 클래스 구현**

```kotlin
@Serializable
sealed class BottomNavRoute {
    @Serializable
    data object BottomHome : BottomNavRoute()

    @Serializable
    data object BottomAssets : BottomNavRoute()

    @Serializable
    data object BottomRecords : BottomNavRoute()

    @Serializable
    data object BottomHealth : BottomNavRoute()

    @Serializable
    data object BottomShopping : BottomNavRoute()
}
```

**바텀 탭 Enum Class 구현**

바텀 탭이 가져야 할 정보들을 Enum Class 로 선언합니다.

UI 에 표시될 텍스트, 선택, 비선택 아이콘, description 파라미터가 존재하고,  route 정보도 포함하고 있습니다.

```kotlin
@Serializable
enum class BottomTab(
    val label: String,
    val route: BottomNavRoute,
    val selectedIcon: Int,
    val unselectedIcon: Int,
    val description : String = ""
) {
    HOME("홈", BottomNavRoute.BottomHome, R.drawable.ic_home, R.drawable.ic_home, "홈 화면"),
    ASSETS("자산", BottomNavRoute.BottomAssets, R.drawable.ic_asset, R.drawable.ic_asset, "자산 관리"),
    RECORDS("가계부", BottomNavRoute.BottomRecords, R.drawable.ic_calendar, R.drawable.ic_calendar, "가계부"),
    HEALTH("건강", BottomNavRoute.BottomHealth, R.drawable.ic_health, R.drawable.ic_health, "건강"),
    SHOPPING("쇼핑", BottomNavRoute.BottomShopping, R.drawable.ic_bag, R.drawable.ic_bag, "쇼핑")
}
```

### BottomNavController 클래스 생성

필요한 기능

- 현재 선택된 탭 확인 (시각적으로 다른 Icon 를 표시할 때 사용함)

```kotlin
private val currentDestination: NavDestination?
    @Composable get() = navController
        .currentBackStackEntryAsState().value?.destination

val currentTab: BottomTab?
    @Composable get() = BottomTab.entries.find { tab ->
        currentDestination?.route == tab.route::class.qualifiedName
    }
```

각 바텀 탭에서 `tab == currentTab` 이면 다른 selectedIcon 을 적용하고, 아니면 unSelectedIcon 을 적용합니다.

- 바텀 탭 클릭 시 해당 화면으로 이동하는 기능

```kotlin
fun navigate(tab: BottomTab) {
		val navOptions = navOptions {
		    popUpTo(BottomTab.HOME.route) {
		        inclusive = false
		    }
		    launchSingleTop = true
		    restoreState = true
		}
    when (tab) {
        BottomTab.HOME -> navController.navigateToHome(navOptions)
        BottomTab.ASSETS -> navController.navigateToAssets(navOptions)
        BottomTab.RECORDS -> navController.navigateToRecords(navOptions)
        BottomTab.HEALTH -> navController.navigateToHealth(navOptions)
        BottomTab.SHOPPING -> navController.navigateToShopping(navOptions)
    }
}
```

**`popUpTo(BottomTab.HOME.route) { inclusive = false }`**

뒤로가기 시 BottomTab.Home.route , 즉 홈까지의 스택을 제거합니다. 

스택에 (Top)[현재 화면 - (A) - (B) - (C) - Home - (D) - …](Bottom) 이런식으로 쌓여있을 때, 뒤로가기를 하면 현재화면 , A , B , C 가 스택에서 제거됩니다.

`inclusive = false` 속성을 통해 파라미터로 들어온 Home 은 스택에서 제거되지 않습니다.

`inclusive` 속성의 기본값은 `false` 지만 명시적으로 선언해주었습니다.

**`launchSingleTop = true`**

현재 탑(Top) 목적지가 이동하려는 목적지와 같다면 새 인스턴스를 만들지 않고 기존 인스턴스를 재사용합니다.

같은 탭을 여러 번 누를 때, 화면이 계속 중첩되지 않도록 방지합니다.

**`restoreState = true`**

해당 목적지로 이동할 때 이전에 저장된 **상태를 복원**합니다. 

탭 간 이동 시 스크롤 위치, 입력 내용 등 `BottomNavigation`이나 `NavHost`와 함께 사용할 때 탭 전환 간의 상태 유지를 위해 주로 사용됩니다.

- 바텀 네비게이션 UI 를 표시할 지 알려주는 기능

특정 화면에서는 바텀 네비게이션이 보이면 안 될 때 사용합니다.

```kotlin
@Composable
fun shouldShowBottomBar() : Boolean {
		// 기능 정의 
		val showBottomBar = BottomTab.entries.any {
        currentDestination?.hasRoute(it.route::class) ?: false
    }
		return showBottomBar
}
```

이 경우에는 현재 경로가 BottomTab 경로에 존재한다면 바텀 네비게이션을 보여줍니다. (그 외의 화면에서는 바텀 네비를 숨깁니다.)

- 전체 코드

```kotlin
class BottomNavController(
    val navController: NavHostController
) {
    private val currentDestination: NavDestination?
        @Composable get() = navController
            .currentBackStackEntryAsState().value?.destination

    val startDestination = BottomTab.HOME.route

    val currentTab: BottomTab?
        @Composable get() = BottomTab.entries.find { tab ->
            currentDestination?.route == tab.route::class.qualifiedName
        }

    fun navigate(tab: BottomTab) {
        val navOptions = navOptions {
            popUpTo(BottomTab.HOME.route) {
                inclusive = false
            }
            launchSingleTop = true
            restoreState = true
        }

        when (tab) {
            BottomTab.HOME -> navController.navigateToHome(navOptions)
            BottomTab.ASSETS -> navController.navigateToAssets(navOptions)
            BottomTab.RECORDS -> navController.navigateToRecords(navOptions)
            BottomTab.HEALTH -> navController.navigateToHealth(navOptions)
            BottomTab.SHOPPING -> navController.navigateToShopping(navOptions)
        }
    }

    private fun NavController.navigateToHome(navOptions: NavOptions) {
        navController.navigate(BottomTab.HOME.route, navOptions)
    }

    fun NavController.navigateToAssets(navOptions: NavOptions) {
        navController.navigate(BottomTab.ASSETS.route, navOptions)
    }

    fun NavController.navigateToRecords(navOptions: NavOptions) {
        navController.navigate(BottomTab.RECORDS.route, navOptions)
    }

    fun NavController.navigateToHealth(navOptions: NavOptions) {
        navController.navigate(BottomTab.HEALTH.route, navOptions)
    }

    fun NavController.navigateToShopping(navOptions: NavOptions) {
        navController.navigate(BottomTab.SHOPPING.route, navOptions)
    }

    @Composable
    fun shouldShowBottomBar() = BottomTab.entries.any {
        currentDestination?.hasRoute(it.route::class) ?: false
    }

}
```

### 바텀 NavHost 생성

```kotlin
@Composable
fun BottomNavHost(
    modifier: Modifier = Modifier,
    navigator: BottomNavController,
    padding: PaddingValues
) {
    NavHost(
        navController = navigator.navController,
        startDestination = navigator.startDestination,
    ) {
        composable<BottomNavRoute.BottomHome> {
            BottomHomeRoute(padding = padding)
        }
        composable<BottomNavRoute.BottomAssets> {
            BottomAssetsRoute(padding = padding)
        }
        composable<BottomNavRoute.BottomRecords> {
            BottomRecordsRoute(padding = padding)
        }
        composable<BottomNavRoute.BottomHealth> {
            BottomHealthRoute(padding = padding)
        }
        composable<BottomNavRoute.BottomShopping> {
            BottomShoppingRoute(padding = padding)
        }
    }
}
```

편의상 이동 이벤트는 구현하지 않았습니다.

실제 사용한다면 메인 탭 마다 Nested Nav Graph 가 형성 될 것입니다.

```kotlin
fun MainNavHost(...) {
		NavHost(...) {
				homeGraph(...)
				assetsGraph(...)
				recordsGraph(...)
				healthGraph(...)
				shoppingGraph(...)
		}

```

### 바텀 네비게이션 컴포넌트 구현

상위 요소로부터 `BottomTab` 리스트에 대한 정보를 전달받고, 만든 **`BottomNavController`** 클래스로부터 `currentTab`, `onTabSelected` 이벤트를 전달받습니다.

```kotlin
@Composable
fun BottomBar(
    modifier: Modifier = Modifier,
    visible: Boolean,
    tabs: List<BottomTab>,
    currentTab: BottomTab?,
    onTabSelected: (BottomTab) -> Unit,
) {
    AnimatedVisibility(
        visible = visible,
        enter = fadeIn() + slideIn { IntOffset(0, it.height) },
        exit = fadeOut() + slideOut { IntOffset(0, it.height) }
    ) {
        Row(
            modifier = modifier
                .fillMaxWidth()
                .height(80.dp)
                .drawBehind {
                    val borderThickness = 1.dp.toPx()

                    drawLine(
                        color = Color.DarkGray,
                        start = Offset(0f, 0f),
                        end = Offset(size.width, 0f),
                        strokeWidth = borderThickness
                    )
                },
        ) {
            tabs.forEach { tab ->
                BottomBarItem(
                    tab = tab,
                    selected = tab == currentTab,
                    onClick = { onTabSelected(tab) },
                )
            }
        }
    }
}

@Composable
private fun RowScope.BottomBarItem(
    modifier: Modifier = Modifier,
    tab: BottomTab,
    selected: Boolean,
    onClick: () -> Unit,
) {
    val itemSelectColor = if (selected) Color.Black else Color.DarkGray
    val itemSelectIcon = if (selected) tab.selectedIcon else tab.unselectedIcon

    Column(
        modifier = modifier
            .padding(vertical = 10.dp)
            .fillMaxHeight()
            .align(Alignment.CenterVertically)
            .weight(1f)
            .selectable(
                selected = selected,
                role = Role.Tab,
                onClick = onClick,
                indication = null,
                interactionSource = remember { MutableInteractionSource() }
            ),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(6.dp, Alignment.CenterVertically)
    ) {
        Icon(
            imageVector = ImageVector.vectorResource(itemSelectIcon),
            contentDescription = tab.description,
            tint = Color.Unspecified
        )
        Text(
            text = tab.label,
            color = itemSelectColor
        )
    }
}

@Preview
@Composable
private fun MainBottomBarPreview() {
    ComposeNavigationTheme {
        BottomBar(
            visible = true,
            tabs = BottomTab.entries,
            currentTab = BottomTab.HOME,
            onTabSelected = { },
        )
    }
}
```

이 UI 코드는 참고용이니 복사 붙여넣기 후 테스트해보시길 바랍니다.

### MainActivity

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            ComposeNavigationTheme {
		            val navController = rememberNavController()
                val navigator: BottomNavController = remember(navController) { BottomNavigator(navController) }

                Scaffold(modifier = Modifier.fillMaxSize(),
                    bottomBar = {
                        BottomBar(
                            modifier = Modifier
                                .background(Color.White)
                                .navigationBarsPadding(),
                            visible = navigator.shouldShowBottomBar(),
                            tabs = BottomTab.entries,
                            currentTab = navigator.currentTab,
                            onTabSelected = { navigator.navigate(it) }
                        )
                    }) { innerPadding ->
                    BottomNavHost(
                        navigator = navigator,
                        padding = innerPadding
                    )

                }
            }
        }
    }
}
```