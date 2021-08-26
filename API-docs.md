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

```
{  
    'problems': [  
        {  
            'proNum': 1,  
            'proTitle': '더하기'  
        },  
        {  
            'proNum': 2,  
            'proTitle': '빼기'  
        },  
    ]  
}  
```

## One Problem

### url

[GET]  
~/problem/<problem_id>

### request

### response

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| proTitle | String | O | 문제제목 |
| proDesc | Object | O | 문제설명 |
| testCases | list | O | 밑의 두개를 묶은 리스트 |
| inputEx | String | X | 입력예시 묶어서 리스트로 |
| outputEx | String | X | 출력예시 묶어서 리스트로 |

```
{  
    'proDesc': '정수 A와 B를 입력받아 A+B 출력',
    'testCases': [  
        {
            'inputEx': '1\n1',  
            'outputEx': '2'  
        },  
        {  
            'inputEx': '99\n13',  
            'outputEx': '112'  
        },  
    ]  
}  
```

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