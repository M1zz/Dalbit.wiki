# Code Snippet이란?
Code snippets are templates that make it easier to enter repeating code patterns, such as loops or conditional-statements.

출처: [Visual Studio Code](https://code.visualstudio.com/docs/editor/userdefinedsnippets)

---

Code Convention에 따라 작성되었습니다.

각 MARK의 의도는 링크된 [Code Convention@Mark](https://github.com/M1zz/RelaxOn/wiki/Code-Convention#mark)를 참고해주세요.

# 적용방법
1. [CodeSnippets](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/moonjs0113/git/tree/main/CodeSnippets) 을 다운받고, 압축을 푼다.
<img width="287" alt="Code Snippets Source" src="https://user-images.githubusercontent.com/47404421/180822382-8a7db244-edcf-470e-8500-8c469ce9e8bd.png">

2. `/Users/{사용자이름}/Library/Developer/Xcode/UserData` 경로를 찾는다.

<img width="718" alt="Code UserData Path" src="https://user-images.githubusercontent.com/47404421/180822469-60af4706-7f8b-4a4a-8042-712de78aeaf3.png">

2-1. Mac 기본 터미널 기준
    `open /Users/{사용자이름}/Library/Developer/Xcode/UserData` 커맨드로 UserData 폴더를 열 수 있다.

3-1. CodeSnippets 폴더가 이미 있는 경우
 - 다운받은 CodeSnippets 폴더의 파일들을 기존 CodeSnippets 폴더 안에 넣는다.

3-2. CodeSnippets 폴더가 없는 경우
 - 압축을 푼 CodeSnippets 폴더를 그대로 넣는다.   

snippet 소스가 들어간 모습
<img width="430" alt="Finder" src="https://user-images.githubusercontent.com/47404421/180824900-409eb16f-5644-4ddf-a235-e03703e1bf58.png">

4. Xcode를 완전히 종료한 뒤 다시 실행한다.

Xcode 오른쪽 마우스(트릭패드-두 손가락 클릭) -> 종료

<img width="330" alt="Xcode Exit" src="https://user-images.githubusercontent.com/47404421/180822695-8908f3e3-c3f5-40e8-b403-0b99082e6028.png">

5. Xcode를 실행하여 Snippets이 적용되었는지 확인한다.

<img width="732" alt="Complete" src="https://user-images.githubusercontent.com/47404421/180823016-ce7ea426-cff0-4d35-a4bb-5d7a3b2e08d9.png">

# 사용법

Snippet의 Completion은 자동완성 키워드 이다.

각 Snippet의 Completion를 확인하고, 자유롭게 변경하여 사용한다.

<img width="493" alt="Completion" src="https://user-images.githubusercontent.com/47404421/180825559-3fee5179-3ab5-4f7a-8e71-3e4e1b61a8ed.png">

# Code Snippet Sample

## SwiftUI
```
// MARK: - State Properties

// MARK: - General Properties

// MARK: - Methods

// MARK: - ViewBuilder

// MARK: - Life Cycles
```

## OberverableObject Class
```
// MARK: - State Properties

// MARK: - Published Properties

// MARK: - General Properties

// MARK: - Methods

// MARK: - Life Cycles
```

## UIViewController
```
// MARK: - Properties

// MARK: - Methods

// MARK: - IBOutlets

// MARK: - IBActions

// MARK: - Delegates And DataSources

// MARK: - Life Cycles
```