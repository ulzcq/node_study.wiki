### Route Parameters


### 개발 의존성
```jsx
nodemon --save dev //옵션 뭐지?
```

개발할때만 사용되는 의존성 모듈 추가됨

깃헙에 프로젝트 올릴 때 중요함!(아마 안올라가는듯)

`--save` 옵션

- package.json의 dependency에 모듈을 추가
- npm5부터는 디폴트로 적용됨

![image](https://github.com/ulzcq/node_study/assets/43891587/a9a0aabc-24bf-4285-bf7c-20f2e0a7d3ab)
```json
"scripts": {
    "watch" : "nodemon app.js",
},
```

package.json에 추가

![image](https://github.com/ulzcq/node_study/assets/43891587/6ebadf25-7dfd-44ef-9672-cc70b9bd87de)


### 미들웨어
![image](https://github.com/ulzcq/node_study/assets/43891587/e13c32fa-08c0-4994-a3f3-83c41c07e8cf)
- `app.use`function -> 미들웨어를 어플리케이션에 등록함
- 3개 인자. next() 인자는 다음에 부를 미들웨어를 호출할 수 있음
- 맨 마지막 미들웨어는 `app.get`같이 http 메서드와 엔드포인트로 매핑됨

