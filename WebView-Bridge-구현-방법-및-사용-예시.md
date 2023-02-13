## Bridge 구현 방법
RN과 웹뷰는 event로 통신할 수 있기 때문에 문자열로만 소통이 가능합니다. 
그래서 컴포넌트 혹은 함수를 직접 전달하지 못하며, 원하는 액션이 있을 경우 미리 정의하여 사용해야 합니다.

불편함을 최소화하기 위해 사용하기 편하도록 **web에선 `hooks`, app에선 커스텀 `WebView` 컴포넌트**를 이용하도록 하였습니다.


### WebView -> React Native
웹뷰에서 RN으로 보낼 메세지의 타입입니다. 웹뷰에서 전달할 이벤트는 모두 이 타입을 따라야 합니다.
```ts
{
  type: 실행할_액션,
  data: {
    eventKey: 유일한 키,
    contents?: {
      // 자유롭게 정의
    }
  }
}
```

* `type` : 실행할 액션입니다. 현재는 리스트 바텀 시트 열기, 닫기만 정의된 상태입니다(2023.02.14.). 추후에 계속해서 업데이트될 예정입니다.
* `data.eventKey` : 이벤트 키입니다. 유일해야 합니다. 유일하지 않을 경우 이전에 등록한 이벤트가 덮어씌워집니다.
* `data.contents` : RN에 전달할 데이터입니다. `any` 타입입니다.

### React Native -> WebView
RN에서 웹뷰로 보낼 메세지 타입입니다. RN에서 전달할 이벤트는 모두 이 타입을 따라야 합니다.
```ts
{
  type: 실행할_액션,
  eventKey?: 웹뷰에서_이전에_받은_키,
  data: {
    // 자유롭게 정의
  }
}
```

* `type` : 현재는 `콜백함수 실행` 타입만 존재합니다. 이 경우 `data`의 타입은 아래와 같습니다.
   
    ```ts
    {
      type: 실행할_액션,
      eventKey?: 웹뷰에서_이전에_받은_키,
      data: {
        callbackKey: 콜백함수_이름,
        parameters: 객체
      }
    }
    ```
  * `callbackKey` 는 함수의 이름입니다. RN에 `onClose`, `onItemClick` 등 이미 정의된 콜백 함수가 있습니다. 



## Bridge 사용 예시
위에서 언급한 구현 방식을 사용하기 편하도록 래핑한 구현체가 있습니다.   
더 자세한 사용 방법은 [해당 문서](https://github.com/dnd-side-project/dnd-8th-7-frontend-app/wiki/WebView-Bridge-%EC%82%AC%EC%9A%A9%EB%B0%A9%EB%B2%95)를 참조해주세요.

### Web에서 사용

기능 
* 리스트 바텀 시트 open/close

```ts
  const [open, close] = useRNListBottomSheet('REST')

  const handleOpenBottomSheet = () => {
    open(
      {
        title: '휴식',
        items: [
          { key: 'edit', title: '수정하기' },
          { key: 'delete', title: '삭제하기' },
          {
            key: 'saveBlock',
            title: '블럭 저장하기',
          },
          { key: 'delay', title: '다른 날로 미루기' },
        ],
      },
      {
        onItemClick: (key: string) => {
          setText((arr) => [...arr, '아이템 클릭' + key])
        },
        onClose: () => {
          setText((arr) => [...arr, '모달 닫힘'])
        },
      },
    )
  }

  const handleCloseBottomSheet = () => {
    close()
  }
```


### React Native -> WebView
웹뷰와 통신이 필요한 경우 `import WebView from '@/components/WebView'` 컴포넌트를 사용할 수 있습니다.
이 WebView 컴포넌트에 WebView에서 실행할 액션과 이 액션의 미리 정의된 이벤트 콜백 함수가 정의되어 있습니다.

```ts
<WebView
  source={{uri: 'http://localhost:3000/webview-test'}}
  automaticallyAdjustContentInsets={false}
/>
```

