- su - 를 통해 현재 아이디로 루트로 사용자 전환이 되는지 확인한다.
- 루트 상태에서 `vi /etc/ssh/sshd_config`  를 친다. 아래와 같이 두가지를 변경한다.
- `PermitRootLogin no`
- `LoginGraceTime 10`    // 암호를 쳐서 로그인 성공까지 주어진 시간이다. 원래 접속하던 사람이면 10초 안에 로그인 성공할테니.

- 그리고 가능하면 포트도 22번에서 다른 포트로 바꾼다. 바꾸기 전에 바꿀 포트가 방화벽으로 막혀 있지는 않나 먼저 확인.

## 접속 시도 점검
- `zgrep sshd /var/log/auth.log* | grep rhost | sed -re 's/.*rhost=([^ ]+).*/\1/' | sort -u`
- 하여간 /var/log/auth.log 를 보면 최근에 접속 시도한 흔적들을 볼 수 있다. 
