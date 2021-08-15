# 그라운드 룰 정하기

## 1. 스터디 규칙
 * 커뮤니케이션 툴 : 디스코드
 * 정기 모임 일자 : 매주 토요일 2시
 * 그외 작업 진행에 대해서 디스코드를 통해 수시로 소통 
 * 자율적인 참여(무단 불참에 대한 제제 건 X)

## 2. 스터디 목표
* 단기간 아웃풋 제작 목표
* 책이나 개념적인 부분의 학습 보다는 최종 아웃풋의 구현 초점
	* Spring F/W나 Java
* 서비스 실 배포 까지를 목표
	* 배포 방식에 대해서는 추후 더 구체화 해보도록 하죠
* 소스코드 형상관리는 Github Repository 이용(https://github.com/)
* DataBase, Application architecture 등 에 대한 부분은 추후 더 논의 해보도록 하죠... 

## 3. 계획

* 기획에 대해서는 디코방에서 아이디어를 수시로 올리며 해당 구체화 시키는 걸로
	* 공공 API(https://www.data.go.kr/)를 사용한 서비스 아이디어도 생각해 볼만 할 듯 합니다.
* 개발 프로세스
	* 애자일(Agile) 방법론에 따라 진행(https://www.redhat.com/ko/devops/what-is-agile-methodology)
	* 해당 방식은 반복/점층적으로 확장해나가는 개념이라 팀원간의 피드백과 상호작용이 중요.

### 기술정책(변동가능)

* **형상관리** 
	* Git
	* 원격 저장소는 GitHub 이용
		* 저희 프로젝트 저장소는 나중에 생성...

* **백엔드(Server Side)** 
	* 개발 언어 : Java(아마도 ver 11이상?)
	* 프레임워크 : Spring(아마도 Springboot)
	* IDE는 뭘 쓰실까요?
		* IntelliJ?
		* Spring Tool Suite(STS)?
		* Eclipse?
* **프론트엔드(Client Side)**
	* 언어/플랫폼 미정
* **인프라(Infra)**
	* 배포는 Docker로? 아니면, jar 패키징?
	* DB는 어떤걸로?(DB 안쓰는 서비스가 될 수도 있고..)
