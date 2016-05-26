git에서 프로젝트를 진행하려면 branch를 따로 생성해야 한다.

로컬 컴퓨터에서 

$ git branch issue#OOOO 
을 통해 브랜치를 생성하고,

$ git checkout issue#OOOO
해당 브랜치를 가져온다.


해당 브랜치에서 작업을 하고 master 브랜치로 돌아오고 싶다면,

$ git checkout master

를 입력하면 된다. 

**※ 브랜치를 만들기 전에 git 홈페이지의 issue에 자세한 사항을 기록하고, 작업을 시작하자!!!**
**※ git 원격 저장소의 issue#1104의 데이터를 가져오고 싶다면, 로컬 컴퓨터에서 해당 브랜치를 만들고 그 브랜치에서 가져와야 한다.**