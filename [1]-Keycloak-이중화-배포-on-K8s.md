### Table Of Contents
1. [설치 전 준비사항](#1-설치-전-준비사항)
2. [PaaSXpert Theme Docker Build](#2-PaaSXpert-Theme-Docker-Build)  
   2.1. [Custom Theme 생성](#21-Custom-Theme-생성)  
   2.2. [PaaSXpert Theme](#22-PaaSXpert-Theme)  
3. [Keycloak 설치 with Helm](#3-Keycloak-설치-with-Helm)   
   3.1. [Keycloak 배포](#31-keycloak-배포)

### 1. 설치 전 준비사항
본 문서는 설치 이전에 Galera(MariaDB)가 설치 되어 있어야하며, keyclaok 데이터가 저장 될 database가 준비되어 있어야한다.
Keycloak은 Helm을 통해 설치한다.

### 2. PaaSXpert Theme Docker Build

#### 2.1. Custom Theme 생성
Keycloak Theme [Github](#https://github.com/keycloak/keycloak/tree/master/themes/src/main/resources/theme) 을 참고하여 directory를 생성합니다. 
directory 생성 규칙
- [theme명]/[적용될 화면]/resources/css/   : 적용될 화면의 css 파일
- [theme명]/[적용될 화면]/resources/img/   : 적용도리 화면의 img 파일
- [theme명]/[적용될 화면]/theme.properties : class명 및 message 정의 properties
- [theme명]/[적용될 화면]/{파일명}.ftl       : keycloak theme 중 수정할 화면의 .ftl 파일
```
$ mkdir -p paasxpert/login/resources/css
$ mkdir -p paasxpert/login/resources/img
$ touch paasxpert/login/theme.properties
```

#### 2.2 PaaSXpert Theme
해당 파일은 미리 만든 PaaSXpert Theme 파일 및 Dockerfile을 가지고 있다.

```
$ git clone https://github.com/hyangeun/paasxpert-keycloak-theme.git
```

Docker Build
```
$ vi Dockerfile

FROM busybox
COPY paasxpert /paasxpert
```
도커 빌드 후 레지스트리에 push한다.
```
$ docker build -t {registry ip}:{port}/paasxpert:v0.1 .
$ docker images
$ docker push {registry ip}:{port}/paasxpert:v0.1
```
레지스트리에 push 되었는지 확인
```
$ curl -i -u {username}:{password} https://{registry ip}:{port}/v2/_catalog 
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Docker-Distribution-Api-Version: registry/2.0
X-Content-Type-Options: nosniff
Date: Mon, 24 Feb 2020 08:36:26 GMT
Content-Length: 29

{"repositories":["paasxpert"]}
```

### 3. Keycloak 설치 with Helm
#### 3.1. Keycloak 배포
values.yaml 생성
```
keycloak:
  ## Additional init containers, e. g. for providing custom themes
  extraInitContainers: |
    - name: theme-provider
      image: {registry ip}:{port}/paasxpert:v0.1
      imagePullPolicy: IfNotPresent
      command:
        - sh
      args:
        - -c
        - |
          echo "Copying theme..."
          cp -R /paasxpert/* /theme
      volumeMounts:
        - name: theme
          mountPath: /theme

  extraVolumeMounts: |
    - name: theme
      mountPath: /opt/jboss/keycloak/themes/paasxpert

  extraVolumes: |
    - name: theme
      emptyDir: {}
```
Helm repo 등록
```
$ helm repo add codecentric https://codecentric.github.io/helm-charts
$ hlem search
...
NAME                	CHART VERSION	APP VERSION	DESCRIPTION
codecentric/keycloak	7.0.0        	8.0.1      	Open Source Identity and Access Management For Modern App...
```
Helm 배포
```
$ helm install --name keycloak  -f values.yaml \
  --set keycloak.image.tag=8.0.1 \
  --set keycloak.replicas=2 \
  --set keycloak.service.type=NodePort \
  --set keycloak.service.nodePort=31379 \
  --set keycloak.service.port=8080 \
  --set keycloak.username=admin \
  --set keycloak.password=admin \
  --set keycloak.persistence.dbVendor=mariadb \
  --set keycloak.persistence.dbName=keycloak \
  --set keycloak.persistence.dbHost=10.43.24.124 \
  --set keycloak.persistence.dbPort=3306 \
  --set keycloak.persistence.dbUser=keycloak \
  --set keycloak.persistence.dbPassword=keycloak \
  codecentric/keycloak
```
확인
```
$ kubectl get statefulset
$ kubectl get pod -o wide    
...
NAME                                    READY   STATUS    RESTARTS   AGE     IP            NODE    NOMINATED NODE   READINESS GATES
paasxpert-k8s-portal-6c76d65867-28mkc   1/1     Running   0          15h     10.42.3.77    k8sw3   <none>           <none>
paasxpert-test-6455fcdbc7-xsx5b         1/1     Running   0          2d23h   10.42.5.76    k8sw1   <none>           <none>
```
설치가 성공적으로 완료가 되면 접속합니다. 
```
$ kubectl get svc
...
NAME                                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                       AGE
keycloak-headless                    ClusterIP   None            <none>        80/TCP,8443/TCP,7600/TCP      35d
keycloak-http                        NodePort    10.43.83.127    <none>        80:32036/TCP,8443:31925/TCP   35d
```
http://{node ip}:32036
