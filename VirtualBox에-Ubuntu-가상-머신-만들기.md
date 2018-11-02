# Ubuntu 가상 머신 만들기

VirtualBox에서 실행할 Ubuntu 가상 머신을 만듭니다.

## Ubuntu 이미지 파일 다운로드 받기

Ubuntu는 다음 경로에서 다운로드 받을 수 있습니다.

* 다운로드 URL: [Download Ubuntu Desktop](https://www.ubuntu.com/download/desktop)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/001.png)

Ubuntu 이미지 파일은 파일의 확장자가 'iso' 입니다.
다운로드 받은 이미지 파일은 VirtualBox에서 가상 머신을 구성한 후, 가상의 광학 드라이브에 삽입할 때 필요합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/002.png)

가상 머신을 만듭니다. 
* 이름: 임의의 이름
* 종류: Linux
* 버전: Ubuntu (자신의 PC에 맞는 비트 수)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/003.png)

메모리 크기는 자신의 PC의 사양에 맞춰 잡아주시면 됩니다. 
참고로 이 예는 메모리 16GB 노트북에서 4GB 만큼 가상 머신에게 할당하였습니다.
(1GB = 1024MB)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/004.png)

하드 디스크는 기본 설정으로 진행합니다. 
크기는 10GB로는 부족하니 뒤에서 늘려줍니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/005.png)

하드 디스크 파일 종료도 기본 설정으로 진행합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/006.png)

실습만 돌려볼 것이라 자주 사용하지 않으니 기본 설정인 동적 할당으로 진행합니다.
디스크가 용량이 충분하고 조금 더 빠른 속도를 원한다면 정적 할당으로 진행해도 무방합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/007.png)

가상 머신이 만들어졌습니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/008.png)

앞서 다운로드 받은 Ubuntu 설치 이미지 파일을 광학 드라이브에 삽입합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/009.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/010.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/011.png)

광학 드라이브에 Ubuntu 설치 이미지가 삽입되었습니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/012.png)

가상 머신을 시작합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/013.png)

## Ubuntu 설치하기

가상 머신에 Ubuntu 설치가 시작됩니다. 한국어로 언어를 설정합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/014.png)

키보드 레이아웃을 한국어로 설정합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/015.png)

이후는 기본 설정으로 진행합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/016.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/017.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/018.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/019.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/020.png)

사용자 이름과 컴퓨터 이름, 사용자 계정과 암호를 입력합니다.
이후는 기본 설정으로 진행합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/021.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/022.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/023.png)

설치가 완료되었습니다. 재부팅을 합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/024.png)

## Ubuntu 실행하기

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/025.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/026.png)

앞서 만든 계정을 선택합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/027.png)

비번을 입력하여 로그인합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/028.png)

초기 안내를 확인합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/029.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/030.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/031.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/032.png)

## 업데이트하기

업데이트합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/033.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/034.png)

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/035.png)

좌측 하단의 아이콘을 클릭하면 설치된 다양한 애플리케이션을 확인할 수 있습니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/036.png)

페이지를 넘겨 터미널을 찾아 실행합니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/037.png)

실행된 터미널로 추후 필요한 작업을 할 수 있습니다.

![](https://github.com/freelec/ai-math-book/blob/master/images/ubuntu-installation/038.png)