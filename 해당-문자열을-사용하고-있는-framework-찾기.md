 Deprecated API Usage - App updates that use UIWebView -> WMWebview 대응으로 어떤 framework에서 UIWebView를 사용하는지 출력.

1. cmd 에서 빌드된 .app 내부에서 해당 script를 실행한다.

$앱이름.app %

for framework in Frameworks/*.framework; do
    fname=$(basename $framework .framework)
    echo $fname
    nm $framework/$fname | grep UIWeb
done


2. 해당 프로젝트 디렉토리에서 아래의 명령어를 실행한다.

grep -r "UIWebView" .


참고 https://www.youtube.com/watch?v=NJpwx9i042E