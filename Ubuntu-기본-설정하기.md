설치된 Ubuntu에 사용 편의를 위해 필요한 설정을 합니다.

# 키보드 선택하기

한글 키보드를 자신이 선호하는 것으로 변경합니다.
* 변경 전: 한국어(101/104키 호환) ko
* 변경 후: 한국어(Hangul) 한

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/001.png)

# 업데이트하기

apt-get update와 upgrade를 합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/002.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/003.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/004.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/005.png)


# 컴파일러 설치하기

* 참고 자료: [InstallingCompilers](https://help.ubuntu.com/community/InstallingCompilers)

실습을 할 때는 형태소 분석을 위해 mecab-ko를 사용합니다. mecab-ko는 소스 파일을 컴파일해야 하기 때문에 컴파일에 필요한 개발 도구를 설치합니다.
build-essential을 설치합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/010.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/011.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/012.png)

설치된 gcc의 버전을 확인합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/013.png)

설치된 make의 버전을 확인합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/014.png)

# autotools, autoconf 설치하기

* 참고 자료: [installing autotools, autoconf](https://askubuntu.com/questions/430706/installing-autotools-autoconf/638558)

mecab-ko-dic을 설치할 때 autotools, autoconf가 필요합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/015.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/016.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/017.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/018.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/019.png)

# git 설치하기

실습할 소스코드는 GitHub에 관리되고 있습니다. 
zip 파일 형태로 다운로드 받을 수 있고 git으로 clone 받을 수도 있습니다.
git을 사용하는 것을 선호하는 분들은 다음과 같이 git을 설치합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/020.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/021.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/022.png)

git을 사용할 사용자의 이메일 계정과 이름을 설정합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-configuration/023.png)

