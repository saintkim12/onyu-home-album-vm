# album-vm

Immich 사진 서버를 실행하는 VM입니다 (Docker). 스택은 Portainer에서 git 기반으로 배포합니다.

## 실행 중인 스택

| 디렉터리 | 설명 |
|---|---|
| `immich` | Immich (server, machine-learning, redis, postgres) |
| `watchtower` | 컨테이너 이미지 자동 갱신 |
| `portainer-agent` | Portainer가 이 VM을 관리하는 에이전트. 실행 인스턴스는 `/opt/setup` 아래에 있고 수동으로 동기화합니다. 이 compose는 참고용 사본입니다. |

## 호스트 설정

- `init.sh`: 최초 설치. deploy 브랜치를 `/opt/setup/album-vm`에 클론합니다.
- `rclone.start`: 호스트의 `/etc/local.d/rclone.start`로 두고 부팅 시 Immich 쪽 rclone 마운트를 VFS 캐시와 함께 올립니다. git 밖에서 관리합니다.
- `restart.sh`: Docker를 재시작한 뒤 portainer-agent를 다시 띄웁니다.

## 배포

1. 변경 승인을 받습니다.
2. compose 또는 설정을 수정해 `deploy` 브랜치에 반영합니다.
3. Portainer에서 해당 스택을 git 재배포합니다.
4. 환경변수는 Portainer 스택 Env에서만 바꿉니다. 경로 값(`UPLOAD_LOCATION`, `DB_DATA_LOCATION`)도 Env에서 봅니다.

## 문제가 생기면 먼저 볼 곳

- 컨테이너: Portainer의 `immich` 스택 상태와 로그. database 컨테이너가 정상인지 먼저 봅니다.
- rclone 마운트: `rclone.start`의 `--log-file` 경로
- 디스크: 루트 디스크와 rclone 캐시 여유 공간
- Portainer 에이전트 연결 문제: `restart.sh`
- 백업: Immich 원본 백업은 storage 호스트의 MinIO 데이터 기준입니다. [storage/BACKUP.md](../storage/BACKUP.md)
