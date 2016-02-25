- su - 를 통해 현재 아이디로 루트로 사용자 전환이 되는지 확인한다.
- 루트 상태에서 `vi /etc/ssh/sshd_config`  를 친다. 
- `PermitRootLogin no`
- `LoginGraceTime 10`

- 그리고 가능하면 포트도 22번에서 다른 포트로 바꾼다. 바꾸기 전에 바꿀 포트가 방화벽으로 막혀 있지는 않나 먼저 확인.