Navigator 라이브러리는 `멀티 모듈 간의 화면 이동`을 유연하게 정의하고 사용하기 위한 목적으로 만들어졌습니다.

## Target

현재 화면 이동은 다음 Android Component를 지원합니다.

- Activity/Fragment to Activity
- Fragment (TBD)

## Multi module sample

```
project
│
├──app
│
├──RoutesConst : define navigation routes
│
├── features
│   ├──featureHome
│   │  └──Sample : Navigator
│   ├──feature1
│   │  └──Sample : Navigator, DeepLink, Graph
│   └──feature2
│      └──Sample : Navigator, DeepLink
│
└──core-android : Utility
```

## Architecture

<img src="https://github.com/Pluu/Navigator/blob/master/art/architecture.png" />
