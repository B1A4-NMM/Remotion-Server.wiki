<details>
<summary><h1> 소셜 로그인 받은 jwt에서 PATCH, DELETE 메소드만 안됨 </h1>(2025-07-19)</summary>
<div markdown="1">

## 발생 현상
카카오 로그인으로 받은 jwt에서 PATCH, DELETE만 unauthorized 에러 발생, google은 모두 잘 통과

## 해결
카카오 로그인으로 받은 jwt의 payload에는 id가 string이 아닌 number로 저장되어 있었는데, 이를 string으로 형변환해서 넣어주니 해결됨

## 예상 원인
PUT, PATCH는 AuthGuard에서 검사를 조금 더 빡빡하게 하는 듯함

</div>
</details>


<details>
<summary><h1> 복붙용 </h1>(2025-mm-dd)</summary>
<div markdown="1">

</div>
</details>