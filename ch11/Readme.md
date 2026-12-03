## Nginx
- [nginx download](https://nginx.org/download/nginx-1.31.10.zip)
- 설치 과정
  - 압축풀기
  ```
  cd nginx-1.31.10
  start nginx

  tasklist /fi "imagename eq nginx.exe"

  nginx -s stop	fast shutdown
  nginx -s quit	graceful shutdown
  nginx -s reload	changing configuration, starting new worker processes with a new configuration
  nginx -s reopen	re-opening log files
  ```
  
<img width="1199" height="178" alt="image" src="https://github.com/user-attachments/assets/556f9508-ad33-4e20-a63f-31479c4de482" />
