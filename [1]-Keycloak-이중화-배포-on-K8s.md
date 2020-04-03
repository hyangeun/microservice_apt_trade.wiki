### Table Of Contents
1. [설치 전 준비사항](#1-설치-전-준비사항)
2. [PaaSXpert Theme Docker Build](#2-PaaSXpert-Theme-Docker-Build)  
   2.1. [Custom Theme 생성](#21-Custom-Theme-생성)  
   2.2. [PaaSXpert Theme](#22-PaaSXpert-Theme)
3. [Keycloak 이중화 배포](#)

### 1. 설치 전 준비사항
본 문서는 설치 이전에 Galera(MariaDB)가 설치 되어 있어야한다.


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


