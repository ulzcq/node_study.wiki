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