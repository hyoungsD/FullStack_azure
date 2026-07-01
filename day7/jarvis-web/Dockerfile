# 1. 경량화된 Nginx Alpine 이미지를 기반으로 설정
FROM nginx:alpine

# 2. 로컬의 정적 파일(html, css 등)을 Nginx 웹 루트 디렉토리에 복사
COPY index.html /usr/share/nginx/html/
COPY *.css /usr/share/nginx/html/
COPY *.js /usr/share/nginx/html/

# 3. 컨테이너가 80번 포트로 수신 대기함을 명시
EXPOSE 80

# 4. Nginx 백그라운드 실행을 막고 포그라운드(foreground)에서 컨테이너 실행 유지
CMD ["nginx", "-g", "daemon off;"]
