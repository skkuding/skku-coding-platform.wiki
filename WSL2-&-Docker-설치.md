## WSL2 설치
1. 해당 기능은 Windows 10 2004 이상 버전에서 사용 가능합니다. 윈도우 10 버전을 확인해주세요.
2. 시작 메뉴에 **'Windows 기능 켜기/끄기'** 를 검색해주세요.  
해당 결과를 찾을 수 없는 분들은 **'제어판 ⇒ 프로그램 및 기능 ⇒ 왼쪽에 Windows 기능 켜기/끄기'** 를 선택해주세요.

<img src="https://user-images.githubusercontent.com/19747913/149715328-3725a178-4f8c-4949-b5a4-88ded3f5eeed.png" width="600">

3. **'Linux용 Windows 하위 시스템'** 을 체크 표시 후 확인 버튼을 누르고, 컴퓨터를 재부팅해주세요.

<img src="https://user-images.githubusercontent.com/19747913/149715499-8bd7ecd1-8a27-4c0c-a068-7d67acd63778.png" width="400">

4. Microsoft Store에서 **Ubuntu** 를 검색하고 설치해주세요.

<img src="https://user-images.githubusercontent.com/19747913/149715598-dc6e0fb8-2ba3-4b9c-b44e-ff79488b6b94.png" width="600">

5. Powershell을 실행하고, `wsl -l -v` 명령어로 WSL 버전을 확인하세요.  
만약 `VERSION`이 1로 되어있다면, `wsl --set-version <이름> 2` 명령어로 WSL2를 적용해주세요.  
(아래 사진의 경우 `<이름>`은 `Ubuntu`, `Ubuntu-20.04` 등입니다)  
> 💡 윈도우에서 예쁜 터미널을 쓰고 싶다면,  
> Microsoft Store에서 Windows Terminal을 설치하세요!

<img src="https://user-images.githubusercontent.com/19747913/149715842-2081a9fc-9cfe-440f-8c15-c7133c9d7615.png" width="500">

## Docker 설치(Windows)
아래 링크에 해당 가이드가 있습니다. 이 글은 해당 내용을 참고하여 작성하였습니다.
https://docs.docker.com/desktop/windows/wsl/

1. 아래 링크에서 리눅스 커널 업데이트 패키지를 받아주세요.  
https://docs.microsoft.com/ko-kr/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package

2. 아래 링크에서 Docker Desktop for Windows를 다운로드 받아주세요.  
설치 과정에서 WSL 2 관련 추가 설치를 진행합니다.  
https://hub.docker.com/editions/community/docker-ce-desktop-windows/

3. 설치된 프로그램을 실행하고, **Settings=> General** 에서 **Use the WSL 2 based engine** 을 체크해주세요.

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7eea9a11-bb27-49d1-853a-f4939977e187/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220117%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220117T060649Z&X-Amz-Expires=86400&X-Amz-Signature=d05da6d6f32e6712273ac18a4ef1dd9ab0bac4c567fe3865ced0ffad3040a069&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject" width="800">

4. **Settings => Resources => WSL Integration** 에서 **distro(Ubuntu)** 를 체크해주세요.
5. 우측 하단의 **Apply & Restart** 를 클릭하세요.

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9237744a-6944-47bd-9bd4-b9a6f55fdb0f/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220117%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220117T060834Z&X-Amz-Expires=86400&X-Amz-Signature=a9518ddeec7c4cfe405781f06d0eb6247765d5c59a2973ab43a4433fd1f517e2&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject" width="800">