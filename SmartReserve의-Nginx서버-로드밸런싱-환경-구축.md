# 먼저 로드밸런싱을 알아보자

## 로드밸런싱이란
![image](https://github.com/user-attachments/assets/5eaf66b3-dd56-4308-87ce-8c72ea8cde34) <br>
인터넷에 검색해보면 위와 같이 설명을 많이 해주는데요.<br>
로드밸런싱이 무엇인지는 이제 알았으니,

## 왜 로드밸런싱이 필요할까?
로드밸런싱을 사용하는데는 여러가지 장점이 있는데
1. 성능 향상 <br>
   하나의 서버가 모든 요청을 처리하면 부하가 높아져 응답 속도가 느려질 수 있는데 이는 사용자 경험을 현저히 떨어뜨린다. 하지만 이 요청을 여러 서버에 분산하면 각 서버가 처리해야 할 작업량이 줄어들어 성능이 향상된다.<br>
2. 고가용성 및 장애 대응 <br>
한 서버가 다운되더라도 다른 서버가 요청을 처리하므로, 서비스가 중단되지 않는다<br>
3. 확장성 <br>
트래픽이 증가하면 서버를 추가하여 쉽게 대응이 가능하다.<br>
4. 안정성 <br>
요청을 균등하게 분배하거나, `특정 규칙`에 따라 서버에 전달함으로써 시스템 과부하를 방지한다.<br>
<br><br>
로드밸런싱에는 `특정 규칙` 이란 것이 있는데, 이를 로드밸런싱 알고리즘이라고 부른다.

## 로드밸런싱 알고리즘은 무엇이 있을까?
1. 라운드 로빈(Round Robin) <br>
라운드 로빈 알고리즘은 요청을 순차적으로 서버에 분배한다.<br>
예) A -> 8080서버, B -> 8081서버, C -> 8080서버, D -> 8081서버
![image](https://github.com/user-attachments/assets/d2ac18e6-6572-4a20-b8e7-144e3a0a8ac9)
<br>
2. 최소 연결(Minimum Connections) <br>
현재 연결된 사용자가 가장 적은 서버로 요청을 분배한다.<br>
<br>
3. IP 해시 (IP Hash) <br>
요청자의 IP주소를 해싱하여 특정 서버에 고정한다.<br>
   - 이는 클라이언트가 항상 같은 서버로 연결되도록 보장된다.<br>
<br>
4. 가중치 기반(Weighted Round Robin) <br>
서버 성능에 따라 가중치를 부여하고, 성능이 높은 서버에 더 많은 요청을 할당한다.<br>
<br>
5. Sticky Session <br>
사용자의 요청을 항상 같은 서버로 보내는 방식 (세션 유지가 필요할 때 사용)<br>
<br>
SmartReserve의 백엔드 서버는 세션 클러스터링 또는 JWT 같은 기술을 사용하지 않았기 때문에 특정 서버를 고정해 주어야 하는데,<br>
Nginx에서 sticky session을 사용하기 위해서는 nginx-sticky-module 이라는 외부 모듈을 사용해야합니다. <br>
하지만 외부 모듈을 사용하기보다 IP Hash 알고리즘을 사용하여도 괜찮다고 판단했다. (사용자가 중간에 IP가 바뀔일이 얼마나 있을까? 있기는 할까?)

## Nginx 설정
1. SmartReserve는 AWS의 EC2 클라우드 컴퓨팅 서비스를 사용중이기 때문에 EC2 ubuntu 서버에 접속해주도록 합니다.
2. ec2의 nginx가 설치되어있는 폴더로 이동해줍니다.<br>
![image](https://github.com/user-attachments/assets/c740e562-396e-4ccc-9015-d12e66d2ad6c)
3. Nginx 설정 <br>
SmartReserve는 /etc/nginx/sites-available/default에 라우팅 설정을 해주었습니다.<br>
sudo nano /etc/nginx/sites-available/default 명령어를 통해 파일 편집기를 열어줍니다.<br>
이후 upstream 설정을 해줍니다.
```
upstream backend_api {
        ip_hash; 
        server localhost:8080 max_fails=5 fail_timeout=30s;
        server localhost:8081 max_fails=5 fail_timeout=30s;
}
    WAS의 갯수만큼 추가해줘야함.
```
max_fails : 요청을 5번 실패할 경우 해당 서버에 30초(fail_timeout) 동안 요청을 하지 않습니다. 라는 설정도 같이 해줍니다.
![image](https://github.com/user-attachments/assets/41acec3c-51d1-4134-b663-eb636c49850a)
(설정한 모습)<br>
다음은 nginx의 프록시 설정을 변경 해주어야 합니다.<br>
저희 nginx 서버는 `/api/` 로 들어오는 요청을 받아 백엔드 서버로 전달하고, 백엔드 서버의 응답을 클라이언트에게 반환합니다. 이를 리버스 프록시라고 합니다.<br>
따라서 location /api/ 블록에 작성을 해주도록 합시다.
```
location /api/ {
       proxy_pass http://backend_api;  # 백엔드 서버로 프록시
       proxy_set_header Host $host;
       proxy_set_header X-Real-IP $remote_addr;
       rewrite ^/api/(.*)$ /$1 break;
}
```

한줄한줄 설명을 해드리면.
### ``` location /api/ {...}```
이 블록은 ```/api/```로 시작하는 요청에 대해 특정 동작을 의미하는 블록입니다.

### ``` proxy_pass http://backend_api;```
```/api/```로 시작하는 요청을 ```http://backend_api```라는 위에서 설정해준 upstream 그룹으로 전달합니다.

### ```proxy_set_header Host $host;```
- 백엔드 서버로 프록시할 때, 요청의 Host 헤더를 $host로 설정하는데 $host는 도메인이름으로 치환됩니다, (smartreserve.store)
- 해당 설정이 없을 경우 프록시 요청 시 Host 헤더에 백엔드 서버의 IP 또는 도메인이 들어갈 수 있기 때문에, 클라이언트가 요청한 원래 도메인 정보를 유지하기 위해 설정합니다.

### ``` proxy_set_header X-Real-IP $remote_addr; ```
- 백엔드 서버에 전달할 요청 헤더에 ```X-Real-IP```를 추가하며 요청을 보낸 클라이언트의 실제 IP를 설정해줍니다. ($remote_addr)
- 이는 백엔드 서버에서 요청을 보낸 사용자의 실제 IP 확인이 필요할 경우 유용한 설정입니다.

### ```rewrite ^/api/(.*)$ /$1 break;```
- 요청 URL에서 ```/api/```를 제거하고 백엔드 서버로 전달합니다.
- 클라이언트가 ```/api/test```로 요청할 경우, 백엔드 서버에 ```/test```로 치환하여 요청합니다. 이는 was의 context path에 맞게 설정해주어야 합니다

## 로드밸런싱 적용 검증
로드밸런싱 환경을 구축했으니 적용이 잘 됐는지 확인해 봐야겠죠<br>
백엔드 서버에 ResponseEntity 포맷팅 AOP에 응답을 보내주는 서버의 port를 헤더에 담아서 보내줍니다.
![image](https://github.com/user-attachments/assets/e8cd0086-e175-4fa1-b364-c545f04d134e)<br>
이제 API 요청을 보내는 네트워크를 확인해보면 아래와 같이 헤더에 응답 서버의 포트를 확인할 수 있습니다.
![8081 적용 사진](https://github.com/user-attachments/assets/b8e41ca7-daa0-4ece-afc5-3d180c00ef23)<br>
다른 API 요청이 8081 서버 요청이 잘 유지되는지 확인<br>
![8081 유지 사진](https://github.com/user-attachments/assets/f91f8b3f-9ded-41a9-9609-752a0b9b6c22)
<br><br>
이제 다른 IP로 8081이 아닌 다른 서버로도 요청이 되는지 확인해보면
![다른 IP 8080 요청](https://github.com/user-attachments/assets/7a4c5b6f-c055-4117-8898-0c72f2fe3db4)
<br>
로드밸런싱이 잘 적용되는걸로 확인이 됩니다.
