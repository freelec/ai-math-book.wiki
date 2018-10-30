# 기본 유틸리티 설정

## homebrew 설치 및 설정

```console
foo@bar:~$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

이때 다음과 같은 에러가 발생할 수 있다.

```
fatal: cannot copy '/Library/Developer/CommandLineTools/usr/share/git-core/templates/hooks/fsmonitor-watchman.sample' to '/usr/local/Homebrew/.git/hooks/fsmonitor-watchman.sample': Permission denied
```

쓰기 권한이 없는 경우이므로 다음과 같이 소유권을 부여한다.

```
foo@bar:~$ sudo chown -R $(whoami) /usr/local/Homebrew
```


# 실습 소스코드 받기

git을 설치한다.

실습할 소스코드를 git clone으로 받는다.

```console
foo@bar:~$ git clone https://github.com/freelec/ai-math-book.git
```

혹은 git을 사용하는 대신 다음 페이지의 오른쪽 초록색 버튼으로 직접 다운로드를 받고 압축을 풀어도 된다.

* https://github.com/freelec/ai-math-book

![](https://github.com/freelec/ai-math-book/blob/master/images/source/001.png)

# python 환경 구성

# jupyter notebook 실행