
![KakaoTalk_20230323_174505321](https://user-images.githubusercontent.com/121784780/227149618-b65979bc-04f1-49fd-b93e-dbbbb74c53bd.png)

***

# 목차
1. 프로젝트 소개
2. 역할
3. 프로젝트 설계 과정
4. 주요 기능(화면 시연)
5. 문제 해결 방안
6. 추후 기능

***

# LTM
**<h3>Listen To My PlayList</h3>**
요즘 감성을 빼고는 문화를 논할 수 없다.<br>
<br>평범한 사진만 공유하는 소셜 네트워크 서비스가 아닌, 정말. 찐 감성을 공유하는.<br>
<br>그런 소셜 네트워크 서비스를 만들고 싶었다.

## Introduce
나만의 플레이리스트를 만들어 공유하는 커뮤니티<br>
<br>현재 많은 음악 스트리밍 사이트에 플레이리스트 공유기능이 있다<br>
<br>카톡, 개인 블로그 등에 공유할 수 있다<br>
<br>하지만 그것을 일일히 찾아야하는 번거로움이 있어<br>
<br>공유하고자하는 플리를 한눈에 볼 수 있는 서비스를 만듦

***

# Member

* [<img src="https://user-images.githubusercontent.com/121784780/227198588-b3a24c2f-1ee4-4872-92cf-1d3ef8caef8f.svg" width="15">](https://github.com/scars97) 박성현 : 플레이리스트/ 음악api
* [<img src="https://user-images.githubusercontent.com/121784780/227198588-b3a24c2f-1ee4-4872-92cf-1d3ef8caef8f.svg" width="15">](https://github.com/1eeseunghun) 이승훈 : 게시판/ 전체 기능 보수
* [<img src="https://user-images.githubusercontent.com/121784780/227198588-b3a24c2f-1ee4-4872-92cf-1d3ef8caef8f.svg" width="15">](https://github.com/sohyunHAN) 한소현 : 마이페이지/위시리스트 기능
* [<img src="https://user-images.githubusercontent.com/121784780/227198588-b3a24c2f-1ee4-4872-92cf-1d3ef8caef8f.svg" width="15">](https://github.com/Daegwang-Cho) **조대광 (조장) : 로그인/회원가입 전체화면 디테일 수정**

***

# 프로젝트 설계 과정
2023.02.13 ~ 2023.03.23

	1 week - 피그마를 이용한 화면 설계

	2 week - DB 설계

	3,4 week - 기능 구현

	4,5 week - 화면 구현, 디버그

***

## 🛠개발 스택
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white"><br/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MYSQL&logoColor=white"><br/>
<img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=Gradle&logoColor=white"><br/>

<img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=for-the-badge&logo=Spring Boot&logoColor=white"><br/>
<img src="https://img.shields.io/badge/Spring Security-6DB33F?style=for-the-badge&logo=Spring Security&logoColor=white"><br/>
<img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=Thymeleaf&logoColor=white"><br/>

<img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=HTML5&logoColor=white"><br/>
<img src="https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=CSS3&logoColor=white"><br/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=JavaScript&logoColor=white"><br/>

<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=Git&logoColor=white"><br/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white"><br/>
<img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=Bootstrap&logoColor=white"><br/>


***

# ERD
![KakaoTalk_20230323_175516202](https://user-images.githubusercontent.com/121784780/227152029-101d7056-bf40-42f9-b840-41fd3baae708.png)

# Docs

<details>
  <summary>
   정책정의서
  </summary>
  <ul>

![정책정의서](https://user-images.githubusercontent.com/121784780/227158532-41dce981-a763-41a5-be4f-81bac17c453e.jpg)

  </ul>
 </details>
<details>
  <summary>
   기능정의서
  </summary>
  <ul>

![기능정의서](https://user-images.githubusercontent.com/121784780/227159623-86ca9a5c-18fa-41ef-8635-abe5fad4ce32.jpg)

  </ul>
 </details>







# 화면소개
<details>
  <summary>
   로그인/회원가입
  </summary>
  <ul>

![KakaoTalk_20230323_183225485](https://user-images.githubusercontent.com/121784780/227161400-cb59ac69-2290-4fe6-9ebf-e9aac03a0651.png)
![KakaoTalk_20230323_183340438](https://user-images.githubusercontent.com/121784780/227161762-2fa15cd9-89d8-4c1b-977e-91b36a341547.png)
![KakaoTalk_20230323_183356893](https://user-images.githubusercontent.com/121784780/227161886-cb9553a1-d583-4399-8d13-f5af482cdccb.png)

  </ul>
 </details>

<details>
  <summary>
   플레이리스트
  </summary>
  <ul>

![KakaoTalk_20230323_183431041](https://user-images.githubusercontent.com/121784780/227162039-2a611970-451e-4333-b4ee-412993e70ba8.png)
![KakaoTalk_20230323_183538445](https://user-images.githubusercontent.com/121784780/227162165-92cc7bd0-1769-486f-aa7e-ad076a10f661.png)
![KakaoTalk_20230323_183605114](https://user-images.githubusercontent.com/121784780/227162296-651b8004-2efb-4e83-a1dc-a664b4ee85a2.png)
![KakaoTalk_20230323_183649093](https://user-images.githubusercontent.com/121784780/227162464-eb5a346c-bf7b-46ab-807a-c2158e28af9b.png)

  </ul>
 </details>

<details>
  <summary>
   게시판
  </summary>
  <ul>

![KakaoTalk_20230323_183725903](https://user-images.githubusercontent.com/121784780/227162718-433aad53-ba31-4e18-9b00-e587e0594ad2.png)
![KakaoTalk_20230323_183831794](https://user-images.githubusercontent.com/121784780/227162917-33cffb40-7cdc-43f4-9acc-2f4cbf1e579d.png)
![KakaoTalk_20230323_183828195](https://user-images.githubusercontent.com/121784780/227162926-f61e6a5d-6042-4268-ad03-ca446b94c769.png)

  </ul>
 </details>

