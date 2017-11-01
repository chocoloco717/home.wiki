- App 등록 시, App Preview 동영상 생성
    - iPhone5나 iPhone6Pluse의 해상도만 기기를 이용하여 캡쳐가 가능하다. 그래서 아무 기기로 동영상 파일을 생성하고 터미널에 ffmpeg -i input.mp4 -acodec copy -crf 12 -vf scale=1080:1920,setsar=1:1 output.mp4 입력하면 앱 프리뷰 사이즈에 맞게 파일을 생성할 수 있다.
        > Turns out that ffmpeg tries to be smart about aspect ratio, so that the actual size is 1079x1920 with an aspect ratio of 2000:2001.

        > setsar=1:1 forces an aspect ratio of 1:1 and hence, the right resolution
-crf 12 as desired quality roughly results in the same file size as the original file created by iMovie, so it should be a safe bet bit rate-wise 