Welcome to the Git_Tutorial wiki!


# GIT & GITHUB

### opensource : 아래 다섯가지가 모두 공개 및 모든 사용자에 의해 반영되는 s/w
(보통은, commit권한은 프로젝트 관련자들한테만 제공.)
* 기획/의도
* 의사결정
* **메뉴얼**
* 소스코드
* 사후관리

## WHY OpenSource??
* 정부 예산 대부분이 opensource에 지원됨(특정 기업에 특혜X)
* 실력 증명자료(연봉협상)
* 큰 규모의 프로젝트

## 사례들
### google(white paper작성 -> 코드화(google) -> (퇴사직원)오픈소스화 -> 기존 구글제품의 도태, 오픈소스코드의 대세화)
	* MapReduce  -> Hadoop(Much better)
	* BigTable -> HDFS -> HBase
	* Google Code Search -> SourceGraph
	* Borg -> Docker

### 비개발자들도 버전관리용으로 Git을 사용한다.
* ex) seoul-opengov/opengov, 백악관 각종정보


## Version Control System
 ### SVN : 파일마다 버전번호를 매겨서 따로따로 저장
	-> 파일이 1개인 경우에만 가능…(여러개의 파일이 여러군데에 흩어져있으면...)
 ### Client-server 
*  저장소가 Server 1곳.(Central VCS server), server에서 최종버전 관리
*  svn, cvs
*  online상태가 아니면 개발불능
*  branch가 Server에서만 생겨남, 관리가 안된다.
*  매 버전마다(시간경과에 따른 수정) 파일을 전부 갖는다.
### Distributed (GIT): 
-  저장소가(repository) client마다 각각 존재함.
-  매 버전마다 ‘snapshot만 갖는다.’(달라지지 않은 파일은 link만 갖는다.)


## GIT - HASH
* 매 버전마다 hash값을 <b>랜덤</b>으로 준다.
-> 번호로 매기게 되면, 여러명이 같이 개발시, 번호가 꼬이게 된다.
* 다음 버전은 이전 버전의 hash값(부모 hash값)을 가리킨다.
![hash 7자리](https://github.com/desewenkdk/Git_Tutorial/blob/master/%EC%BA%A1%EC%B2%98.JPG)
![hash를 이용해서 이전 버전과 다른 사람들의 스냅샷을 구분](https://github.com/desewenkdk/Git_Tutorial/blob/master/%EC%BA%A1%EC%B2%981.JPG)
### Local, Stage, repository
* local에서 작업, Stage위에 올려진 파일들만 Repository에 올라갈 수 있다.

* #### Stage사용 사례 
  * 아직 commit할 상황은 아닌데(개발중) 다른 버전의 코드를 봐야하는 경우
  * stage에 잠깐 쓰던 코드를 올려놓고, 다른 버전의 코드를 보고, 다시 stage에서 끌어오기. 

## GIT, GITHUB 관리
* 버전관리 툴로 <b>SourceTree</b>를 애용하자.
### gitignore
* 버전관리시 커밋을 무시할 파일들의 목록을 지정한다.
* 주로 컴파일된 파일(.class, .obj등)


### stage, commit
* 항상, stage된 후 commit됨을 기억하자.
* git reset 명령어를 통해, unstage할 수 있다.
* local 변경사항은 항상 추적하지만, remote에서만 변경된 변경사항은 추적하지 않는다.
  * fetch를 통해서 뭐가 바뀌었는지 확인하자.

### tag
* #### HEAD tag
  * 현재 작업폴더가 바라보고 있는 버전을 의미함
  * Source에서 이전 commit을 더블클릭해서 이동가능하다. (rollback) 이후에 branch를 나눠서 버전관리 수행.
  * ![head - 최신](https://github.com/desewenkdk/Git_Tutorial/blob/master/head1.JPG)
  * ![head가 이전](https://github.com/desewenkdk/Git_Tutorial/blob/master/head2.JPG)
* #### master
  * 기본 브랜치
  * github페이지나, sourceTree에서 브랜치를 선택해서 보자
* #### origin
  * 원격 저장소를 의미하는 alias, 이름변경 가능하다.
  * origin/HEAD : 원격 저장소가 바라보는 버전. origin/master : 원격 저장소의 기본 브랜치

### branch, merge, checkout
* #### branch
  ![](https://github.com/desewenkdk/Git_Tutorial/blob/master/branch.JPG)

* #### merge
  * 충돌작업을 해결하고 합쳐야한다. 
  * ##### Fast-foward merge
    * 부모가 같은 경우, (master)부모 포인터만 이동한다.
    * 별도의 commit이 생성되지 않는다.
    
  * ##### 3-Way Merge
    * 부모가 같지 않은 경우.
    * merge commit이 생성된다. 
    * 충돌은 수동으로 해결 후 원하는 branch에서 merge하자.
    * ![](https://github.com/desewenkdk/Git_Tutorial/blob/master/3-way%20merge.JPG)

  * #### <color=red>제대로 추적이 되지 않아서 editor에서 소스가 바뀌지 않는 경우도 존재한다.</color>
* #### checkout
  * head를 바꾸는 작업.
* #### pull
  * 원격지의 버전이 높은 경우, 끌어다오기.
  * push하기 전에 pull을 하지 않으면 push가 안된다...
  * 이러한 원리로, 미리 프로젝트를 원격으로 생성한 후, 로컬 리파지토리를 푸시하고 싶은 경우, 애로사항이 생길 수 있다.</b>
  =><color = red> 리파지토리를 원격에서 생성할 경우, 초기화를 시키지 말고(gitignore등의 설정파일을 초기화 하면서 최초 커밋 생성을 묻는데, 체크해제한다.)빈 리파지토리로 생성한 후, 로컬리파지토리를 원격에 푸시하자!</color>

### 기타 명령어들
* #### branch, diff
  * git branch -a
  * ![]()
## Communication
* Speaking 보다 Text, Drawing
### markdown
* markdown소스를 미리 작성해놓고 붙여넣어서 문서를 완성하자.
* <http://marxi.co/#dancing-with-evernote/>
* markdown문서 생성 툴 : [haroopad](http://pad.haroopress.com)
### mockup
* 그림 그려주는 툴.
* <https://balsamiq.com/>
* kakao : [Oven](https://ovenapp.io/)

## Github with EveryBody
### Fork
* repository를 통째로 copy해온다.
* repository의 모든 권한을 갖는다.(수정 권한이 없는 코드를 만지고 싶을 때......)
* ***매우 권장***
* fork를 해온 다음에 contribute를 요청하기 위해서는, 
  * 1.master branch는 fork해온 상태 그대로 둔다.
  * 2.새로 branch를 만들어서 원작자의 버전에서 뭐가 달라졌는지 서로 비교 가능하도록 새 branch에 수정사항을 반영한다. 

### pull request
* fork해온 repository의 원작자에게 수정사항을 받아들여달라 요청.
* 원작자에게 email로 알려주고, 받아들여지면 이메일이 온다. committer에 추가된다.

### Issue
* 질문 및 요구사항 게시판.
* 담당자, label(글마다 달리는 태그), milestones

### Unit Test
* open source프로젝트에서 필수적으로 test code를 만든다.
* 수정사항을 만들었으면 반드시 test code도 작성해야 한다.(없으면 reject)
* #### Travis CI
  * open source에 한해서, github의 pull request마다 테스팅을 무료로 해준다.
  * docker기반으로 작동, 가상머신들을 돌려서 테스팅한다.

* #### Codecov
  * code coverage를 표시한다 - 테스트코드가 테스트를 얼마나 해주는지 확인
  * 테스트코드를 작성하지 않으면 code coverage가 떨어진다....