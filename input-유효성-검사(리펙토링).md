기존에는 들어가면 유효성 검사가 바로 떴다. 사용자에게 제촉하는것 같고 어떠한 서비스도 이렇게 유효성 검사가 뜨지 않기 때문에 변경을 하였다. <br/>
입력 전 :  <br/>
![image](https://user-images.githubusercontent.com/105590167/227927344-061581e0-4d57-48e1-8abf-a294a77690f8.png) <br/>
입력 후 : <br/>
![image](https://user-images.githubusercontent.com/105590167/227927482-8345fd39-a629-49da-beed-4de882c930ad.png) <br/>
기존의 코드를 보면 사진처럼 정규식, 유효성 검사, 에러메세지 모두 useState로 상태관리를 했다. 너무 지저분하기도 하고 상태관리가 많을수록 복잡하다고 판단해 리펙토링을 진행하였다. <br/>
![image](https://user-images.githubusercontent.com/105590167/228931725-bea5a038-fc93-463e-9601-3db4212eb08b.png) <br/>
원래는 에레메세지를 하나하나 관리했었는데 이제는 errors라는 객체를 useState로 관리했고, 성능 개선을 위해 useMemo 훅을 사용했고 회원가입 버튼을 누르면 isValid의 상태에 따라 가입여부를 결정짓게 했다. <br/>
![image](https://user-images.githubusercontent.com/105590167/228953996-cef9eedb-4a54-4356-aa0f-81dbbe7e9607.png) <br/>
![image](https://user-images.githubusercontent.com/105590167/228954806-a4355edc-b16b-4354-9268-93cf235c818c.png) <br/>
또한 만약 사용자가 값을 입력하고 잘못하여 새로고침을 눌렀을 때 값이 사라지는 것을 방지하기 위해 localStorage에 담게 끔 코드를 작성했고, 만약 localStorage에 있다면 그 값을 다시 불러올 수 있게 하였다. <br/>
![image](https://user-images.githubusercontent.com/105590167/228955380-dfd71765-5855-43ce-8f7e-69876c6e3c66.png) <br/>
하지만 여기서 지금 버튼을 눌렀을 때만 에러메세지가 뜨고 있는데 에러메세지를 동적으로 바꾸고 싶었고, 버튼도 input값의 여부에 따라 활성화, 비활성화를 넣고 싶었다. <br/>
해서 validate를 useMemo를 사용하지 않고, errors state도 지우고 userInfo가 변경될때마다 validate가 동작하게 구성을 했다.
![image](https://user-images.githubusercontent.com/105590167/228957227-7cb47521-3718-4f54-b335-4a2dc5bdaecf.png) <br/>

-채운






