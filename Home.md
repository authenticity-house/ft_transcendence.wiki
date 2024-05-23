<div align="center">
   <img width="400" alt="logo" src="https://github.com/authenticity-house/ft_transcendence/blob/main/FE/public/image/logo.svg">
   <h1>🏓 온라인 PONG 게임 서비스</h1>
<p>
  프로젝트 간단 요약 <br>
  게임 실제로 동작하는 gif 추가하기!
</p>

<br>

[![Dev Log][dev_log_img]][dev_log_url]
[![WebSocket Protocol][websocket_img]][websocket_url]
[![Product Backlog][product_backlog_img]][product_backlog_url]
[![Wiki][repo_wiki_img]][repo_wiki_url]
</div>

<br>

## ⚒️  기술 스택 

| 분류 | 기술 |
| ---- | ---- |
| 프론트엔드 | ![JavaScript][js-url] ![Bootstrap][bootstrap-url] ![Three.js][threejs-url] |
| 백엔드 / 게임 | ![Python][python-url] ![Django][django-url] ![PostgreSQL][postgres-url] |
| 배포 | ![Docker][docker-url] ![Nginx][nginx-url] |
| 협업 도구 | ![GitHub][github-url] ![Discord][discord-url] ![Notion][notion-url] |
| 디자인 | ![Figma][figma-url] |

<br>

## 역할 분담 (ver1)

### 프론트엔드

| 역할       | 프론트엔드                   | 백엔드                        | 게임                     |
|------------|--------------------------|-----------------------------|-------------------------|
| 종석       | <li>사용자 대시보드 모달 UI 및 API 연결 <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(통계 탭 제외, Bootstrap 활용)</li> <li>3D 게임 그래픽 및 애니메이션 구현 <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Three.js 활용)</li> <li>로컬 게임 웹소켓 연결 및 통신</li> <li>게임 계산 로직, 파워업</li> | - | <li>게임 계산 로직</li><li>파워업</li> |
| 지현       | <li>피그마 디자인</li> <li>회원가입/로그인 관련 UI 및 API 연결</li><li>게임 설정 UI 및 API 연결</li> <li>온라인 대기실 웹소켓 연결 및 통신</li> <li>온라인 게임 웹소켓 연결 및 통신</li> <li>웹소켓 관리 리팩토링</li> | <li>42 OAuth 로그인</li> <li>유저 정보 변경 API 구현</li> | - |
| 정론       | <li>피그마 디자인</li> <li>플레이/매치 모드 UI 구현</li> <li>토너먼트 대진표, 게임 결과 UI 및 데이터 반영</li><li>관련 그래프 통계 구현</li><li>온라인 메인화면/대기실 UI 구현</li> <li>히스토리 관리</li> | - | - |

### 백엔드

| 역할       | 배포          |백엔드                        | 게임                     | 
|------------|--------------|-----------------------------|-------------------------|
| 원석       | <li>Docker 세팅</li> <li>Nginx 설정</li> | <li>회원가입 시 이메일 인증</li> <li>로그인/로그아웃 API 구현</li> <li>대기실 웹소켓 통신 및 API 구현</li> <li>대기실 웹소켓 규약 정의</li> | <li>웹소켓 통신</li> <li>온라인 1vs1, 토너먼트 설계</li> <li>온라인 웹소켓 규약 정의</li> <li>파워업</li> |
| 정민       | <li>백엔드 라우팅 규칙 작성</li> <li>HTTPS/WSS 적용</li> | <li> DB 설계</li> <li>회원가입, 로그인/로그아웃 API 구현</li> <li> 친구 관련, 게임 기록 및 통계 API 구현</li> <li>레이팅 적용</li> | <li>로컬 1vs1, 토너먼트 설계</li> <li>로컬 웹소켓 규약 정의</li> <li>통계 데이터 수집</li> |

## 역할 분담 (ver2)
<table>
    <thead>
        <tr>
            <th>역할</th>
            <th>프론트엔드</th>
            <th>백엔드</th>
            <th>게임</th>
            <th>배포</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>종석</td>
            <td>
                <ul>
                    <li>사용자 대시보드 모달 UI 및 API 연결<br>(통계 탭 제외, Bootstrap 활용)</li>
                    <li>3D 게임 그래픽 및 애니메이션 구현<br>(Three.js 활용)</li>
                    <li>로컬 게임 웹소켓 연결 및 통신</li>
                    <li>게임 계산 로직, 파워업</li>
                </ul>
            </td>
            <td>-</td>
            <td>
                <ul>
                    <li>게임 계산 로직</li>
                    <li>파워업</li>
                </ul>
            </td>
            <td>-</td>
        </tr>
        <tr>
            <td>지현</td>
            <td>
                <ul>
                    <li>피그마 디자인</li>
                    <li>회원가입/로그인 관련 UI 및 API 연결</li>
                    <li>게임 설정 UI 및 API 연결</li>
                    <li>온라인 대기실 웹소켓 연결 및 통신</li>
                    <li>온라인 게임 웹소켓 연결 및 통신</li>
                    <li>웹소켓 관리 리팩토링</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>42 OAuth 로그인</li>
                    <li>유저 정보 변경 API 구현</li>
                </ul>
            </td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>정론</td>
            <td>
                <ul>
                    <li>피그마 디자인</li>
                    <li>플레이, 매치 모드 구현</li>
                    <li>토너먼트 대진표, 게임 결과 UI 및 데이터 반영</li>
                    <li>관련 그래프 통계 구현</li>
                    <li>온라인 메인화면/대기실 UI 구현</li>
                    <li>히스토리 관리</li>
                </ul>
            </td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>원석</td>
            <td>-</td>
            <td>
                <ul>
                    <li>회원가입 시 이메일 인증</li>
                    <li>로그인/로그아웃 API 구현</li>
                    <li>대기실 웹소켓 통신 및 API 구현</li>
                    <li>대기실 웹소켓 규약 정의</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>웹소켓 통신</li>
                    <li>온라인 1vs1, 토너먼트 설계</li>
                    <li>온라인 웹소켓 규약 정의</li>
                    <li>파워업</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>Docker 세팅</li>
                    <li>Nginx 설정</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>정민</td>
            <td>-</td>
            <td>
                <ul>
                    <li>DB 설계</li>
                    <li>회원가입, 로그인/로그아웃 API 구현</li>
                    <li>친구 관련, 게임 기록 및 통계 API 구현</li>
                    <li>레이팅 적용</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>로컬 1vs1, 토너먼트 설계</li>
                    <li>로컬 웹소켓 규약 정의</li>
                    <li>통계 데이터 수집</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>백엔드 라우팅 규칙 작성</li>
                    <li>HTTPS/WSS 적용</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>



## 주요 기능

### 게임 조작법

<img width="800" alt="image" src="https://github.com/authenticity-house/ft_transcendence/assets/44529556/cd319064-1eb3-4f91-b01b-23b3ebe125e0">

### 온라인 게임 대기실 생성

| 게임 기본 설정 | 커스텀 설정 |
| --- | --- |
| <img width="800" alt="image" src="https://github.com/authenticity-house/ft_transcendence/assets/44529556/39014f4a-ade5-4571-b686-f4dd0884d233"> | <img width="800" alt="image" src="https://github.com/authenticity-house/ft_transcendence/assets/44529556/ed11dbf4-42a4-47f9-93a5-1c8e88cc0ef7"> |


### 온라인 게임 대기실 참가

<img width="800" alt="Screen Shot 2024-05-18 at 10 04 42 PM" src="https://github.com/authenticity-house/ft_transcendence/assets/44529556/4d65b2fc-1229-43c2-b26d-cad15000498c">

### 사용자 대시보드

> 내 정보, 경기 기록, 유저 검색, 내 친구

https://github.com/authenticity-house/ft_transcendence/assets/44529556/30432738-f033-4840-8bfa-e79002be6e6b

> 통계 및 경기기록 상세

<table>
  <tr>
    <th>통계</th>
    <th>경기 기록 상세</th>
  </tr>
  <tr>
    <td><img width="1000" alt="통계_페이지" src="https://github.com/authenticity-house/ft_transcendence/assets/44529556/bc5fc0c4-ecb6-4603-8828-91e746b90490"></td>
    <td style="text-align: center;"><img width="300" alt="경기_기록_상세_페이지" src="https://github.com/authenticity-house/ft_transcendence/assets/44529556/720e4ddd-8c60-409e-ba0b-68345bfa9727"></td>
  </tr>
</table>

## 👥  팀원 소개
|<img src="https://github.com/irenee-14.png" width="100">|<img src="https://github.com/dbwhdtjr0457.png" width=100>|<img src="https://github.com/JeongRon.png" width=100>|<img src="https://github.com/wonyangs.png" width=100>|<img src="https://github.com/mingxoxo.png" width="100">|
|:--:|:--:|:--:|:--:|:--:|
|[jihylim 임지현](https://github.com/irenee-14)|[joyoo 유종석](https://github.com/dbwhdtjr0457)|[jeongrol 이정론](https://github.com/JeongRon)|[wonyang 양원석](https://github.com/wonyangs)|[jeongmin 이정민](https://github.com/mingxoxo)|
|FE / BE|FE / GAME|FE|BE / GAME|BE / GAME|


<!-- Links -->

[dev_log_img]: https://img.shields.io/badge/docs-dev_log-orange?style=for-the-badge&logo=notion
[dev_log_url]: https://lowly-crepe-78b.notion.site/c0ef8603079942ef9ce8dd9991bc1a7b?pvs=4

[websocket_img]: https://img.shields.io/badge/docs-websocket_protocol-lightblue?style=for-the-badge&logo=notion
[websocket_url]: https://lowly-crepe-78b.notion.site/c5f34b0c42814439895971d70eacadd2?pvs=4

[product_backlog_img]: https://img.shields.io/badge/docs-product_backlog-lightgreen?style=for-the-badge&logo=notion
[product_backlog_url]: https://lowly-crepe-78b.notion.site/a87400c0bb26410da5707e56be23d1a5?pvs=4

[repo_wiki_img]: https://img.shields.io/badge/docs-wiki_page-blue?style=for-the-badge&logo=github
[repo_wiki_url]: https://github.com/authenticity-house/ft_transcendence/wiki

[user_dashboard_video]: https://github.com/authenticity-house/ft_transcendence/assets/44529556/30432738-f033-4840-8bfa-e79002be6e6b

<!-- tech stack logo links -->

[js-url]: https://img.shields.io/badge/JavaScript-%23323330?style=flat-square&logo=JavaScript&logoColor=%23F7DF1E
[bootstrap-url]: https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=Bootstrap&logoColor=white
[threejs-url]: https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=Three.js&logoColor=white
[python-url]: https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white
[django-url]: https://img.shields.io/badge/Django-092E20?style=flat-square&logo=Django&logoColor=white
[postgres-url]: https://img.shields.io/badge/PostgreSQL-%23316192.svg?style=flat-square&logo=PostgreSQL&logoColor=white
[docker-url]: https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=Docker&logoColor=white
[nginx-url]: https://img.shields.io/badge/Nginx-014532?style=flat-square&logo=Nginx&logoColor=009639&
[github-url]: https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=GitHub&logoColor=white
[discord-url]: https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=Discord&logoColor=white
[notion-url]: https://img.shields.io/badge/Notion-000000?style=flat-square&logo=Notion
[figma-url]: https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=Figma&logoColor=ffffff
