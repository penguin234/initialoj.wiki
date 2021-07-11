## List Problems

### request

X

### response

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| 문제번호 | Int | O | 묶어서 리스트로 |
| 문제제목 | String | O | 묶어서 리스트로 |


## One Problem

### url

~/<problem_id>

### request

### response

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| 문제설명 | Object | O | 문제설명 |
| 입력예시 | String | X | 입력예시 |


## Judge

### request

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| 문제번호 | Int | O | 문제번호 |
| 코드 | String | O | 코드 |

### response

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| 체점결과 | Int | O | 맞았나/틀렸나/컴파일에러/등등 |