<html>
<head>
  <title>Evernote Export</title>
  <basefont face="メイリオ" size="2" />
  <meta http-equiv="Content-Type" content="text/html;charset=utf-8" />
  <meta name="exporter-version" content="Evernote Windows/308816 (ja-JP, DDL); Windows/10.0.0 (Win64);"/>
  <style>
    body, td {
      font-family: メイリオ;
      font-size: 10pt;
    }
  </style>
</head>
<body>
<a name="450"/>

<div>
<span><div><div><span style="font-weight: bold;">Android</span></div><hr/><div><br/></div><ol><li><div>ADB Shell 설치</div></li></ol><div>         <a href="http://adbshell.com/downloads" style="font-size: 13.3333px; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; color: rgb(0, 43, 173); font-family: Verdana, &quot;Signika Negative&quot;, Geneva, sans-serif; font-variant-caps: normal; font-variant-ligatures: normal;">http://adbshell.com/downloads</a></div><div><br/></div><ol start="2"><li><div>Device 연결</div></li></ol><div><br/></div><ol start="3"><li><div>adb shell 설치 폴더로 이동</div></li></ol><div style="box-sizing: border-box; padding: 8px; font-family: Monaco, Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 12px; color: rgb(51, 51, 51); border-radius: 4px; background-color: rgb(251, 250, 248); border: 1px solid rgba(0, 0, 0, 0.15);-en-codeblock:true;"><div>cd C:\Users</div></div><div><br/></div><div><span style="font-weight: bold;">    CPU</span>    </div><hr/><div><br/></div><ul><li><div>아래 명령어 입력(실행창에 아무 반응없음..)</div></li></ul><div style="box-sizing: border-box; padding: 8px; font-family: Monaco, Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 12px; color: rgb(51, 51, 51); border-radius: 4px; background-color: rgb(251, 250, 248); border: 1px solid rgba(0, 0, 0, 0.15);-en-codeblock:true;"><div>adb shell top -m 5 &gt;&gt; cpu.log</div></div><div><br/></div><ul><li><div>Ctrl+C 누르면 측정 종료</div></li></ul><div><br/></div><ul><li><div>설치 폴더에 cpu.log파일 생성</div></li></ul><div><br/></div><ul><li><div>파일 확인</div></li></ul><div>    <img src="CPUMemory_files/1579506059593.jpg" type="image/jpeg" data-filename="1579506059593.jpg"/></div><div><br/></div><div><br/></div><div><span style="font-weight: bold;">    Memory</span></div><hr/><div><br/></div><ul><li><div>아래 명령어 입력</div></li></ul><div style="box-sizing: border-box; padding: 8px; font-family: Monaco, Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 12px; color: rgb(51, 51, 51); border-radius: 4px; background-color: rgb(251, 250, 248); border: 1px solid rgba(0, 0, 0, 0.15);-en-codeblock:true;"><div>adb shell memdisplay() { while [ : ]; do sleep 5; dumpsys meminfo jp.naver.line.android echo &quot;&quot;; done; } ; memdisplay &gt;&gt; mem.log</div></div><div><br/></div><ul><li><div>Ctrl+C 누르면 측정 종료</div></li></ul><div><br/></div><ul><li><div>설치 폴더에 mem.log파일 생성</div></li></ul><div><br/></div><ul><li><div>파일 확인</div></li></ul><div>    <img src="CPUMemory_files/1579506423538.jpg" type="image/jpeg" data-filename="1579506423538.jpg"/></div><div><br/></div><ul><li><div>Memory leak이 발생한 경우 Native 또는 Dalvik의 Heap Alloc이 계속 증가</div></li></ul><div><br/></div><div><br/></div><div><span style="font-weight: bold;">iOS</span></div><hr/><div><br/></div><div>&gt; 해 본적 없음... 참고만</div><div><br/></div><ul><li><div>IOS - Xcode &gt; Instruments 실행</div></li><li><div>Iphone 연결 &gt; 연결된 Phone 선택 &gt; All Process </div></li><li><div>Templete은 Activity monitor, allocations, leaks, energy log 등 확인하고자 하는 데이터에 맞게 실행</div></li></ul><div><br/></div><div><br/></div><div><br/></div></div><div><br/></div></span>
</div></body></html>
