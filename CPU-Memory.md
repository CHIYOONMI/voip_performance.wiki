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

![cpu](https://user-images.githubusercontent.com/59611024/73250934-4517b600-41fb-11ea-87cc-d7707b602526.jpg)

   **Memory**
   ---
- 아래 명령어 입력
~~~
adb shell memdisplay() { while [ : ]; do sleep 5; dumpsys meminfo jp.naver.line.android echo ""; done; } ; memdisplay >> mem.log
~~~
- Ctrl+C 누르면 측정 종료  
- 설치 폴더에 mem.log파일 생성  
- 파일 확인 
 
![memory](https://user-images.githubusercontent.com/59611024/73250935-4517b600-41fb-11ea-87b8-41461ad33f76.jpg)
- Memory leak이 발생한 경우 Native 또는 Dalvik의 Heap Alloc이 계속 증가




**iOS**
---

> 해 본적 없음... 참고만

- IOS - Xcode > Instruments 실행
- Iphone 연결 > 연결된 Phone 선택 > All Process 
- Templete은 Activity monitor, allocations, leaks, energy log 등 확인하고자 하는 데이터에 맞게 실행













    
