```jsx
nodemon --save dev //옵션 뭐지?
```

개발할때만 사용되는 의존성 모듈 추가됨

깃헙에 프로젝트 올릴 때 중요함!(아마 안올라가는듯)

`--save` 옵션

- package.json의 dependency에 모듈을 추가
- npm5부터는 디폴트로 적용됨

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/15827269-e6b3-4822-a927-e0f144b14f98/Untitled.png)

```json
"scripts": {
    "watch" : "nodemon app.js",
},
```

package.json에 추가

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f4ef2f9f-d788-4e14-a575-0c397bba5ec2/Untitled.png)