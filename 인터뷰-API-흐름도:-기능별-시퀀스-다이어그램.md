1. 인터뷰생성 시퀀스 (POST /api/interviews)
<pre>
```plaintext
User       Server       DB
 |           |           |
 |---------> |           |  ← ① 인터뷰 생성 요청 (POST /api/interviews)
 |           |---------> |  ← ② DB 저장 
 |<----------|           |  ← ③ 생성된 interviewId 응답 반환
```
</pre>

2. 질문 요청 시퀀스 (POST /api/interviews/{interviewId}/questions)
<pre>
```plaintext
User       Server       GPT         DB
 |           |           |           |
 |---------> |           |           |  ← ① 질문 요청 (POST /api/interviews/{interviewId}/questions)
 |           |---------> |           |  ← ② GPT 질문 생성 요청
 |           |<--------- |           |  ← ③ GPT가 질문 응답 반환
 |           |---------------------->|  ← ④ 질문 DB 저장 
 |<----------|           |           |  ← ⑤ 사용자에게 질문 응답 반환
```
</pre>

3. 답변제출 시퀀스 (POST /api/interviews/{interviewId}/questions/{questionId}/answers)
<pre>
```plaintext
User       Server       GPT         DB
 |           |           |           |
 |---------> |           |           |  ← ① 답변 제출 (POST /api/interviews/{interviewId}/questions/{questionId}/answers)
 |           |---------> |           |  ← ② GPT에게 답변 평가 요청
 |           |<--------- |           |  ← ③ GPT가 피드백 응답 반환
 |           |---------------------> |  ← ④ DB 답변 저장
 |<----------|           |           |  ← ⑤ 사용자에게 피드백 응답 반환
```
</pre>