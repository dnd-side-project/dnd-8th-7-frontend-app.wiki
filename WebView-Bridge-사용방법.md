
# WebView에서

`webBridge`는 싱글톤 인스턴스입니다.
RN과 통신할 때 이 객체의 메소드를 사용합니다.

## RN의 액션 실행하기

### 1. RN의 `List Bottom Sheet` 사용하기 (`useRNListBottomSheet`)

```ts
import useRNListBottomSheet from '@/utils/react-native-webview-bridge/bottom-sheet/useRNBottomSheet'
```

`useRNListBottomSheet`를 `import` 합니다.

```ts
const bottomeSheetUniqueKey = 'REST'
const [open, close] = useRNListBottomSheet(bottomeSheetUniqueKey)
```

|name|desc|
|---|---|
|`bottomeSheetUniqueKey`|RN에서 바텀 시트를 구분할 키|
|`open`|List 바텀 시트를 여는 함수|
|`close`|List 바텀 시트를 닫는 함수|

`useRNListBottomSheet`는 `open`과 `close`를 반환합니다.


#### `open(contents, callbacks)`

`contents`는 바텀 시트에 들어갈 내용입니다.

```ts
{
  title?: string;
  items: Array<{key: string; title: string}>;
}
```

|name|desc|
|---|---|
|`title`|optional, 바텀 시트의 제목|
|`items`|`{key, title}`로 이루어진 배열|
|`items.key`|`items` 내에서 유일한 키. 콜백 함수 `onItemClick(key)`이 호출될 때 아이템을 구분하기 위함|


`callbacks`는 [RN의 콜백 메세지 받기]()에서 확인하세요.

#### `close()`

바텀 시트를 닫는 함수입니다.
이 함수를 사용하여 바텀 시트를 닫을 수 있고, RN 내에서 유저의 동작으로도 닫을 수 있습니다.


<details>
<summary><h4>전체 예시<h4></summary>

```ts
import webBridge from '@/utils/react-native-webview-bridge'
import useRNListBottomSheet from '@/utils/react-native-webview-bridge/bottom-sheet/useRNBottomSheet'
import { useEffect, useState } from 'react'

export default function WebViewTestPage() {
  const [text, setText] = useState(['초기'])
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

  useEffect(() => {
    webBridge.init()
    return () => {
      webBridge.unmount()
    }
  }, [])

  return (
    <>
      <button onClick={handleOpenBottomSheet}>바텀 시트 열기</button>
      <button onClick={handleCloseBottomSheet}>바텀 시트 닫기</button>
      <div>
        {text.map((txt, idx) => (
          <div key={idx}>{txt}</div>
        ))}
      </div>
    </>
  )
}
```
</details>



## RN의 콜백 메세지 받기
### 초기 세팅

```ts
import webBridge from '@/utils/react-native-webview-bridge'
```
`webBridge`를 `import` 합니다.

```ts
  useEffect(() => {
    webBridge.init()
    return () => {
      webBridge.unmount()
    }
  }, [])
```

|name|desc|
|---|---|
|`init`|RN의 메세지를 받을 수 있도록 이벤트 리스너를 등록|
|`unmount`|등록한 이벤트 리스너 제거|

### 콜백 함수 정의
`useRNListBottomSheet`로 리턴된 `open()` 함수의 두 번째 파라미터로 콜백 함수를 정의합니다.

> 정의된 콜백 함수 목록

|name|desc|
|---|---|
|`onItemClick(key:string)`|리스트 바텀 시트의 엘리먼트가 클릭되었을 경우 실행. `key`는 `items`의 `key`|
|`onClose()`|바텀 시트가 닫혔을 경우 실행|




# React Native에서

## WebView에서 보낸 메세지 받아서 실행하기

## WebView로 콜백 메세지 보내기




