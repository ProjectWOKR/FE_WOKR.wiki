기존에는 들어가면 유효성 검사가 바로 떴다. 사용자에게 제촉하는것 같고 어떠한 서비스도 이렇게 유효성 검사가 뜨지 않기 때문에 변경을 하였다. <br/>
입력 전 :  <br/>
![image](https://user-images.githubusercontent.com/105590167/227927344-061581e0-4d57-48e1-8abf-a294a77690f8.png) <br/>
입력 후 : <br/>
![image](https://user-images.githubusercontent.com/105590167/227927482-8345fd39-a629-49da-beed-4de882c930ad.png) <br/>
기존의 코드를 보면 사진처럼 정규식, 유효성 검사, 에러메세지 모두 useState로 상태관리를 했다. 너무 지저분하기도 하고 상태관리가 많을수록 복잡하다고 판단해 리펙토링을 진행하였다. <br/>
![image](https://user-images.githubusercontent.com/105590167/228931725-bea5a038-fc93-463e-9601-3db4212eb08b.png) <br/>


