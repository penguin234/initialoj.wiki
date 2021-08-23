## List Problems

### url

[GET]  
~/problems

### request

X

### response

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| problems | list | O | 밑의 두개를 묶은 리스트 |
| proNum | Int | O | 묶어서 리스트로 |
| proTitle | String | O | 묶어서 리스트로 |


## One Problem

### url

[GET]  
~/problem/<problem_id>

### request

### response

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| proDesc | Object | O | 문제설명 |
| testCases | list | O | 밑의 두개를 묶은 리스트 |
| inputEx | String | X | 입력예시 묶어서 리스트로 |
| outputEx | String | X | 출력예시 묶어서 리스트로 |


## Judge

### url

[POST]  
~/judge

### request

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| proNum | Int | O | 문제번호 |
| langtype | Int | O | 제출언어 |
| code | String | O | 코드 |

### response

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| result | Bool | O | 맞았나? |
| resultDesc | Int | X | 틀린이유 |