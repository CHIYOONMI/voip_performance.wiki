**Android**
---

1. ADB Shell 설치  
   http://adbshell.com/downloads

2. Device 연결

3. adb shell 설치 폴더로 이동  

    **CPU**
    ---

- 아래 명령어 입력(실행창에 아무 반응없음..)
~~~
adb shell top -m 5 >> cpu.log
~~~
- Ctrl+C 누르면 측정 종료  
- 설치 폴더에 cpu.log파일 생성  
- 파일 확인  


    **Memory**
    ---
- 아래 명령어 입력
~~~
adb shell memdisplay() { while [ : ]; do sleep 5; dumpsys meminfo jp.naver.line.android echo ""; done; } ; memdisplay >> mem.log
~~~
- Ctrl+C 누르면 측정 종료  
- 설치 폴더에 mem.log파일 생성  
- 파일 확인  













    
