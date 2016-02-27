- 각 언어의 memcached 라이브러리의 해시 방식이 다르기 때문에 호환이 되지 않을 수 있다. 
- 예를들어 php memcached client library 의 hash 방식과 java memcached client 라이브러리 기본 해슁 방식이 다르기 때문에 설정을 잘 하거나 똑같은 해쉬 펑션을 만들어야만 다른 언어간에 소통할 수 있다. 
 