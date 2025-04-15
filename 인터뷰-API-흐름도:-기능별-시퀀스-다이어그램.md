1. 인터뷰생성 시퀀스 (POST /api/interviews)
<pre>

User       Server       DB
 |           |           |
 |---------> |           |  ← ① 인터뷰 생성 요청 (POST /api/interviews)
 |           |---------> |  ← ② DB 저장 
 |<----------|           |  ← ③ 생성된 interviewId 응답 반환

</pre>

2. 질문 요청 시퀀스 (POST /api/interviews/{interviewId}/questions)
<pre>

User       Server       GPT         DB
 |           |           |           |
 |---------> |           |           |  ← ① 질문 요청 (interviewId만 전달)
 |           |---------------------> |  ← ② DB interviewId로 topic 조회
 |           |<--------------------- |  ← ③ topic 조회 결과 반환
 |           |---------> |           |  ← ④ GPT topic으로 GPT 질문 생성 요청
 |           |<--------- |           |  ← ⑤ GPT가 질문 목록 반환
 |           |---------------------> |  ← ⑥ 질문 DB 저장
 |<----------|           |           |  ← ⑦ 사용자에게 질문 응답 반환

</pre>

3. 답변 제출 시퀀스 (각 질문마다 반복)(POST /api/interviews/{interviewId}/questions/{questionId}/answers)
<pre>

User       Server       GPT         DB
 |           |           |           |
 |---------> |           |           |  ← ① 답변 제출 (POST /api/interviews/{interviewId}/questions/{questionId}/answers)
 |           |---------> |           |  ← ② GPT에게 해당 답변 평가 요청
 |           |<--------- |           |  ← ③ GPT가 개별 피드백 응답 반환
 |           |---------------------> |  ← ④ Answer 저장
 |           |---------------------> |  ← ⑤ Feedback 저장
 |<----------|           |           |  ← ⑥ 저장 완료 응답 (사용자에겐 피드백 보여주지 않음)

</pre>

4. 마지막 질문(Q3) 제출 완료 → 종합 피드백 요청
<pre>
Server       GPT         DB
   |---------> |           |  ← ① 모든 Answer 기반 종합 평가 요청 (generateFinalFeedback)
   |<--------- |           |  ← ② GPT가 final_feedback 응답 반환
   |---------------------> |  ← ③ Interview 테이블에 final_feedback 저장
</pre>

5. 모든 질문에 대한 개별 피드백 + 종합 피드백 응답  
<pre>
User       Server       DB
 |---------> |           |           |  ← ① 사용자: 결과 확인 (GET /api/interviews/{interviewId}/results)
 |           |---------->|           |  ← ② DB에서 3개의 질문 + 답변 + 피드백 + final_feedback 조회
 |<----------|           |           |  ← ③ 응답: 전체 결과 반환
</pre>