localhost:8080의 자바 스프링 서버를 실행 시킵니다. <br/>
인텔리제이 좌측 상단 재생 버튼을 클릭하면 실행 됩니다.

인텔리제이에서 제공하는 터미널을 이용해서 폴더 내에 src/main/frontend로 이동합니다. <br/>
cd src/main/frontend 폴더 내에서 리액트를 실행시킵니다. 
<p>
npm start
</p>
<p>
localhost:3000/api/list 에 접속하여 페이지가 정상적으로 뜨는 지 확인합니다.
</p>


***


Springboot에서 제공하는 JPA를 사용하고 있기때문에 mybatis/ibatis 처럼 별도로 쿼리문을 작성하지 않게 되어 있습니다. <br/>
controller > service > repository  / entity 로 구성되어 있습니다.<br/>
repository가 JPA 사용의 호출 역할을 하기 때문에 별도의 명령어들로 데이터를 조회하거나 가져올 수 있습니다. <br/>
<p>
![image](https://github.com/lfit1106/Spring_React/assets/67989002/943a0e3c-2dc1-4e39-8323-931188230b6d)
</p>

***




react를 실행할 경우 frontend 폴더로 이동한 뒤에 실행해야 합니다. <br/>
<p>
![image](https://github.com/lfit1106/Spring_React/assets/67989002/7e8eb4c3-28b1-407e-a5ae-36e9ca3f7167)
</p>
<br/>

react는 실행 localhost:3000으로 실행이 됩니다. <br/>
<p>
![image](https://github.com/lfit1106/Spring_React/assets/67989002/1f0039b7-6f3f-47de-9b69-ca3d3d701de8)
</p>

