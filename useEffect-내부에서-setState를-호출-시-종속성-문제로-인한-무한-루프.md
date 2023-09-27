### 상황

- 길드 랭킹 페이지에서 서버 선택 UI와 랭킹이 조회되는 부분을 각각의 컴포넌트로 분리하는 작업을 하던 중, 선택된 서버 이름을 상위 컴포넌트에 전달하려던 중 useEffect 내부에서 쓰이던 setState를 작동하는 함수 때문에 의존성 배열 부분에서 Warning이 발생하였습니다. Warning을 제거하려고 의존성 배열에 해당 함수를 입력했더니 무한 루프가 발생하였습니다.

### 해결 과정

- 원인) ```useEffect```로 인해 ```setState``` 함수가 실행이 되면 state가 변경돼서 컴포넌트가 리렌더링 되고, 이 때문에 useEffect와 setState 함수가 계속 반복되는 부분 때문에 무한 루프가 발생했던 것이었습니다.

```
// 부모 컴포넌트
  const getSelectedData = (isSelected, serverName) => {
    setSelectServer(isSelected);
    setServerName(serverName);
  };

// 자식 컴포넌트
useEffect(() => {
    if (isSelect && serverName !== '') {
      getSelectedData(isSelect, serverName);
    }
  }, [isSelect, serverName]);
```

- 해결

   - 무한 루프를 해결하기 위해서는 의존성 배열을 빈 배열로 사용하는 법과 ```useCallback```을 이용해 메모이제이션 된 함수를 사용하는 법이 있었습니다. 

   - 서버가 선택되었을 때만 순위를 보여주기 때문에 값을 확인하는 과정이 필요했으며, 이 때문에 첫 번째 방법인 의존성 배열을 비우는 법을 사용하지 못하였습니다.

   - 그래서 두 번째 방법인 useCallback을 이용해 메모이제이션 된 함수를 의존성 배열에 추가해 무한 루프 문제를 해결하였습니다.

```
const sendData = useCallback(() => {
    getSelectedData(isSelect, serverName);
  }, [isSelect, serverName, getSelectedData]);

  useEffect(() => {
    if (isSelect && serverName !== '') {
      sendData();
    }
  }, [isSelect, serverName, sendData]);
```


