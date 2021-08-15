
## 1. 스터디 규칙
 * 커뮤니케이션 툴 : 디스코드
 * 정기 모임 일자 : 매주 토요일 2시
 * 그외 작업 진행에 대해서 디스코드를 통해 수시로 소통 
 * 자율적인 참여(무단 불참에 대한 제제 건 X)

## 2. 스터디 목표
* 단기간 아웃풋 제작 목표
* 책이나 개념적인 부분의 학습 보다는 최종 아웃풋의 구현 초점
* 서비스 실 배포 까지를 목표
	* 배포 방식에 대해서는 추후 더 구체화 해보도록 하죠
* ~~소스코드 형상관리는 Github Repository 이용(https://github.com/)~~ (완료)
* DataBase, Application architecture 등 에 대한 부분은 추후 더 논의 해보도록 하죠... 

## 3. 계획

* 기획에 대해서는 디코방에서 아이디어를 수시로 올리며 해당 구체화 시키는 걸로
	* 공공 API(https://www.data.go.kr/)를 사용한 서비스 아이디어도 생각해 볼만 할 듯 합니다.
        * 기획 아이디어는 수시로 각자 디코방에 올려 주셔도 되고, 정리해서 문서로 공유를 해주셔도 될 듯 합니다.
* 개발 프로세스
	* **애자일(Agile) 방법론** 에 따라 진행(https://www.redhat.com/ko/devops/what-is-agile-methodology)
	* 해당 방식은 반복/점층적으로 확장해나가는 개념이라 팀원간의 피드백과 상호작용이 중요.


### 기술정책(변동가능)

* **형상관리** 
	* 툴은 Git을 사용하시죠... 각자 IDE(STS나 IntelliJ 또는 다른 개발툴)에 붙어있는 Git을 사용해도 좋습니다.
	* 원격 저장소는 GitHub 이용(https://github.com/toyProjectStudy/project.git)
        * 일단 Organization과 Repository 생성은 **@tkfkd249** 님께서 해주셨습니다.
        * Git Branch를 각자 현업에서 어떻게 다루고 계신지 모르겠지만 이부분은 플젝 진행해보면서 **각자 편한 방식대로** 하다가 문제생기면 git branch 전략에 대해 추가 논의하시죠.
            * toyProjectStudy/project 레포지토리에 ```develop``` 과 ```main``` 으로 구분해서 셋업 해놓긴 했습니다.
            * 이 레포지토리를 각자 로컬에 받아서 작업 branch를 따서 로컬 develop 브랜치에 merge후 push를 하던, 개인 repo로 fork를 하던 편한 방식으로 하되,
            * ```develop``` 에 병합 했다가 문제가 없는 코드만 ```main``` 으로 따로 merge를 하는 방식으로 진행 하는걸 최소한의 정책으로 하시죠...  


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
