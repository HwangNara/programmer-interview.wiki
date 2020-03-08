# 실무자가 알려주는 Git

## 기초

### Git
1. What is Git?
    1. Git is a `free` and `open source` `distributed version control system` designed to `handle everything` from small to very large projects with `speed` and `efficiency`. ([Git 공식사이트](https://git-scm.com/))
    1. CVS, SVN 등이 있었음
1. Why Git?
    1. 공유 (협업)
        1. 대학교 때 USB로 코드 공유한 경험 있음
        1. 실무에서 일할 때 하나의 프로젝트 내에서 부분을 나눠서 개발하게 됨. 작업이 끝난 코드를 적용해야 개발서버와 리얼서버에 반영할 수 있음
        1. 내가 작업한 코드를 공용 저장소에 합치기 전에 코드 리뷰를 받을 수 있음
    1. 보관 (백업)
        1. 안전하게 나만의 저장소에 코드를 저장해 놓음
        1. 언제 어디서든 코드를 내려 받을 수 있음
        1. GitHub이 망하지 않는 이상 내 코드는 안전
    1. 대세
        1. 수많은 IT 기업들에서 사실상 표준으로 Git을 사용함. 엔터프라이즈 GitHub(또는 GitLab 등)도 사용하여서 코드를 관리하고 있음
        1. 코드를 아무리 잘 짜도 코드를 공유하는데 어려움을 겪으면 실무에서 일하기 힘듦
    1. 기타
        1. 개발자 뿐만 아니라 디자이너나 기획 직군도 사용하면 유용 (최종, 진짜 최종, 최종_final ...)
1. Git Lifecyle
    1. ![lifecyle](./lifecycle.png)
        1. 출처: https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%EC%88%98%EC%A0%95%ED%95%98%EA%B3%A0-%EC%A0%80%EC%9E%A5%EC%86%8C%EC%97%90-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0
    1. Untracked
        1. Git과 아무 상관이 없는 상태
        1. 따라서 Git이 대상 파일을 관리하지 못함
        1. 최초 `add`를 해줘야 Git의 관리 대상이 됨
        1. Git이 관리하는 파일을 삭제하면 Untracked가 됨
    1. Unmodified
        1. Staged 상태에서 `commit`을 하면 Unmodified가 됨
        1. 코드 저장이 완료된 상태
    1. Modified
        1. Unmofieid 상태인 파일을 수정하면 Modified가 됨
        1. Git으로 관리되고 있던 코드를 수정하는 경우
        1. `commit` 할 수 없음. `commit` 하려면 Staged 상태가 되야함
    1. Staged
        1. Modified 상태인 파일을 `add` 하면 Staged가 됨
        1. 이제 코드를 저장해도 좋다는 상태

### Setting
1. 계정 연결 (https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EC%B5%9C%EC%B4%88-%EC%84%A4%EC%A0%95)
    1. ```
       $ git config --global user.name "Country"
       $ git config --global user.email hnaras@naver.com
       ```
1. alias
    1. ```
       $ git config --global alias.co checkout
       $ git config --global alias.br branch
       $ git config --global alias.ci commit
       $ git config --global alias.st status 
       $ git config --global alias.lg`=`log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all
       ```
    1. alias 및 현재 Git 설정 상태 보기: `git config --list`
    1. 참고: [Git Alias](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-Git-Alias)

### GitHub에 코드 올리기
1. [GitHub](https://github.com/) login
1. repository 생성
    1. ```
       echo "Country와 함께하는 Git 교실" >> README.md
       git init
       git add README.md
       git commit -m "first commit"
       git remote add origin https://github.com/HwangNara/git-exer.git
       git push -u origin master
       ``` 

### GitHub에서 코드 받기
1. 실무에서 일하면서 새로운 repository를 만들어서 올리는 것보다 이미 다른 사람이 만든 것을 clone 하는 경우가 더 많다.
1. https://github.com/HwangNara/git-class
   ```
   $ cd ~
   $ git clone https://github.com/HwangNara/git-class
   $ cd git-class
   ```
1. 


## 기본

### status (st)
1. 현재 git 상태를 보여줌.

### add
1. 파일을 Git이 관리하는 상태로 만듦

### commit (ci)
1. -a
1. -m
1. -am
1. --amend

### branch (br)
1. Git 전략
    1. git flow

### checkout (co)
1. -b
1. TIP. 시간 여행 (hash값)

### pull

### push
1. --force, -f

### merge

### rebase
1. 장점
    1. 깔끔한 트리
    1. conflict 해결 (merge도 가능)
1. 단점
    1. 이미 공개 저장소에 Push 한 커밋을 Rebase 하지 마라
    1. 해당 커밋을 기반으로 작업을 했을 텐데 그 기반을 바꿔 버리는 것
1. --abort
1. --continue
1. --skip

### reset
1. --hard

### cherry-pick
- 다른 커밋을 가져옴

### tag

TIP
- alias
- log format
- gitcr 
- git push 후 복붙
- bracnh 최신화: br -D && co
