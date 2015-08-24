# Building the extension (Linux) #
* _If you are not interested in re-building the extension and only want to use it, please skip forward to section Setup._
* Install the latest version of Oracle JDeveloper 12c.
* Clone the repository.
* Open "SQL Developer 4 keepalive.jws" with JDeveloper, upgrade its version if JDeveloper asks you to do so.
* Build the project with the pre-loaded profile "JAR-Deploy", confirming the default options.
* Launch the script "pack_extension.sh". The file keepalive.zip created by the script is the extension file that can be installed in SQLDeveloper.

# Setup #

* 파일을 다운로드 : keepalive.zip (available in this repository under [Releases](https://github.com/scristalli/SQL-Developer-4-keepalive/releases)).
* 이부분은 안했는데 잘된다. -> Make sure that you have writing permissions on the installation folder of SQL Developer. To aquire them, launch this command (edit the path if necessary): ```sudo chmod -R o+w /opt/sqldeveloper```.
* SQL Developer 를 실행한다..
* 도움말 -> 업데이트 확인 화면으로 이동.
* 아래 쪽에 보면 로컬파일에서 설치를 선택후에 다운로드 받은 keepalive.zip 파일을 선택한다..
* SQL Developer를 다시 시작해야한다.
* 다시 시작하고나면 메뉴바아래 쪽에 텍그(?) 이미지가 추가 되어있다. 마우스 오버 했을때 keepalive 타이틀이 보인다.
 여기에서 시간을 설정해주면 된다.

# Use #

* The extension won't start automatically; a click on the icon is required to start it.
* When the extension starts, the user has to input the desired timeout T in seconds. If by mistake the user does not insert a valid timeout (i.e. an integer greater than 59), T is set by default to 600.

* Every T seconds, the query ```SELECT SYSDATE FROM DUAL;``` is sent on every open connection, in order to prevent it from closing.

* To deactivate the keepalive extension, click the icon again.

# Notes #

* The extension has a log system, which informs the user about successful operations or errors that have occurred.
* <s>**WARNING** | When the extension writes its log, the focus is gained by the log window in SQL Developer, and this might interfere with the autocomplete functionality if the user is writing a query. However, the extension is thought to be used with medium timeout settings (e.g. T=600), and we think that one click every ten minutes to bring back the focus to the active document is acceptable.</s> **FIXED IN RELEASE 1.2**
* **WARNING** | Some user have experienced a problem after installing the extension: they lost edits (renamings and groups) they had made to their connections. This might happen to you also.