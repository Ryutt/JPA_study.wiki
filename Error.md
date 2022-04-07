# error: unmappable character (0xED) for encoding x windows 949
- 다음 오류 발생시 
- `build.gradle` 파일에 다음을 추가해주어야함.
```
compileJava.options.encoding = 'UTF-8'
compileTestJava.options.encoding = 'UTF-8'
```

error: unmappable character (0xED) for encoding x-windows-949
error: unmappable character (0xEC) for encoding x-windows-949
등등 해당 오류들은 인코딩의 오류임. 
intellij 의 경우, `settings -> file encoding` 에서 설정을 수정할 수도있음.