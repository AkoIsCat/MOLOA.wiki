### 상황

- 캐릭터가 착용하고 있는 장비엔 여러 가지 추가 효과들이 있습니다. 이것들 중에는 유저가 레벨에 따라 효과를 추가할 수 있는 항목이 나눠져있는데, 낮은 레벨의 유저는 추가할 수 없는 효과를 조회하던 도중 몇 주 전까지는 문제가 없던 코드에서 버그가 발생하는 것을 확인했습니다.

### 해결

- 원인) 
   - 해당 기능은 type이 IndentStringGroup인 type에만 해당 효과가 들어있어서 IndentStringGroup에 있는 데이터들이 렌더링 되도록 설계했었습니다. 
   - 버그 발생으로 확인 해보니, 분명 몇 주 전까지는 문제가 없는 코드였고 변경된 부분도 없었던지라 API에서 전해주는 데이터의 구조가 변경된 것이라고 예상을 하게 되었습니다.


- 해결) 
   - 안에 들어있는 데이터들을 확인해 본 결과, 각 추가 효과마다 세부 데이터들의 개수가 고정되어 있는 것을 발견하였습니다. 
   - 기존에 type이 IndentStringGroup 인가, 안에 데이터의 값이 존재하는가를 확인하던 조건문에 해당 세부 데이터의 길이가 1이 맞는지를 확인하는 조건을 추가하여 버그를 수정하였습니다.
   - 데이터는 객체 형태이며 있었으며, 객체의 길이를 구하려고 각 key들을 배열로 모아 길이를 확인하였습니다.

```
    if (
          sortEquipmentTooltip[i][key].type === 'IndentStringGroup' &&
          Object.keys(sortEquipmentTooltip[i][key].value).length === 1 && // 추가된 조건
          sortEquipmentTooltip[i][key].value['Element_000'].contentStr[
            'Element_000'
          ].bPoint
        ) {}
```