### 
### error 및 주의
* jdk 설치 및 환경 변수 설정
* sdk, sdk build tool 설치 및 환경 변수 설정
* device 인식을 위한 adb용 usb 드라이버 설치
* [error] Exception in thread "main" javax.net.ssl.SSLHandshakeException
  * android/gradle/wrapper/gradle-wrapper.properties => distributionUrl=https~ 에서 http~로 변경
  * 
* [error] “Could not get BatchedBridge, make sure your bundle is packaged properly” on start of app
  * C:\Users\USERNAME\AppData\Local\Android\sdk\platform-tools => $ adb reverse tcp:8081 tcp:8081
  * [link](http://stackoverflow.com/questions/38870710/error-could-not-get-batchedbridge-make-sure-your-bundle-is-packaged-properly)



